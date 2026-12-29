# 11. Concorrência por dentro: como o banco prova que deu certo

> **Vem do capítulo 10:** transações, travas, MVCC e níveis de isolamento.
> **Ao final você saberá:** dizer quando uma execução misturada é correta, por que travar não basta, como o banco evita linhas fantasmas, o que ele faz em um *deadlock* e como escolher o nível de isolamento.

No capítulo 10 aprendemos a *usar* as ferramentas. Aqui abrimos a caixa. Vale o esforço: as mensagens `deadlock detected` e `could not serialize access` deixam de ser mistério, e as situações novas passam a ter explicação.

## O que significa "correto"?

Executar uma transação de cada vez é sempre correto e muito lento. O banco intercala as operações. Quando a mistura é aceitável?

> Uma execução é **serializável** se o resultado é igual ao de *alguma* execução em fila.

*Alguma*, não uma determinada. Se Beto e Carla compram ao mesmo tempo, tanto faz quem "foi primeiro", desde que o resultado seja o de uma das duas ordens.

### Conflitos

Testar todas as filas possíveis é inviável. O atalho é olhar os **conflitos**. Duas operações conflitam quando são de transações diferentes, tocam o **mesmo dado** e **pelo menos uma grava**. Trocar a ordem delas pode mudar o resultado; trocar a ordem de quaisquer outras, não.

Cada conflito impõe uma ordem: se T1 leu o estoque *antes* de T2 gravá-lo, então T1 vem antes de T2 na fila equivalente. Desenhe uma seta `T1 → T2` para cada um. É o **grafo de precedência**. Se as setas formam um **ciclo**, seria preciso que T1 viesse antes e depois de T2: não existe fila equivalente.

```python
def precedencias(historico):
    """Cada operação é (transação, 'le' ou 'grava', dado)."""
    setas = set()
    for i, (t1, acao1, dado1) in enumerate(historico):
        for t2, acao2, dado2 in historico[i + 1:]:
            if t1 != t2 and dado1 == dado2 and "grava" in (acao1, acao2):
                setas.add((t1, t2))
    return setas


def fila_equivalente(historico):
    setas = precedencias(historico)
    restantes, fila = {t for t, _, _ in historico}, []
    while restantes:
        livres = [t for t in sorted(restantes)
                  if not any(para == t and de in restantes for de, para in setas)]
        if not livres:
            return None  # todos esperam por alguém: há um ciclo
        fila.append(livres[0])
        restantes.remove(livres[0])
    return fila


ultimo_queijo = [
    ("Beto", "le", "queijo"), ("Carla", "le", "queijo"),
    ("Beto", "grava", "queijo"), ("Carla", "grava", "queijo"),
]
misturado_mas_certo = [
    ("Beto", "le", "queijo"), ("Beto", "grava", "queijo"),
    ("Carla", "le", "queijo"), ("Carla", "grava", "queijo"),
    ("Beto", "le", "mel"), ("Beto", "grava", "mel"),
    ("Carla", "le", "mel"), ("Carla", "grava", "mel"),
]
for nome, historico in [("Último queijo", ultimo_queijo), ("Misturado", misturado_mas_certo)]:
    print(nome, "| setas:", sorted(precedencias(historico)))
    print("   fila equivalente:", fila_equivalente(historico))
```

Saída:

```text
Último queijo | setas: [('Beto', 'Carla'), ('Carla', 'Beto')]
   fila equivalente: None
Misturado | setas: [('Beto', 'Carla')]
   fila equivalente: ['Beto', 'Carla']
```

A atualização perdida do capítulo 10 é um ciclo de duas setas. O banco não desenha o grafo inteiro a cada operação; usa regras que *impedem* o ciclo. As duas grandes famílias são travar antes ou conferir depois.

## Família 1: travar antes

### Travar não basta: é preciso travar em duas fases

Suponha que cada transação trave um dado, use-o e **solte logo**. Uma transferência de R$ 100 da conta da feira para a do produtor, enquanto outra transação soma as duas:

```text
Transferência                       Auditoria
trava feira, tira 100, solta
                                    trava feira, lê, solta        (já sem os 100)
                                    trava produtor, lê, solta     (ainda sem os 100)
trava produtor, põe 100, solta
```

A auditoria não achou R$ 100. Todas as operações usaram travas, e mesmo assim deu errado. O erro foi soltar cedo.

