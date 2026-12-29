# 47. Sagas: transações sem transação

> **Vem do capítulo 46:** cada serviço tem seu banco e nenhum `ROLLBACK` alcança todos. **Dos capítulos 42 e 43:** idempotência, repetição e mensagens.
> **Ao final você saberá:** coordenar uma operação entre serviços, desfazer pela compensação e escolher entre orquestração e coreografia.

## A compra, agora espalhada

```text
1. Pedidos:    criar pedido            (banco A)
2. Pagamentos: cobrar R$ 45            (banco B + operadora do cartão)
3. Entregas:   agendar coleta          (banco C)
```

No monólito era um `BEGIN ... COMMIT`. Agora cada passo confirma *sozinho*. Se o 3 falha, 1 e 2 já valeram.

### ACID e BASE

Uma transação distribuída perde as garantias do capítulo 10, uma por uma:

- **Atomicidade:** vale dentro de cada serviço, não para a compra toda.
- **Consistência:** há momentos com cobrança sem entrega.
- **Isolamento:** outros já enxergam o pedido ainda em andamento.
- **Durabilidade:** só de cada parte.

O nome jocoso do oposto de ácido é **BASE**: *basic availability, soft state, eventual consistency*. O termo mais útil é *soft state*: a operação passa por um **estado intermediário visível**, e o projeto precisa lidar com ele.

### E a confirmação em duas fases?

Existe um protocolo que mantém a atomicidade entre bancos, o **2PC** (*two-phase commit*). (Não confunda com o *bloqueio* em duas fases do capítulo 11.) Um **coordenador** conduz, e cada passo é anotado no log *antes* de ser comunicado, pelo motivo do capítulo 14:

```text
Fase 1   Coordenador: "preparem-se"
         Cada banco:  garante no disco que conseguirá confirmar,
                      anota <pronto> e responde "pronto", ou "não posso"
Fase 2   Todos prontos?  Coordenador anota <confirma> e avisa a todos
         Algum não?      Coordenador anota <desfaz> e avisa a todos
```

O instante decisivo é a anotação `<confirma>` no log do coordenador. Antes dela, tudo pode ser desfeito; depois, não.

E se alguém cai? Ao voltar, o participante consulta o próprio log:

| Última anotação | O que ele faz |
|---|---|
| Nada, ou "não posso" | Desfaz sozinho: sem o "pronto" dele, ninguém pode ter confirmado |
| `<confirma>` ou `<desfaz>` | Termina o que já estava decidido |
| **`<pronto>`** | **Não sabe.** Precisa perguntar aos outros |

A última linha é o defeito do protocolo. Quem disse "pronto" entregou o direito de decidir. Se o coordenador sumiu, e ninguém mais sabe o resultado, esse banco fica **em dúvida**: não pode confirmar nem desfazer, e *continua segurando as travas*. O estoque de queijo fica parado até o coordenador voltar.

Por isso o 2PC serve bem *dentro* de um produto de banco distribuído, que replica o próprio coordenador por consenso (capítulo 34) para que ele não suma. Entre serviços pela rede, quase sempre se evita. E a operadora do cartão não participará do seu protocolo.

## A ideia da saga

Uma **saga** é uma sequência de transações locais. Se uma falha, executam-se **compensações**: ações que *neutralizam* as anteriores, na ordem inversa. A ideia vem de um artigo de 1987, bem antes dos microsserviços.

| Passo | Compensação |
|---|---|
| Criar pedido | Cancelar pedido |
| Cobrar | Estornar |
| Agendar coleta | Desmarcar coleta |

Compensar **não é voltar no tempo**. O `ROLLBACK` faz como se nada tivesse acontecido; o estorno é um *fato novo*. O cliente verá a cobrança e o estorno na fatura, e pode ter recebido um e-mail no meio. Algumas ações nem têm compensação: não se "desenvia" um e-mail.

