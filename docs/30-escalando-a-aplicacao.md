# 30. Escalando a aplicação

> **Vem do capítulo 28:** precisamos de 200 req/s e temos 100; redundância melhora a disponibilidade. **Do capítulo 29:** a conta que escolheu três servidores.
> **Ao final você saberá:** escolher entre crescer para cima ou para os lados, o que faz um balanceador, por que servidores não devem ter memória e o que muda nas disputas quando há mais de um servidor.

## Primeiro, separar o banco

Backend e banco dividem a mesma máquina e disputam memória. O primeiro passo é dar uma máquina para cada um. Ganha-se fôlego, e cada um passa a crescer no seu ritmo.

O custo: a conversa entre eles agora passa pela rede. Uma consulta ganha cerca de meio milissegundo, e o problema N+1 do capítulo 7 fica bem mais caro.

## Para cima ou para os lados

**Escala vertical:** uma máquina maior.
**Escala horizontal:** mais máquinas.

| | Vertical | Horizontal |
|---|---|---|
| Esforço | Quase nenhum | Exige preparo do código |
| Limite | A maior máquina que existe (ou que você pode pagar) | Muito mais alto |
| Se uma máquina quebra | Tudo para | As outras continuam |
| Preço | Sobe rápido no topo | Mais proporcional |

A vertical é subestimada. *System Design Interview* lembra que, em 2013, o Stack Overflow atendia mais de 10 milhões de visitantes mensais com *um* banco de dados principal. Se dobrar a máquina resolve por dois anos, é uma ótima solução.

O que ela não resolve é a **redundância**. A Feirinha quer continuar no ar se uma máquina quebrar. Isso só se consegue com mais de uma.

## O balanceador de carga

Com dois servidores, a qual o navegador se conecta? A nenhum: conecta-se a um **balanceador de carga**, que distribui.

```text
                         ┌──> Servidor A ──┐
Clientes ──> Balanceador ┤                 ├──> Banco
                         └──> Servidor B ──┘
```

Ele faz três coisas:

1. **Distribui.** Em rodízio (*round-robin*), ou para quem tem menos conexões abertas.
2. **Vigia.** A cada poucos segundos faz uma **verificação de saúde**, como `GET /saude`. Quem não responde sai do rodízio.
3. **Esconde.** Os servidores ficam em rede privada, inacessíveis de fora.

Com isso, atualizar o sistema deixa de exigir parada: tira-se A do rodízio, atualiza-se, devolve-se, repete-se com B. É a **implantação gradual**. Durante alguns minutos a versão antiga e a nova convivem, e é por isso que mudanças de contrato e de tabela precisam ser compatíveis (capítulos 5 e 7).

> E se o balanceador quebrar? Ele próprio seria um **ponto único de falha** (SPOF). Na prática usa-se um par, com um assumindo no lugar do outro, ou um serviço de nuvem que já cuida disso. Crie o hábito de perguntar, para cada caixa do desenho: *e se esta sumir?*

## A cesta que some

Colocamos o segundo servidor no ar e as reclamações chegam: "minha cesta aparece e desaparece". A cesta estava na memória do servidor.

```python
from itertools import cycle


class Servidor:
    def __init__(self, nome, sessoes):
        self.nome = nome
        self.sessoes = sessoes

    def adicionar(self, cliente, item):
        self.sessoes.setdefault(cliente, []).append(item)

    def ver_cesta(self, cliente):
        return self.sessoes.get(cliente, [])


def simular(titulo, servidores):
    rodizio = cycle(servidores)
    print(titulo)
    next(rodizio).adicionar("beto", "queijo")
    for _ in range(3):
        servidor = next(rodizio)
        print(f"  servidor {servidor.nome} mostra: {servidor.ver_cesta('beto')}")


# Cada servidor com a própria memória
simular("Com estado local:", [Servidor("A", {}), Servidor("B", {})])

# Os dois consultam o mesmo lugar, fora deles
compartilhado = {}
simular("Sem estado local:", [Servidor("A", compartilhado), Servidor("B", compartilhado)])
```

Saída:

```text
Com estado local:
  servidor B mostra: []
  servidor A mostra: ['queijo']
  servidor B mostra: []
Sem estado local:
  servidor B mostra: ['queijo']
  servidor A mostra: ['queijo']
  servidor B mostra: ['queijo']
```

Há dois caminhos:

- **Sessão grudada** (*sticky session*): o balanceador manda Beto sempre para o mesmo servidor. É fácil, mas se esse servidor cair, a cesta some, e retirar um servidor do rodízio vira um problema.
- **Servidor sem estado** (*stateless*): nada que importe fica no servidor. A sessão vai para um armazenamento compartilhado. **Prefira este.**

É o princípio do capítulo 6 cobrando seu valor: *o backend processa, quem lembra é outro*. Um teste mental: **se eu desligar este servidor agora, algum cliente perde algo?** Se a resposta é não, ele é descartável, e servidores descartáveis são fáceis de multiplicar.

Outros estados que se escondem no servidor: arquivos enviados e gravados no disco local (mande-os para um armazenamento de arquivos compartilhado), tarefas agendadas (com dois servidores, o e-mail diário sai duas vezes) e contadores em memória.

## Situação-problema: a trava que funcionava com um servidor

> **A cena.** Alguém protegeu a venda de ingressos com uma trava no código. Nos testes, perfeito. Em produção, com três servidores, o A12 foi vendido duas vezes.

**O que acontece.** A trava vive na memória de *um* processo. Cada servidor tem a sua, e uma não sabe da outra:

```text
Servidor A: trava A ─> "A12 livre?" sim ─> vende
Servidor B: trava B ─> "A12 livre?" sim ─> vende
```