A correção é o **bloqueio em duas fases** (*two-phase locking*, 2PL): **depois de soltar a primeira trava, não se pega mais nenhuma**. Há uma fase de só adquirir e outra de só soltar. Com essa regra em todas as transações, o ciclo se torna impossível: elas equivalem à fila formada pela ordem em que cada uma começou a soltar.

Na prática os bancos usam a versão **estrita**: as travas de gravação só são soltas no `COMMIT` ou `ROLLBACK`. O motivo vem a seguir. (Não confunda com a *confirmação* em duas fases do capítulo 47. São ideias sem relação, com nomes parecidos.)

### Por que segurar até o fim: o efeito dominó

Se T1 grava o preço novo e solta a trava antes de confirmar, T2 pode lê-lo. É uma **leitura suja**. Aí T1 falha e é desfeita. T2 usou um valor que *nunca existiu* e precisa ser desfeita também, assim como T3, que leu de T2. É o **cancelamento em cascata**. Se T2 já tiver confirmado, não há conserto. Segurar as travas de gravação até o fim elimina o problema na raiz.

### Modos de trava

Nem todo acesso precisa excluir os demais:

| Já existe → <br> Peço ↓ | Compartilhada (ler) | Exclusiva (gravar) |
|---|---|---|
| **Compartilhada** | Concedida | Espera |
| **Exclusiva** | Espera | Espera |

Isso cria uma cilada. Beto e Carla leem o queijo com trava compartilhada, e ambos querem *promovê-la* a exclusiva para gravar. Cada um espera o outro soltar. É *deadlock*, com um dado só. Por isso existe um modo que declara a intenção desde o início. É o que o `SELECT ... FOR UPDATE` faz: "vou ler **para** alterar".

### Tamanho da trava

Travar a tabela inteira é barato de controlar e bloqueia todo mundo. Travar por linha libera o paralelismo e custa um registro por linha. Os bancos trabalham com **vários tamanhos** ao mesmo tempo. Para que quem quer a tabela inteira não precise examinar cada linha, quem trava uma linha antes pendura um aviso na tabela: "há alguém mexendo aqui dentro". É a **trava de intenção**.

Alguns bancos trocam milhares de travas de linha por uma de tabela para economizar memória (**escalonamento**). É por isso que uma atualização em massa pode parar um sistema que "só trava linhas". Faça-a em lotes de mil.

## Situação-problema: o assento que ainda não existia

> **A cena.** A regra do Festival: no máximo 100 meias-entradas por show. Cada compra conta as existentes e, se há menos de 100, insere uma. Usam travas em todas as linhas lidas. Venderam 101.

**O que acontece.**

```text
T1: conta e trava as 99 meias existentes ──> 99 < 100, insere a 100ª
T2: conta e trava as mesmas 99 ────────────> 99 < 100, insere a 101ª
```

**A teoria.** Só se trava o que existe. A linha inserida pela outra transação não estava lá para ser travada: é um **fantasma**. O conflito real não é sobre linhas, e sim sobre a *resposta à pergunta* "quantas meias há neste show?".

**A solução.** Travar algo que represente a pergunta:

1. **Um ponto de encontro**, que é a solução mais simples: um contador na linha do show, com `UPDATE shows SET meias = meias + 1 WHERE id = 7 AND meias < 100`.
2. **Travar a faixa.** Alguns bancos travam, no índice, também os *vãos* entre as linhas. Quem tentar inserir ali espera. É o que o MySQL (InnoDB) faz em *repeatable read* nas leituras com trava.
3. **Nível *serializable***, em que o banco cuida disso, por travas de faixa ou por detecção.

**O que custa.** O contador concentra a disputa em uma linha. A trava de faixa bloqueia inserções que não teriam nada a ver, principalmente se não há índice adequado: sem ele, a "faixa" pode ser a tabela toda.

## Situação-problema: o *deadlock* das 10h02

> **A cena.** Abre a venda. No meio de milhares de compras aparecem erros `deadlock detected`. Ninguém mudou o código.

**O que acontece.** Beto compra A12 e A13, nessa ordem. Carla compra A13 e A12. Em dia calmo as transações quase nunca se cruzam. Com milhares por minuto, cruzam-se sempre.

**A teoria.** Desenhe "quem espera por quem". É outro grafo, o **grafo de espera**, e *deadlock* é, de novo, um ciclo:

```python
def ciclo(espera_por, inicio):
    caminho, atual = [], inicio
    while atual in espera_por and atual not in caminho:
        caminho.append(atual)
        atual = espera_por[atual]
    return caminho[caminho.index(atual):] if atual in caminho else None


chegada = {"Beto": 1, "Carla": 2, "Davi": 3, "Eva": 4}
espera_por = {}
for quem, por in [("Beto", "Carla"), ("Eva", "Beto"), ("Carla", "Davi"), ("Davi", "Beto")]:
    espera_por[quem] = por
    achado = ciclo(espera_por, quem)
    if achado:
        vitima = max(achado, key=chegada.get)
        print(f"{quem} espera {por}: ciclo {sorted(achado)}, cancela-se {vitima}")
        # as travas da vítima são soltas: ela não espera nem é esperada
        espera_por = {q: p for q, p in espera_por.items() if vitima not in (q, p)}
    else:
        print(f"{quem} espera {por}: sem ciclo")
print("Ainda esperam:", espera_por)
```

Saída:

```text
Beto espera Carla: sem ciclo
Eva espera Beto: sem ciclo
Carla espera Davi: sem ciclo
Davi espera Beto: ciclo ['Beto', 'Carla', 'Davi'], cancela-se Davi
Ainda esperam: {'Beto': 'Carla', 'Eva': 'Beto'}
```

Eva espera, mas não faz parte do ciclo: ela só está atrás na fila. Cancelada a vítima, todos os outros avançam.

O banco pode agir de várias formas:

| Estratégia | Como | Preço |
|---|---|---|
| **Prazo** | Esperou demais, cancela | Simples; cancela também quem só estava lento |
| **Detectar** | Procura ciclos e escolhe uma vítima | Trabalho de busca |
| **Esperar-ou-morrer** (*wait-die*) | O mais velho pode esperar pelo mais novo; o mais novo que precisaria esperar é cancelado | Cancela sem haver ciclo de fato |
| **Ferir-ou-esperar** (*wound-wait*) | O mais velho cancela o mais novo; o mais novo espera | Idem. Costuma cancelar menos vezes, mas transações com mais trabalho já feito |

As duas últimas usam a idade da transação, e por isso as esperas só apontam em um sentido: nunca fecham ciclo. Quem é cancelado recomeça **com a idade original**. Assim, um dia será o mais velho e passará. Sem esse cuidado, um azarado poderia ser cancelado para sempre (**inanição**).

**A solução.** Do lado da aplicação, três medidas:

1. **Ordem única.** Trave sempre por `id` crescente. Se todos pegam na mesma ordem, o ciclo não se forma.
2. **Transações curtas**, que se cruzam menos.
3. **Repetir.** *Deadlock* é um acontecimento normal: a vítima foi desfeita por inteiro e pode recomeçar.

## Família 2: conferir depois

Se conflitos são raros, travar é pagar seguro contra algo que quase não ocorre. O bloqueio otimista do capítulo 10 tem versões dentro do próprio banco:

- **Marca de tempo.** Cada transação recebe um número ao começar, e cada dado lembra o número de quem o leu e gravou por último. Quem chega "atrasado", tentando gravar algo que alguém mais novo já leu, é cancelado.
- **Validação.** A transação trabalha em um rascunho. No fim, o banco compara o que ela leu com o que os outros gravaram nesse meio-tempo. Sem interseção, efetiva; com interseção, cancela.
- **Várias versões (MVCC).** Quem só lê recebe a versão da época em que começou, e nunca precisa ser cancelado por ter chegado tarde. É a peça que tornou os bancos modernos confortáveis para leitura.

| | Travar antes | Conferir depois |
|---|---|---|
| Quando há conflito | Espera | Trabalho jogado fora |
| Risco próprio | *Deadlock* | Repetições em série |
| Melhor com | Disputa intensa | Muita leitura, pouca disputa |

Os 500 do assento A12 são o pior cenário para o otimista: 499 fariam tudo para serem cancelados no final. Muitos bancos combinam os dois: travas para gravar, versões para ler.

### A fotografia não é uma fila

O MVCC dá a cada transação uma **fotografia** do banco. É tentador achar que isso equivale a serializável. Não equivale: dois plantonistas olham *a mesma foto*, com dois de plantão, e cada um sai. É a distorção de escrita do capítulo 10. No grafo, há um ciclo: cada um *leu* o que o outro *gravou* depois. O nível *serializable* do PostgreSQL vigia justamente esse padrão de leituras cruzadas e cancela um dos envolvidos.

## Escolher o nível de isolamento