```python
class Falha(Exception):
    pass


def passo(nome, falha=False):
    def executar():
        if falha:
            raise Falha(nome)
        print(f"  ok        {nome}")
    return executar


def executar_saga(passos):
    concluidos = []
    for acao, compensacao in passos:
        try:
            acao()
            concluidos.append(compensacao)
        except Falha as erro:
            print(f"  FALHOU    {erro}")
            for desfazer in reversed(concluidos):
                desfazer()
            return "CANCELADA"
    return "CONCLUÍDA"


def compra(entrega_falha):
    return [
        (passo("criar pedido"), passo("cancelar pedido")),
        (passo("cobrar R$ 45"), passo("estornar R$ 45")),
        (passo("agendar coleta", entrega_falha), passo("desmarcar coleta")),
    ]


print("Compra 1:")
print("  =>", executar_saga(compra(entrega_falha=False)))
print("Compra 2:")
print("  =>", executar_saga(compra(entrega_falha=True)))
```

Saída:

```text
Compra 1:
  ok        criar pedido
  ok        cobrar R$ 45
  ok        agendar coleta
  => CONCLUÍDA
Compra 2:
  ok        criar pedido
  ok        cobrar R$ 45
  FALHOU    agendar coleta
  ok        estornar R$ 45
  ok        cancelar pedido
  => CANCELADA
```

O exemplo mostra a lógica, mas guarda `concluidos` na memória. Se *este* programa cair no meio, ninguém compensa. Uma saga real grava seu progresso em banco a cada passo, para poder retomar.

## Reduzir o que precisa ser desfeito

**Ordene os passos por risco.** Primeiro o que pode falhar e é fácil de desfazer; por último, o que não tem volta. O ponto a partir do qual a saga só pode seguir adiante chama-se **ponto sem retorno**.

**Reserve em vez de efetivar.** Cartões permitem *autorizar* (bloqueia o valor) e depois *capturar* (cobra). Cancelar uma autorização é bem mais suave que estornar:

```text
criar pedido PENDENTE -> autorizar cartão -> agendar coleta -> capturar -> enviar e-mail
└─────────── pode ser desfeito sem trauma ──────────────┘   └─ só para a frente ─┘
```

Depois do ponto sem retorno, uma falha não se compensa: *repete-se* até conseguir. Por isso cada passo precisa ser idempotente.

**E se a compensação falhar?** Repita com recuo. Se persistir, registre e chame uma pessoa. Não há automação para tudo, e um painel de "sagas travadas" faz parte do projeto.

## Conviver com o meio do caminho

Sem isolamento, outros veem o estado intermediário. Dê **nome** a ele, em vez de fingir que não existe:

```text
          ┌──────────> CANCELADO
          |                ^
PENDENTE ─┴─> AUTORIZADO ──┴─> CONFIRMADO ──> ENTREGUE
```

É a **máquina de estados** do capítulo 22: uma lista de situações e das passagens permitidas. Com ela a tela mostra "processando pagamento" com honestidade, e o código recusa o absurdo, como entregar um pedido cancelado. Também fica fácil encontrar os esquecidos: "pedidos PENDENTES há mais de 1 hora".

*The Hard Parts* sugere ir além e perguntar se é preciso compensar. Se o agendamento da coleta falhou, talvez baste marcar "aguardando agendamento" e tentar depois, com a venda *preservada*. Administrar o estado costuma ser melhor para o cliente que desfazer tudo.

## Situação-problema: a saga completa do assento A12

> **A cena.** Ingressos e Pagamentos são serviços separados. Beto reservou, pagou, e a aprovação chegou depois que a reserva venceu e a Carla ficou com o A12. Os capítulos 10 e 42 mostraram peças da resposta; aqui elas se juntam.

```text
1. Ingressos:  reservar A12 com prazo     falhou? fim, nada a desfazer
2. Pagamentos: AUTORIZAR R$ 80            falhou? liberar o assento
3. Ingressos:  confirmar, se ainda é dele falhou? cancelar a autorização
   ──────────────── ponto sem retorno ────────────────
4. Pagamentos: CAPTURAR                   falhou? repetir até conseguir
5. Enviar o ingresso                      falhou? repetir até conseguir
```

O passo 3 é o juiz: um `UPDATE` com `WHERE reservado_por = 'beto'`. Se alterar 0 linhas, a autorização é cancelada, e Beto nem chega a ver a cobrança. Note a ordem: *confirmar o assento antes de capturar o dinheiro*. Se fosse ao contrário, todo atraso viraria estorno na fatura.

