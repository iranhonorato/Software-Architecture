# 37. O monólito no limite: ir longe sem dividir

> **Vem dos capítulos 15 e 17:** as fraquezas "em bloco" e os módulos com fronteiras. **Dos capítulos 28 a 32:** medir, multiplicar servidores, cache, réplicas e conjuntos de conexões. **Do capítulo 10:** posse com prazo.
> **Ao final você saberá:** separar papéis sem separar código, tirar trabalho lento da requisição, publicar sem lançar, trabalhar em muitas mãos no mesmo programa e reconhecer quando o limite chegou de verdade.

## As dores são "em bloco"

O capítulo 15 listou o que o monólito tem de ruim: implantação, falha, escala e tecnologia em bloco. Com 25 pessoas, as três primeiras doem. Antes de dividir o sistema, vale perguntar quanto de cada dor sai *sem* dividir:

| Dor | Alívio dentro do monólito | O que sobra |
|---|---|---|
| Escala em bloco | Papéis | Cada cópia carrega o código todo |
| Falha em bloco | Papéis, limites por módulo | Um defeito na partida do programa atinge todos |
| Implantação em bloco | Lotes pequenos, chaves de lançamento | Uma fila só para publicar |
| Tecnologia em bloco | Pouco | Uma linguagem, uma versão de cada biblioteca |

## Um pacote, vários papéis

O mesmo programa pode ser iniciado de modos diferentes. O pacote é um; o que muda é o parâmetro da partida:

```text
                         ┌─> feirinha --papel=site        × 6   (vitrine e compra)
um pacote, uma versão ───┼─> feirinha --papel=relatorios  × 1   (exportações)
                         ├─> feirinha --papel=tarefas     × 2   (e-mail, fotos)
                         └─> feirinha --papel=agendador   × 1   (rotinas da noite)
```

O balanceador (capítulo 30) manda `/relatorios` para um grupo e o resto para o outro. O que se ganha:

- **Falha contida.** O vazamento de memória nos relatórios derruba o papel `relatorios`. A venda não percebe.
- **Escala por necessidade.** Seis cópias do site e uma de relatórios.
- **Ajuste próprio.** Tempo limite curto no site, longo nas tarefas. Conjuntos de conexões separados impedem que um papel esgote as do outro.

E continua sendo um monólito: um repositório, um pacote, uma versão, transações intactas. É o *anteparo* dos navios, compartimentos que impedem a água de um de inundar o outro.

**O que custa.** O papel `site` leva consigo código que nunca executa. E, durante uma publicação, papéis em versões diferentes convivem por alguns minutos, com os cuidados do capítulo 30.

## Tirar o trabalho lento da requisição

Reduzir uma foto leva 3 segundos. O produtor não precisa esperar: basta *anotar* a tarefa e responder. Quem executa é o papel `tarefas`.

A lista pode ser uma tabela no próprio banco. O desafio é o de sempre: dois executores não podem pegar a mesma tarefa, e uma tarefa cujo executor morreu não pode ficar perdida. É a **reserva com prazo** do assento, do capítulo 10:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE fotos (id INTEGER PRIMARY KEY, arquivo TEXT);
    CREATE TABLE tarefas (id INTEGER PRIMARY KEY, que TEXT, feita INTEGER DEFAULT 0,
                          reservada_ate INTEGER DEFAULT 0, tentativas INTEGER DEFAULT 0);
