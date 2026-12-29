# 48. Arquitetura orientada a eventos

> **Vem do capítulo 43:** filas, tópicos, comando e evento. **Do capítulo 46:** caixa de saída, versões e cópias com um só dono. **Do capítulo 47:** orquestração e coreografia. **Do capítulo 14:** o log.
> **Ao final você saberá:** a diferença entre *usar* eventos e *organizar o sistema* por eles, o que pôr dentro de um evento, como guardar fatos em vez de estados e por que reler o passado pode ser perigoso.

## De acessório a centro

No capítulo 43, os eventos eram um acessório: a compra acontecia por chamadas, e o e-mail saía depois. Em uma **arquitetura orientada a eventos**, eles são a forma principal de o sistema andar.

| | Orientada a pedidos | Orientada a eventos |
|---|---|---|
| Quem começa | Alguém pede e espera a resposta | Algo acontece, e quem se interessa reage |
| Quem conhece quem | Quem pede conhece quem atende | Quem publica não conhece ninguém |
| Pergunta natural | "Qual é o saldo?" | "O que fazer quando o saldo mudar?" |
| Boa em | Consultas e decisões na hora | Reações, picos, muitos interessados |
| Ruim em | Avisar muitos | Responder "deu certo?" |

As duas convivem. Consultar o catálogo é um pedido; o que segue a uma venda são reações.

## Duas topologias

*Fundamentals* descreve dois arranjos, e você já conhece os dois pelos nomes do capítulo anterior:

```text
Broker (coreografia)                    Mediador (orquestração)

PedidoPago ─> [Pontos] ─> PontosDados   PedidoPago ─> [Mediador]
          └─> [Rotas]  ─> RotaPronta                   │ 1. "crie a rota"  ─> [Rotas]
                          └─> [Avisos]                 │ 2. "avise"         ─> [Avisos]
```

- **Broker:** cada um reage e publica o que fez. Muito desacoplado e rápido. Ninguém sabe se o fluxo terminou.
- **Mediador:** um componente conhece os passos, envia *comandos* e acompanha. Dá controle e retomada; vira ponto de acoplamento.

A regra continua a mesma: fluxo com erros e dinheiro pede mediador; reações soltas, broker.

Uma prática útil no broker: publique o que você fez **mesmo que ninguém ouça ainda**. `RotaPronta` sem ouvintes é uma porta aberta para o futuro. O custo é pequeno, desde que o evento já faça sentido para o negócio.

## O que vai dentro do evento?

É a decisão mais frequente e a que mais causa arrependimento.

| | Magro | Gordo |
|---|---|---|
| Exemplo | `{"pedido": 512}` | `{"pedido": 512, "itens": [...], "endereco": {...}}` |
| Quem ouve | Precisa perguntar o resto | Tem tudo |
| Se quem publicou cair | O ouvinte para | O ouvinte segue |
| Contrato | Pequeno | Grande: cada campo é uma promessa |
| Dado sensível | Fica com o dono | Espalha-se por todos os ouvintes |
| Risco típico | Ler um estado *mais novo* que o do evento | Mensagens enormes, campos que ninguém usa |

Um meio-termo que funciona: o identificador, a **versão** (capítulo 46) e os dados *do fato*. Em `PedidoPago` cabem total, itens e endereço de entrega. Não cabe o cadastro completo do cliente.

Eventos são contratos, com as regras do capítulo 5: acrescentar campo é seguro; renomear ou mudar o sentido, não. Para uma mudança incompatível, publique `PedidoPago.v2` ao lado da v1 e aposente a antiga quando ninguém mais a ouvir. E há um agravante: eventos *guardados* há dois anos serão lidos pelo código de amanhã.

## Guardar fatos em vez de estado

Uma tabela comum guarda **como as coisas estão**. O saldo de pontos do Beto é 30. Por quê? Ninguém sabe; os valores anteriores foram sobrescritos.

No ***event sourcing***, guarda-se **o que aconteceu**, e o estado é calculado a partir dos fatos. O banco faz isso há muito tempo: é o log do capítulo 14, promovido a dado principal. A contabilidade faz há séculos: não se apaga um lançamento errado, lança-se um estorno.