E se a captura do passo 4 for recusada em definitivo? É raro, pois o valor já estava bloqueado, mas acontece. É caso de negócio: cobrar de outra forma ou cancelar o ingresso, com alguém acompanhando.

## Situação-problema: o estorno que apagou o trabalho dos outros

> **A cena.** A compra falhou e a compensação do estoque foi executada: "volte o estoque para 10", o valor de antes da compra. Só que, no meio-tempo, outras três pessoas compraram. O sistema agora anuncia três queijos que não existem.

**A teoria.** Em uma saga, entre a ação e a compensação **outros trabalharam**. O `ROLLBACK` pode restaurar o valor antigo porque segurava a trava; a compensação, não. A regra: ação seguida de compensação deve dar o mesmo resultado que nenhuma das duas, *não importa o que aconteça entre elas*.

**A solução.** Compense com o **movimento inverso**, e não com a fotografia: `estoque = estoque + 1`. Registre o identificador da reserva desfeita, para que repetir a compensação não some duas vezes.

Curiosamente, é o oposto do log do capítulo 14, que guarda valores para poder repetir. Lá ninguém mais mexia no dado durante a recuperação; aqui, sim.

**O que custa.** Ações sem inverso exato ("definir a descrição como X") precisam guardar a versão e só compensar se ninguém alterou depois.

## Situação-problema: o cancelamento que chegou antes da cobrança

> **A cena.** O orquestrador pede a autorização e não recebe resposta. Por precaução, manda cancelar. O cancelamento chega *primeiro*: "não há o que cancelar, ok". Depois chega a autorização atrasada, que é aceita. O dinheiro do Beto fica bloqueado para sempre.

**A teoria.** Compensar algo que *não se sabe se aconteceu* exige que o destino entenda a ordem trocada. É o "cancelado antes de criado" do capítulo 43, agora com dinheiro.

**A solução.** Ao receber o cancelamento de uma operação desconhecida, o serviço grava uma **lápide**: "a operação X está cancelada". Quando a X chegar, é recusada. Isso exige que o identificador da operação seja criado pelo orquestrador *antes* da primeira tentativa.

## Situação-problema: dois orquestradores para a mesma saga

> **A cena.** O orquestrador 1 congela. O 2 assume suas sagas paradas. O 1 descongela e continua de onde estava. Dois maestros, uma orquestra.

É a trava vencida do capítulo 30. A defesa é dupla: cada avanço é um `UPDATE sagas SET passo = 3 WHERE id = ? AND passo = 2`, em que o segundo a tentar altera 0 linhas e para; e cada passo leva a mesma chave de idempotência, de modo que executá-lo duas vezes não dobre o efeito.

## Situação-problema: já usaram o que eu ia desfazer

> **A cena.** O pedido foi confirmado, o serviço de pontos creditou 80 pontos, e o Beto os trocou por um queijo. A saga então falha e tenta estornar os pontos. O saldo está zerado.

**O que acontece.** Sem isolamento, outros agiram com base em um estado provisório. *The Hard Parts* chama isso de *efeito colateral* e lembra que a própria compensação pode falhar.

**A solução.** Não deixe que o provisório seja *gasto*: credite os pontos como `pendentes` e libere-os só após o ponto sem retorno. Se já foi usado, o negócio decide entre saldo negativo e prejuízo assumido. A decisão deve estar escrita antes de acontecer.

## Quem coordena?

**Orquestração:** um coordenador conhece o fluxo e chama cada um. É o maestro.

**Coreografia:** ninguém coordena. Cada serviço ouve eventos e publica os seus. São dançarinos que conhecem seus passos.

```text
Orquestração                        Coreografia

      Orquestrador                  Pedidos ──PedidoCriado──> Pagamentos
     /     |      \                    ^                          |
Pedidos Pagam. Entregas                |                  PagamentoAutorizado
                                       |                          v
                                       └───ColetaAgendada──── Entregas
```

| | Orquestração | Coreografia |
|---|---|---|
| Entender o fluxo | Está em um lugar | Espalhado |
| Tratar erros | Centralizado | Cada um precisa saber desfazer |
| Saber em que ponto está | Pergunte ao orquestrador | Difícil |
| Acoplamento | Todos ligados a um centro | Mais frouxo |
| Escala e resposta | O centro pode ser gargalo | Melhor |

