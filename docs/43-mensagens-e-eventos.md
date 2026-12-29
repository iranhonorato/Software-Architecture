# 43. Mensagens e eventos: deixar um bilhete

> **Vem do capítulo 42:** esperar por outro sistema é arriscado; idempotência torna repetições seguras.
> **Ao final você saberá:** quando usar comunicação assíncrona, a diferença entre fila e tópico, e como não perder nem duplicar mensagens.

## Telefone e bilhete

Ao fechar uma compra, a Feirinha grava o pedido (20 ms), envia e-mail (800 ms), avisa o produtor (300 ms) e atualiza a busca (200 ms). O cliente espera 1.320 ms, e se o e-mail falhar a compra falha. Peças em série.

Só o primeiro passo precisa acontecer *agora*. Os demais precisam acontecer, mas não com o cliente esperando.

- **Síncrono** é telefonar: os dois precisam estar disponíveis ao mesmo tempo.
- **Assíncrono** é deixar um bilhete: quem recebe lê quando puder.

O lugar dos bilhetes é um programa intermediário, o **broker** (RabbitMQ, Kafka, serviços de nuvem):

```text
Pedido ──> [ broker: msg msg msg ] ──> Consumidor de e-mail
produtor                                (outro processo)
```

O cliente agora espera 20 ms mais o tempo de deixar o bilhete.

## O que se ganha

- **Resposta rápida.**
- **Folga contra falhas.** O e-mail caiu por uma hora? As mensagens esperam e saem depois.
- **Amortecimento.** No sábado chegam 100 pedidos por segundo e o consumidor processa 40. A fila cresce e escoa à tarde, sem derrubar nada.
- **Escala independente.** Fila grande, mais consumidores; fila vazia, menos.

## O que se paga

- **O cliente não sabe o resultado final.** Recebe "estamos processando".
- **Os erros ficam órfãos.** Não há ninguém na linha para ouvir "endereço inválido".
- **Consistência eventual** (capítulo 34), sempre.
- **É mais difícil de seguir.** O caminho não está mais em um só lugar do código. Um **identificador de correlação**, copiado em cada mensagem e em cada log, vira obrigatório.

O conselho de *Fundamentals* é bom: **síncrono por padrão, assíncrono quando necessário**.

## Fila e tópico

**Fila:** cada mensagem é processada por *um* consumidor. Serve para dividir trabalho: "enviar este e-mail".

**Tópico** (*publish/subscribe*): cada mensagem é entregue a *todos* os grupos interessados. Serve para anunciar: "um pedido foi criado".

```text
Fila                              Tópico
        ┌─> consumidor 1 (msg A)            ┌─> e-mail   (A e B)
 [A B] ─┤                          [A B] ───┼─> produtor (A e B)
        └─> consumidor 2 (msg B)            └─> busca    (A e B)
```

### Comando e evento

A diferença de intenção importa mais que a tecnologia:

- **Comando:** "envie o e-mail". Uma ordem, um destinatário conhecido, pode ser recusada.
- **Evento:** "pedido criado". Um *fato* no passado. Quem publica não sabe quem ouve.

Com eventos, acrescentar um programa de pontos não altera uma linha do módulo de pedidos: basta ouvir `PedidoCriado`. É o Observer do capítulo 23, agora desacoplado também no *tempo*: quem ouve pode estar fora do ar na hora do aviso. O reverso: ninguém enxerga o fluxo inteiro olhando um ponto só. Voltaremos a esse dilema no capítulo 47.

## Onde as mensagens se perdem

*Fundamentals* aponta três momentos, cada um com seu remédio:

| Momento | Remédio |
|---|---|
| 1. Entre quem envia e o broker, ou o broker cai | Broker grava em disco e só então confirma; quem envia espera a confirmação |
| 2. O consumidor pega a mensagem e cai antes de processar | A mensagem só sai da fila quando o consumidor avisa que terminou (*ack*) |
| 3. O consumidor não consegue gravar no banco | Só dar o *ack* **depois** do `COMMIT` |

O remédio 2 cria um efeito colateral. Se o consumidor grava e cai *antes* de avisar, o broker entrega de novo. Logo:

- **no máximo uma vez:** avisa antes de processar; pode perder;
- **pelo menos uma vez:** avisa depois; pode duplicar;
- **exatamente uma vez:** de ponta a ponta, entre sistemas quaisquer, a rede não permite garantir a *entrega*. O que se consegue é o *efeito* único.

A receita: **entrega "pelo menos uma vez" com consumidor idempotente**.

```python
from collections import deque

fila = deque([
    {"id": "m1", "pedido": 1, "pontos": 10},
    {"id": "m2", "pedido": 2, "pontos": 20},
])
cair_antes_do_ack = {"m1"}  # simula uma queda depois de gravar


def consumir(fila, gravar):
    while fila:
        mensagem = fila[0]            # lê sem remover
        gravar(mensagem)
        if mensagem["id"] in cair_antes_do_ack:
            cair_antes_do_ack.discard(mensagem["id"])
            continue                  # caiu: a mensagem ainda está na fila
        fila.popleft()                # ack


saldo_ingenuo = 0


def gravar_ingenuo(mensagem):
    global saldo_ingenuo
    saldo_ingenuo += mensagem["pontos"]


saldo_idempotente = 0
ja_vistas = set()


def gravar_idempotente(mensagem):
    global saldo_idempotente
    if mensagem["id"] in ja_vistas:
        return
    ja_vistas.add(mensagem["id"])     # na vida real: mesma transação do saldo
    saldo_idempotente += mensagem["pontos"]


consumir(deque(fila), gravar_ingenuo)
cair_antes_do_ack = {"m1"}
consumir(deque(fila), gravar_idempotente)
print("Correto: 30 pontos")
print("Consumidor ingênuo:    ", saldo_ingenuo)
print("Consumidor idempotente:", saldo_idempotente)
```

Saída:

```text
Correto: 30 pontos
Consumidor ingênuo:     40
Consumidor idempotente: 30
```

## Quando a mensagem é o problema

Uma mensagem com endereço malformado falha. Volta para a fila, falha de novo, para sempre, travando as de trás. É a **mensagem venenosa**.

Após algumas tentativas, mova-a para uma **fila de mensagens mortas** (*dead letter queue*) e siga em frente. E coloque um alarme nela: uma fila de mortas que ninguém olha é um jeito sofisticado de perder dados.

*Fundamentals* descreve uma versão mais ativa, o **workflow event pattern**: um processador de erros tenta *consertar* a mensagem e reenviá-la, e só o que não conseguir vai para uma pessoa.

## Ordem

Com vários consumidores, "pedido criado" e "pedido cancelado" podem ser processados fora de ordem. Ordem global obriga a ter um consumidor só. Quase sempre basta ordem **por chave**: todas as mensagens do *mesmo pedido* seguem o mesmo caminho, e pedidos diferentes andam em paralelo. É a ideia de partição do capítulo 33, aplicada a mensagens.

Consertar e reenviar também quebra a ordem. Se ela importa, segure as mensagens seguintes daquela chave.

## Situação-problema: colocar as 500 pessoas em fila

> **A cena.** "Se o problema é todo mundo ao mesmo tempo, por que não uma fila? Um consumidor pega um pedido por vez, e o primeiro leva o A12."

**A teoria.** Funciona, e é uma alternativa real à trava. O broker põe as mensagens em uma **ordem única**, e um consumidor que processa uma de cada vez dispensa a disputa. Usando o *assento como chave*, pedidos do A12 passam em sequência, e os do B7 correm em paralelo.

| | Trava no banco | Fila por assento |
|---|---|---|
| Resposta ao cliente | Na hora | Depois: exige tela de espera |
| Pico | Conexões acumulam | A fila absorve |
| Ordem | Quem obtém a trava | Quem entrou na fila |
| Simplicidade | Maior | Menor |

Mesmo com fila, **mantenha o `UPDATE` condicional**. A entrega é "pelo menos uma vez", e em uma troca de consumidores pode haver, por instantes, dois ativos para a mesma chave.