**A teoria.** Uma trava só protege quem disputa *a mesma trava*. É o princípio do capítulo 10 em escala maior: o árbitro precisa estar em um lugar por onde todos os servidores passem.

**A solução, na maioria dos casos: o banco já é esse lugar.** O `UPDATE` com condição e a restrição `UNIQUE` funcionam com 1 ou com 100 servidores, sem mudança alguma.

### Quando o banco não basta

Às vezes a tarefa é externa: gerar o relatório diário uma vez só, mesmo com três servidores agendados para isso. Usa-se então uma **trava distribuída**: um registro compartilhado dizendo "o servidor A está cuidando disto". E se A morrer com a trava? Ela precisa ter **prazo**. O prazo, porém, cria um problema novo:

```text
A obtém a trava (prazo 30 s)
A congela por 40 s (disco lento, pausa do sistema)
        a trava vence; B a obtém e começa a trabalhar
A descongela, acha que ainda é o dono e grava por cima de B
```

A não tem como perceber: do seu ponto de vista, nenhum tempo passou. A defesa é numerar cada concessão com um valor crescente, a **ficha de cerca** (*fencing token*). Quem guarda o resultado recusa números menores que o maior já visto:

```python
class Trava:
    def __init__(self):
        self.numero = 0

    def conceder(self):
        self.numero += 1
        return self.numero


class Armazenamento:
    def __init__(self):
        self.maior_ficha, self.conteudo = 0, None

    def gravar(self, ficha, conteudo):
        if ficha < self.maior_ficha:
            return f"ficha {ficha} RECUSADA (já vi a {self.maior_ficha})"
        self.maior_ficha, self.conteudo = ficha, conteudo
        return f"ficha {ficha} aceita"


trava, relatorio = Trava(), Armazenamento()
ficha_a = trava.conceder()          # A obtém e congela
ficha_b = trava.conceder()          # o prazo venceu; B obtém
print("B grava:", relatorio.gravar(ficha_b, "relatório de B"))
print("A acorda e grava:", relatorio.gravar(ficha_a, "relatório velho de A"))
print("Conteúdo final:", relatorio.conteudo)
```

Saída:

```text
B grava: ficha 2 aceita
A acorda e grava: ficha 1 RECUSADA (já vi a 2)
Conteúdo final: relatório de B
```

A lição geral: **ter obtido a trava não prova que você ainda a tem**. Quem confere precisa ser o destino da gravação. Essa mesma ideia protegerá o banco no capítulo 32, quando um principal "morto" ressuscitar.

## Situação-problema: atualizar o site no meio das compras

> **A cena.** A cada nova versão, alguns clientes recebem erro no exato momento da troca.

**O que acontece.** O servidor é desligado com requisições em andamento: o teste da queda do capítulo 6, provocado por nós mesmos.

**A solução** é o **desligamento gracioso**, com a ordem importando:

1. o servidor passa a responder "não estou saudável";
2. espera-se o balanceador notar e parar de enviar pedidos novos;
3. terminam-se os pedidos em andamento, com um limite de, digamos, 30 segundos;
4. só então o processo encerra.

Isso cobre a parada *planejada*. Para a queda de verdade não há aviso, e continuam valendo as transações.

## Elasticidade

Com servidores descartáveis dá para automatizar: "se a CPU passar de 60% por 5 minutos, acrescente um; se cair abaixo de 30%, retire". É o **escalonamento automático**. No sábado há seis servidores; na terça, dois.

Duas ressalvas. Um servidor novo leva tempo para subir, então um pico súbito chega antes dele. E convém fixar um máximo, porque um defeito ou um ataque pode multiplicar a sua conta.

## Quantos servidores?

São 200 req/s no pico e cada servidor aguenta 100. Dois? Não: se um cair no sábado, o outro recebe 200 e cai também. É a **falha em cascata**. A regra é **N + 1**: o necessário mais um. Com três, a perda de um ainda deixa capacidade para 200 req/s, embora no limite. Com quatro, há folga.

> **Crescer não é dividir.** Três cópias, um balanceador, e o programa é *o mesmo*: um pacote, uma versão, as transações de sempre. Isto ainda é um monólito, e já aguenta o dobro.

## Resumo

- Vertical é simples e vai longe; horizontal traz redundância.
- O balanceador distribui, vigia e esconde.
- Servidor sem estado é descartável, e por isso pode ser multiplicado.
- Dimensione para o pico *com uma máquina a menos*.
- Trava em memória não vale entre servidores: use o banco como árbitro.
- Trava com prazo pode vencer sem o dono saber; a ficha de cerca protege o destino.
- Para cada peça: e se esta sumir?

## Para praticar

1. A foto de um produto aparece em algumas visitas e dá `404` em outras. Qual é a causa provável?
2. Passamos de 3 para 30 servidores e o site ficou *mais lento*. O que pode ter acontecido?

<details>
<summary>Respostas comentadas</summary>

1. A foto foi salva no disco de um dos servidores. Só há foto quando o rodízio cai nele.
2. O gargalo mudou de lugar. Trinta servidores fazem dez vezes mais conexões e consultas ao mesmo banco. Escalar uma parte joga pressão na seguinte.

</details>

## O problema que fica

A resposta do exercício 2 é o que acontece com a Feirinha. Os servidores estão folgados e o banco está sufocado, respondendo milhares de vezes à mesma pergunta: *quais são os produtos?*

**Fontes:** *System Design Interview*, cap. 1. Verificação de saúde, implantação gradual, travas distribuídas e N + 1 são complemento.

---
[← 29. Capacidade e custos](29-capacidade-e-custos.md) · [Sumário](SUMARIO.md) · Próximo: [31. Cache e CDN →](31-cache-e-cdn.md)