A regra de bolso de *The Hard Parts*: **quanto mais complexo o fluxo, sobretudo nos erros, mais a orquestração compensa**. Coreografia brilha em fluxos simples com poucos erros.

A Feirinha usa as duas. A compra é *orquestrada*, porque tem dinheiro, erros e compensações. O que vem depois dela (e-mail, pontos, busca) é *coreografado* pelo evento `PedidoConfirmado`.

## Três dimensões que se combinam

*The Hard Parts* cruza três escolhas: comunicação (síncrona ou assíncrona), consistência (atômica ou eventual) e coordenação (orquestrada ou coreografada). São oito combinações, com nomes bem-humorados. Três bastam para orientar:

- ***Epic Saga*** (síncrona, atômica, orquestrada): imita o monólito. É familiar, e a mais acoplada de todas.
- ***Fairy Tale*** (síncrona, **eventual**, orquestrada): relaxa só a atomicidade e simplifica muito. Um ótimo ponto de partida.
- ***Horror Story*** (assíncrona, atômica, coreografada): exige tudo-ou-nada sem coordenador e sem ordem. O nome é o aviso.

A lição: **a exigência de atomicidade é o que mais encarece**. Antes de projetar uma saga atômica, pergunte ao negócio se ela é mesmo necessária.

## A melhor saga é a que não existe

Se dois serviços vivem numa saga entre si, com compensações complexas, volte ao capítulo 44: "precisam gravar tudo ou nada" é razão para **juntar**. Foi por isso que Pedidos e Estoque ficaram no mesmo serviço, e a reserva do queijo continua sendo um `UPDATE` com `WHERE`.

## Como testar

Uma saga de cinco passos tem poucos caminhos, e dá para testar **todos**: para cada passo, uma execução em que ele falha, uma em que ele executa mas a resposta se perde e uma em que o orquestrador cai logo depois. Ao fim de cada uma, confira a invariante: *ou tudo valeu, ou tudo foi compensado, ou há uma pendência registrada*. Nunca um quarto caso, em que ninguém sabe.

## Resumo

- Saga: transações locais em sequência, com compensações no lugar do `ROLLBACK`.
- 2PC dá atomicidade, mas quem disse "pronto" fica preso se o coordenador some.
- Compensar é um fato novo, visível, e nem sempre possível. Use o movimento inverso, não o valor antigo.
- Deixe o irreversível por último; prefira reservar a efetivar.
- Nomeie os estados intermediários e grave o progresso.
- Compensação pode chegar antes da ação, falhar ou encontrar o valor já gasto: trate os três.
- Orquestre o complexo, coreografe o simples.
- Antes de fazer uma saga, veja se dá para juntar os serviços.

## Para praticar

1. Em qual posição da saga deve ficar "enviar e-mail de confirmação"?
2. O orquestrador cai depois de autorizar o cartão e antes de agendar a coleta. O que precisa existir para ele se recuperar?

<details>
<summary>Respostas comentadas</summary>

1. No fim, depois do ponto sem retorno, pois não há como desenviar. Melhor ainda fora da saga, como reação ao evento.
2. O progresso gravado em banco ("cartão autorizado, falta a coleta"), um processo que retome sagas paradas e passos idempotentes, já que ele não sabe se o pedido de coleta chegou a sair.

</details>

## O problema que fica

Os eventos entraram pela porta dos fundos: primeiro o e-mail, depois os pontos, a busca, as cópias entre serviços. Hoje quase tudo na Feirinha reage a algum fato. Alguém propõe assumir isso de vez: e se os eventos fossem o *centro* do sistema, e não um acessório?

**Fontes:** *The Hard Parts*, caps. 9, 11 e 12. *Database Systems: The Complete Book*, cap. 19 (2PC com seu log e recuperação; sagas e a propriedade da compensação). Ponto sem retorno, autorização/captura e lápides são complemento.

---
[← 46. Dados distribuídos](46-dados-distribuidos.md) · [Sumário](SUMARIO.md) · Próximo: [48. Arquitetura orientada a eventos →](48-arquitetura-orientada-a-eventos.md)