| Nível | Leitura suja | Leitura que muda | Fantasma | Distorção de escrita |
|---|---|---|---|---|
| *Read uncommitted* | Possível | Possível | Possível | Possível |
| *Read committed* | Não | Possível | Possível | Possível |
| *Repeatable read* | Não | Não | Possível no padrão SQL; depende do banco | Possível |
| *Serializable* | Não | Não | Não | Não |

Os nomes enganam: *repeatable read* no PostgreSQL é a fotografia, que não mostra fantasmas mas aceita distorção de escrita. Leia a documentação do seu produto, não só o padrão.

```text
Decisão:  read committed como padrão, com condição no UPDATE e UNIQUE nas
          disputas conhecidas; serializable nas regras que envolvem várias
          linhas (cotas, escalas, saldos).
Porquê:   a maioria das operações toca uma linha e já está protegida.
Custo:    alguém precisa reconhecer as regras de várias linhas, e o código
          em serializable precisa saber repetir.
```

## Situação-problema: a repetição que mandou três e-mails

> **A cena.** A equipe adota *serializable* e um laço que repete em caso de cancelamento. Funciona, e alguns clientes recebem três e-mails de confirmação pela mesma compra.

```py
def vender(assento, cliente):
    for tentativa in range(5):
        try:
            with banco.transacao(isolamento="serializable"):
                reservar(assento, cliente)
                enviar_email(cliente)          # o defeito está aqui
            return
        except ConflitoDeSerializacao:
            esperar_um_pouco(tentativa)        # espera sorteada e crescente
    raise MuitaDisputa()
```

**A teoria.** O `ROLLBACK` só desfaz o que está *no banco* (capítulo 10). Cada tentativa refez a reserva e **repetiu** o efeito externo.

**A solução.** Dentro do laço, só banco. Efeito externo, depois do `COMMIT`. (E se o programa cair entre os dois? A caixa de saída, no capítulo 46, fecha essa brecha.) Repita a transação **inteira**, inclusive as leituras: decidir com valores lidos na tentativa anterior é refazer o erro. E limite as tentativas, com espera sorteada, para os cancelados não voltarem todos juntos.

## Resumo

- Correto é ser equivalente a alguma fila. Ciclo no grafo de precedência significa que não há fila.
- Travas só garantem isso em duas fases; segurá-las até o fim evita leitura suja e cascata.
- Linha que não existe não se trava: proteja a pergunta, não só as linhas.
- *Deadlock* é ciclo de espera. Previna com ordem única, trate com repetição.
- Travar antes para muita disputa; conferir depois para pouca.
- Fotografia não é serializável.
- Repita a transação inteira, e só o que está no banco.

## Para praticar

1. T1 lê A; T2 grava A; T2 grava B; T1 lê B. É serializável?
2. T1 lê A; T2 lê A; T2 grava B; T1 lê B. E agora?
3. Um relatório de 20 minutos em *read committed* soma vendas por feira, uma consulta por feira. Os totais por feira não batem com o total geral calculado no fim. Por quê, e qual nível resolve sem travar as vendas?

<details>
<summary>Respostas comentadas</summary>

1. Não. Em A, T1 leu antes de T2 gravar: `T1 → T2`. Em B, T2 gravou antes de T1 ler: `T2 → T1`. Ciclo.
2. Sim. Em A só há leituras, sem conflito. Em B, `T2 → T1`. Equivale à fila T2, T1.
3. Cada consulta vê os dados confirmados *naquele* instante, e vendas novas entraram no meio. *Repeatable read* com MVCC dá uma única fotografia para todas as consultas. O preço é o banco guardar versões antigas por 20 minutos (capítulo 12).

</details>

## O problema que fica

Falamos o tempo todo em "a linha", "o índice", "a versão antiga", como se flutuassem. Onde essas coisas moram? E como o banco acha *uma* linha entre dez milhões em milésimos de segundo?

**Fontes:** *Database Systems: The Complete Book*, caps. 18 (serializabilidade, 2PL, modos e granularidade de trava, fantasmas, marcas de tempo, validação) e 19 (leitura suja, cascata, *deadlock*, *wait-die* e *wound-wait*); *Banco de Dados* (e-Tec), aula 9; *SQL: Curso Prático*, cap. 13 (níveis de isolamento). Isolamento por fotografia, comportamento de produtos atuais e repetição segura são complemento.

---
[← 10. Transações e concorrência](10-transacoes-e-concorrencia.md) · [Sumário](SUMARIO.md) · Próximo: [12. Armazenamento e índices →](12-armazenamento-e-indices.md)