O melhor uso da fila costuma ser *antes* do sistema: uma **sala de espera virtual**, que dá uma senha a cada pessoa e libera 200 por minuto. Atende à justiça que o banco não promete, e a regra (ordem de chegada ou sorteio entre os que chegaram antes das 10h) fica explícita.

## Situação-problema: o evento chegou antes do dado

> **A cena.** O consumidor recebe "pedido 512 criado", busca o pedido 512 e recebe "não existe". Um segundo depois, existe.

**O que acontece.** Há duas causas possíveis. Ou o evento foi publicado *antes* do `COMMIT`, e o consumidor foi mais rápido; ou o consumidor leu de uma **réplica atrasada** (capítulo 32).

**A solução.** Publicar somente depois do `COMMIT` (o capítulo 46 mostra como fazê-lo sem perder eventos) e levar no evento os dados de que o consumidor precisa, para que ele não tenha de perguntar. Se precisar mesmo ler, "não encontrei" deve ser tratado como *talvez ainda não*: repita com recuo antes de desistir.

## Situação-problema: o cancelamento chegou antes da criação

> **A cena.** O serviço de pontos recebe "pedido 512 cancelado", não acha o pedido e ignora. Em seguida recebe "pedido 512 criado" e credita os pontos. O cliente ficou com pontos de um pedido cancelado.

**A teoria.** Ignorar o que não se entende é uma decisão com consequência. O consumidor descartou uma informação *verdadeira* só porque chegou cedo.

**A solução.** Ordem por chave, quando possível. Como reforço, **registrar mesmo assim**: grave "512: cancelado" sem criação. Quando a criação chegar, a marca já está lá, e nada é creditado. Outra opção é levar um número de versão em cada evento e só aplicar os mais novos que o último visto.

## Vigie a fila

A métrica principal é a **idade da mensagem mais antiga**, mais reveladora que a quantidade. Mil mensagens que escoam em 2 segundos estão bem; dez paradas há uma hora, não. E se a chegada média supera a vazão média, a fila cresce sem fim: ela absorve *picos*, não falta de capacidade.

## Como testar

Trate a entrega como hostil. Pegue uma sequência de mensagens e entregue-a ao consumidor **duplicada, fora de ordem e com uma faltando no meio**. O estado final precisa ser o mesmo da entrega perfeita, ou uma pendência visível. É mais barato descobrir isso em um teste de milissegundos que com o broker de verdade.

## Resumo

- Assíncrono desacopla no tempo: resposta rápida e tolerância, em troca de incerteza.
- Fila divide trabalho; tópico anuncia fatos.
- Comando é ordem; evento é fato passado.
- Entrega "pelo menos uma vez" mais consumidor idempotente.
- Fila de mortas com alarme; ordem por chave; vigie a idade.
- Uma fila por chave também resolve disputas, em troca de resposta tardia.
- Eventos podem chegar cedo, tarde, repetidos ou trocados: o consumidor precisa suportar os quatro.

## Para praticar

1. Verificar o estoque ao fechar a compra deve ser síncrono ou assíncrono?
2. O consumidor dá o *ack* assim que recebe e só depois grava. Qual é a garantia?

<details>
<summary>Respostas comentadas</summary>

1. Em princípio síncrono: o cliente precisa saber já se conseguiu o queijo. Assíncrono é possível se o negócio aceitar "avisaremos se houver estoque".
2. "No máximo uma vez": se cair entre o *ack* e a gravação, a mensagem se perde. Aceitável para um contador de visitas, não para pagamentos.

</details>

## O problema que fica

Com um broker, o e-mail já é outro *programa*, com código e implantação próprios, e não mais um papel do monólito. Funcionou tão bem que a equipe, agora com 40 pessoas disputando a mesma implantação, pergunta: *por que não separar o resto?*

**Fontes:** *Fundamentals*, caps. 14 e 18; *System Design Interview*, caps. 1 e 10. Ordem por chave e mensagem venenosa são complemento.

---
[← 42. Falhas de rede](42-falhas-de-rede.md) · [Sumário](SUMARIO.md) · Próximo: [44. Do monólito aos serviços →](44-do-monolito-aos-servicos.md)