""")


def enviar_foto(arquivo):
    with banco:  # a foto e a tarefa: as duas ou nenhuma
        banco.execute("INSERT INTO fotos (arquivo) VALUES (?)", (arquivo,))
        banco.execute("INSERT INTO tarefas (que) VALUES (?)", (f"reduzir {arquivo}",))


def pegar(agora, prazo=60):
    with banco:
        linhas = banco.execute(
            """UPDATE tarefas SET reservada_ate = ?, tentativas = tentativas + 1
               WHERE id = (SELECT id FROM tarefas
                           WHERE feita = 0 AND reservada_ate <= ? ORDER BY id LIMIT 1)
               RETURNING id, que, tentativas""",
            (agora + prazo, agora),
        ).fetchall()
    return linhas[0] if linhas else None


def concluir(id):
    with banco:
        banco.execute("UPDATE tarefas SET feita = 1 WHERE id = ?", (id,))


enviar_foto("queijo.jpg")
enviar_foto("mel.jpg")
print("t=0   A pega", pegar(agora=0), "e morre")
tarefa = pegar(agora=1)
print("t=1   B pega", tarefa)
concluir(tarefa[0])
print("t=2   B pega", pegar(agora=2))
print("t=61  B pega", pegar(agora=61))
```

Saída:

```text
t=0   A pega (1, 'reduzir queijo.jpg', 1) e morre
t=1   B pega (2, 'reduzir mel.jpg', 1)
t=2   B pega None
t=61  B pega (1, 'reduzir queijo.jpg', 2)
```

Em `t=2` não há nada livre: a tarefa 1 ainda está reservada para A. Em `t=61` o prazo venceu, e B assume. Três observações:

- A tarefa nasce na **mesma transação** da foto. Nenhuma foto fica sem tarefa.
- A pode não ter morrido, só travado. Então a tarefa roda **duas vezes**, e precisa suportar isso (idempotência, capítulo 4).
- A contagem de `tentativas` serve para desistir: depois de cinco, separe a tarefa e avise alguém.

No PostgreSQL, a consulta interna usa `FOR UPDATE SKIP LOCKED`, para que vários executores não esperem uns pelos outros.

**O que custa.** O banco ganha mais trabalho, e os executores precisam perguntar "há algo?" de tempos em tempos. Serve bem para dezenas ou centenas de tarefas por segundo. O capítulo 43 apresenta a peça especializada.

## Publicar não é lançar

Muitas equipes tratam as duas palavras como uma só:

- **publicar** (*deploy*): o código novo está nos servidores;
- **lançar** (*release*): os clientes o usam.

Uma **chave de lançamento** (*feature flag*) separa os dois. O código vai para produção desligado, e ligá-lo é mudar um dado, não publicar de novo. Dá para ligar aos poucos:

```python
from hashlib import sha256

CHAVES = {"pagamento_novo": 0}  # porcentagem de clientes; na vida real, no banco


def ligada(chave, cliente):
    sorteio = int(sha256(f"{chave}:{cliente}".encode()).hexdigest(), 16) % 100
    return sorteio < CHAVES[chave]


clientes = [f"cliente-{n}" for n in range(10_000)]
anteriores = set()
for porcentagem in (1, 10, 50, 0):
    CHAVES["pagamento_novo"] = porcentagem
    dentro = {c for c in clientes if ligada("pagamento_novo", c)}
    print(f"{porcentagem:>3}%: {len(dentro):>5} clientes; ninguém saiu: {anteriores <= dentro}")
    anteriores = dentro
```

Saída:

```text
  1%:   102 clientes; ninguém saiu: True
 10%:  1013 clientes; ninguém saiu: True
 50%:  4943 clientes; ninguém saiu: True
  0%:     0 clientes; ninguém saiu: False
```

O sorteio usa o nome do cliente, e por isso cada um vê sempre a mesma versão, em qualquer servidor. Ao passar de 1% para 10%, quem estava dentro continua. E a última linha é o botão de emergência: voltar a zero leva segundos, sem publicar nada.

**O que custa.** Cada chave é um `if`, e dez chaves formam 1.024 combinações. Dê a cada uma um dono e uma data para sumir. Chave que já está em 100% há um mês é lixo.

## Situação-problema: quarenta mudanças na sexta-feira

> **A cena.** Publicar dá medo, então publica-se uma vez por semana. Nesta sexta entraram 40 mudanças. O site quebra. Qual delas foi? A equipe desfaz tudo, inclusive as 39 boas, e na semana seguinte haverá 80.

**O que acontece.** O medo aumenta o lote, e o lote maior aumenta o risco:

```python
def chance_de_quebrar(mudancas, defeito=0.02):
    return 1 - (1 - defeito) ** mudancas


for lote in (1, 5, 40, 80):
    print(f"{lote:>2} mudanças: {chance_de_quebrar(lote):4.0%} de chance de quebrar; "
          f"{lote} suspeitas para investigar")
```

Saída:

```text
 1 mudanças:   2% de chance de quebrar; 1 suspeitas para investigar
 5 mudanças:  10% de chance de quebrar; 5 suspeitas para investigar
40 mudanças:  55% de chance de quebrar; 40 suspeitas para investigar
80 mudanças:  80% de chance de quebrar; 80 suspeitas para investigar
```

**A teoria.** O número *total* de defeitos é parecido nos dois ritmos. O que muda é o custo de cada um. Com uma mudança por vez, a suspeita é óbvia e desfazer não prejudica ninguém. **Publicar pouco não reduz o risco: acumula-o.**

**A solução:**

1. **Mudanças pequenas**, integradas todo dia à mesma linha de código. O que não está pronto vai atrás de uma chave.
2. **Testes automáticos** que decidem. Rode primeiro os do módulo alterado, e todos antes de publicar. As fronteiras do capítulo 17 dizem quais são os afetados.
3. **Publicação automática e gradual** (capítulo 30): um servidor, depois 10%, depois todos, com volta automática se a taxa de erros subir.
4. **Tabelas em passos compatíveis** (capítulo 7), porque voltar o código não volta o banco.
5. **Dono por módulo.** Quem altera `pagamentos` precisa da aprovação de quem cuida dele.

**O que custa.** Bons testes levam meses para construir, e testes lentos viram a nova fila. Mas esse investimento será necessário *de qualquer modo* se o sistema for dividido: 15 programas pedem 15 publicações automáticas.

## Até onde vai?

Longe. A Shopify, uma das maiores plataformas de comércio do mundo, descreveu publicamente como manteve seu núcleo em um monólito e investiu em torná-lo modular, com milhões de linhas de código. O capítulo 30 citou o Stack Overflow. São casos com muita engenharia por trás, e não uma promessa. Mostram, porém, que o limite costuma ser outro do que se imagina.

### O caminho até aqui, sem dividir

Vale rever a parte toda por este ângulo:

| Dor | O que resolveu | Dividir em serviços teria ajudado? |
|---|---|---|
| Pico dobrou (30) | Mais cópias do mesmo programa | Pouco: a carga é a mesma |
| Banco repete respostas (31) | Cache | Não |
| Banco pode sumir (32) | Réplica e cópia de segurança | Não: haveria mais bancos a proteger |
| Escritas não cabem (33) | Partição por feira | Em parte: separa por assunto, mas o maior continua grande |
| Busca lenta (35) | Banco especializado, com um módulo dono | Não |
| Relatório derruba a loja (36, 37) | Armazém e papéis | Sim, e papéis custaram bem menos |
| Equipes na mesma fila | Lotes pequenos e chaves, até certo ponto | **Sim. É o motivo clássico** |

As linhas de *escala* se resolveram sem dividir. A que resiste é de *organização*. Guarde isso para o capítulo 44.

### Quando o limite chegou de verdade

Procure sinais que *persistem depois* de aplicar este capítulo:

| Sinal | Como medir |
|---|---|
| A fila para publicar não anda | Tempo entre "pronto" e "no ar", mesmo com lotes pequenos |
| Equipes esperam umas pelas outras | Quantas mudanças exigem mais de um módulo ou mais de uma aprovação |
| Uma parte pede outro ambiente | Memória, linguagem ou processador incompatíveis com o resto |
| Uma parte pede outra segurança | Dados de cartão obrigam o sistema *inteiro* a passar por auditoria |
| A partida ficou lenta | Minutos para subir uma cópia nova no pico |

"O código está confuso" **não está na lista**. Isso se resolve com módulos, e dividir só pioraria.

```text
Decisão:  um pacote com quatro papéis; tarefas em tabela; chaves de
          lançamento; publicar várias vezes por dia.
Porquê:   as dores medidas são falha e fila de publicação, e as duas
          cedem sem abrir mão das transações.
Custo:    testes rápidos passam a ser essenciais; todos seguem na mesma
          linguagem e no mesmo pacote.
Rever:    se o tempo até o ar passar de um dia por dois meses seguidos.
```

## Resumo

- Boa parte das dores do monólito sai sem dividi-lo.
- Papéis: o mesmo pacote, iniciado de modos diferentes, isola falha e escala.
- Tarefa lenta vira linha em tabela, gravada junto com o dado e reservada com prazo.
- Publicar é técnico; lançar é negócio. Chaves separam os dois, e têm data para morrer.
- Lotes pequenos custam menos por defeito, não menos defeitos.
- O limite se mede: fila, espera entre equipes, ambiente, segurança.

## Para praticar

1. O papel `agendador` roda em uma cópia só. O que acontece se ela cair às 2h, e o que acontece se alguém subir duas "por segurança"?
2. Uma chave foi ligada para 10% e o pagamento novo grava em uma tabela nova. Surge um defeito, e a chave volta a zero. Está tudo resolvido?

<details>
<summary>Respostas comentadas</summary>

1. Com uma, a rotina das 2h não roda, e ninguém percebe sem um alarme de "não terminou". Com duas, ela roda duas vezes. O melhor é o agendador só *anotar* a tarefa, com uma restrição `UNIQUE (rotina, dia)`. Aí podem existir duas cópias: a segunda anotação é recusada, e quem executa é o papel `tarefas`.
2. O *código* voltou; os pagamentos já gravados na tabela nova, não. O caminho antigo precisa conseguir lê-los, ou alguém terá de levá-los de volta. Chave desliga comportamento, não apaga dados.

</details>

## O problema que fica

A Feirinha publica dez vezes por dia, em quatro papéis, com chaves e tarefas em segundo plano. Quando algo dá errado, porém, a equipe descobre pelo telefone, e cada um procura num lugar. Antes de pensar em mais programas, precisamos saber *cuidar* deste.

**Fontes:** complemento, de conhecimento geral da área (papéis de processo, tabela de tarefas, chaves de lançamento, entrega contínua). Características de arquitetura e falhas em bloco: *Fundamentals*, caps. 9 e 10. O caso da Shopify vem de relatos públicos de sua equipe de engenharia. A chance de defeito de 2% por mudança é fictícia.

---
[← 36. Dados analíticos](36-dados-analiticos.md) · [Sumário](SUMARIO.md) · Próximo: [38. Operação em produção →](38-operacao-em-producao.md)