```python
FATOS = [
    {"dia": 1, "tipo": "PontosGanhos", "pontos": 45, "pedido": 512},
    {"dia": 3, "tipo": "PontosGanhos", "pontos": 45, "pedido": 512},  # duplicado por engano
    {"dia": 5, "tipo": "PontosTrocados", "pontos": 15},
    {"dia": 8, "tipo": "PontosCorrigidos", "pontos": -45, "motivo": "pedido 512 em dobro"},
]


def aplicar(saldo, fato):
    if fato["tipo"] == "PontosTrocados":
        return saldo - fato["pontos"]
    return saldo + fato["pontos"]


def saldo(ate_o_dia, partida=(0, 0)):
    """partida: (saldo, dia) de uma fotografia já calculada."""
    valor, desde = partida
    lidos = [f for f in FATOS if desde < f["dia"] <= ate_o_dia]
    for fato in lidos:
        valor = aplicar(valor, fato)
    return valor, f"{len(lidos)} fatos lidos"


print("hoje:            ", saldo(ate_o_dia=10))
print("como era no dia 5:", saldo(ate_o_dia=5))
fotografia = (saldo(ate_o_dia=5)[0], 5)
print("hoje, da foto:   ", saldo(ate_o_dia=10, partida=fotografia))
print("por que mudou?   ", [f["motivo"] for f in FATOS if "motivo" in f])
```

Saída:

```text
hoje:             (30, '4 fatos lidos')
como era no dia 5: (75, '3 fatos lidos')
hoje, da foto:    (30, '1 fatos lidos')
por que mudou?    ['pedido 512 em dobro']
```

O erro do dia 3 não sumiu: foi *corrigido*, e a correção se explica. É possível responder "quanto ele tinha no dia 5?", coisa que a tabela de saldo não faz. E a fotografia evita reler tudo. São as mesmas peças do capítulo 14, *checkpoint* mais log.

**Quando vale:** dinheiro, pontos, estoque, tudo o que será auditado ou contestado. **O que custa:**

- Consultas como "quem tem mais de 100 pontos?" exigem uma tabela calculada à parte. Daí o *event sourcing* quase sempre andar com o CQRS (capítulo 46).
- Os fatos são eternos, inclusive os mal desenhados.
- **Dados pessoais** em fatos imutáveis colidem com o direito de exclusão. Guarde no fato só um identificador, e os dados pessoais em uma tabela que se possa apagar.

### Três ideias que se confundem

| Ideia | O que é | Precisa das outras? |
|---|---|---|
| Arquitetura orientada a eventos | Partes *conversam* por eventos | Não |
| *Event sourcing* | Uma parte *guarda* seus dados como fatos | Não. Pode ser um módulo do monólito |
| CQRS | Escrita e leitura usam modelos separados | Não |

A Feirinha usa a primeira entre serviços e a segunda **só** no extrato de pontos e no de repasses. No catálogo, seria custo sem ganho: ninguém pergunta como estava a foto do queijo em março.

## Situação-problema: reler o passado mandou 30 mil e-mails

> **A cena.** A tabela de pontos tem um erro de cálculo. "Sem problema: apagamos e recalculamos a partir dos eventos." Reprocessam-se dois anos de `PedidoPago`. A tabela fica perfeita. E 30 mil clientes recebem "sua compra foi aprovada" por pedidos de 2025.

**O que acontece.** O mesmo ouvinte fazia duas coisas: calculava os pontos e enviava o e-mail. Para ele, um evento relido é igual a um novo.

**A teoria.** Há dois tipos de reação a um fato:

- **projeção:** calcula um estado a partir dos fatos. Pode ser refeita quantas vezes se quiser;
- **efeito:** age no mundo, como cobrar ou enviar. Acontece uma vez, e não se repete ao reler.

A idempotência por identificador (capítulo 43) ajudaria, mas só se os registros de "já enviado" de dois anos atrás ainda existissem.

**A solução.** Nunca misturar os dois no mesmo ouvinte:

```python
FATOS = [{"id": n, "cliente": c, "total": t} for n, (c, t) in enumerate(
    [("beto", 4500), ("carla", 3000), ("beto", 2000)], start=1)]


class Pontos:  # projeção: pode ser apagada e refeita
    def __init__(self, divisor):
        self.divisor, self.saldos = divisor, {}

    def ouvir(self, fato):
        ganho = fato["total"] // self.divisor
        self.saldos[fato["cliente"]] = self.saldos.get(fato["cliente"], 0) + ganho


class Email:  # efeito: tem posição própria e nunca volta atrás
    def __init__(self):
        self.ultimo, self.enviados = 0, 0

    def ouvir(self, fato):
        if fato["id"] > self.ultimo:
            self.enviados += 1
            self.ultimo = fato["id"]


def entregar(fatos, *ouvintes):
    for fato in fatos:
        for ouvinte in ouvintes:
            ouvinte.ouvir(fato)


pontos, email = Pontos(divisor=1000), Email()  # o divisor estava errado
entregar(FATOS, pontos, email)
print("com o erro: ", pontos.saldos, "| e-mails:", email.enviados)

novos_pontos = Pontos(divisor=100)
entregar(FATOS, novos_pontos)  # só a projeção relê o passado
print("recalculado:", novos_pontos.saldos, "| e-mails:", email.enviados)
```

Saída:

```text
com o erro:  {'beto': 6, 'carla': 3} | e-mails: 3
recalculado: {'beto': 65, 'carla': 30} | e-mails: 3
```

Repare que a tabela nova foi construída **ao lado** da antiga. Só depois de conferida ela assume, e os clientes nunca veem saldos zerados no meio.

**O que custa.** Dois ouvintes onde havia um, cada um com sua posição. E a posição do efeito é um dado precioso: perdê-la é voltar ao começo da história, com 30 mil e-mails.

## O preço do conjunto

- **Entender:** o fluxo não está escrito em lugar nenhum. Mantenha um **catálogo de eventos**: nome, significado, dono, quem ouve.
- **Depurar:** sem o identificador de correlação (capítulo 43), não se reconstitui um caso.
- **Testar:** cada parte é fácil; o todo, difícil.
- **Prazo:** é preciso vigiar o que *não* aconteceu. "Pedido pago há uma hora sem rota" é um alarme que ninguém publica sozinho.
- **O broker** virou a peça mais crítica do sistema. Faça a ele as perguntas do capítulo 32.

## Resumo

- Usar eventos é uma técnica; organizar-se por eles é um estilo.
- Broker para reações soltas; mediador quando há erros e ordem.
- Evento leva identificador, versão e os dados do fato. É contrato.
- *Event sourcing* guarda o que aconteceu e calcula o estado. Reserve ao que precisa de história.
- Eventos, *event sourcing* e CQRS são independentes.
- Separe projeção de efeito antes de precisar reler o passado.
- Vigie o que deveria ter acontecido e não aconteceu.

## Para praticar

1. Um serviço publica `ClienteAtualizado` com o cadastro inteiro a cada mudança. Quem ouve quer só saber se o *endereço* mudou. Que melhoria você sugere?
2. A equipe quer trocar todas as chamadas por eventos, inclusive "qual é o preço deste produto?". O que você diz?

<details>
<summary>Respostas comentadas</summary>

1. Eventos que digam o *fato*: `EnderecoAlterado`. "Atualizado" não conta o que houve e obriga cada ouvinte a comparar o antigo com o novo. De quebra, param de circular dados pessoais desnecessários.
2. Uma pergunta que espera resposta é um pedido. Fazê-la por eventos exige publicar a pergunta, esperar, casar a resposta com a pergunta e tratar a demora: refaz-se, com mais peças, uma chamada comum. Ou se chama, ou se mantém uma cópia dos preços alimentada por eventos.

</details>

## O problema que fica

Eventos são um dos estilos distribuídos, e não o único. A palavra "microsserviços" já apareceu várias vezes sem que a examinássemos por inteiro, e há quem proponha tirar o banco do caminho, ou até os servidores. O que são essas outras formas, e que preço cobram?

**Fontes:** *Fundamentals*, cap. 14 (topologias de broker e mediador, comparação com o modelo de pedidos); *The Hard Parts*, caps. 11 e 12. *Event sourcing*, conteúdo dos eventos e a distinção entre projeção e efeito são complemento.

---
[← 47. Sagas](47-sagas.md) · [Sumário](SUMARIO.md) · Próximo: [49. Outros estilos distribuídos →](49-outros-estilos-distribuidos.md)
