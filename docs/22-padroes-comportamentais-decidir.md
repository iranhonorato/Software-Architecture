# 22. Padrões comportamentais I: decidir o que fazer

> **Vem do capítulo 18:** polimorfismo e "o que muda, e o que fica igual?". **Do capítulo 20:** fábricas. **Do capítulo 10:** condição dentro do `UPDATE`.
> **Ao final você saberá:** trocar algoritmos, fixar um roteiro com passos variáveis, enfileirar conferências, guardar uma ação para depois e impedir passagens de situação absurdas.

Os onze padrões comportamentais tratam de *quem faz o quê*. São muitos para um capítulo. Este reúne os cinco que organizam **decisões**; o próximo, os seis que organizam **conversas e percursos**.

## Strategy

**Problema.** Há vários jeitos de fazer a mesma coisa, e a escolha muda conforme o caso.
**Solução.** Cada jeito é uma peça trocável, com a mesma interface. Quem usa recebe a peça pronta.

É o que fizemos com as formas de pagamento no capítulo 18, agora com nome. Quando há uma operação só, uma função basta:

```python
def retirada(gramas):
    return 0


def correio(gramas):
    return 1200 + gramas // 100 * 50


def motoboy(gramas):
    if gramas > 5000:
        raise ValueError("motoboy leva até 5 kg")
    return 1500


FRETES = {"retirada": retirada, "correio": correio, "motoboy": motoboy}


def cotar(gramas):
    """Usa TODAS as estratégias, sem conhecer nenhuma."""
    opcoes = {}
    for nome, calcular in FRETES.items():
        try:
            opcoes[nome] = calcular(gramas)
        except ValueError as motivo:
            opcoes[nome] = f"indisponível ({motivo})"
    return opcoes


print(cotar(700))
print(cotar(8000))
```

Saída:

```text
{'retirada': 0, 'correio': 1550, 'motoboy': 1500}
{'retirada': 0, 'correio': 5200, 'motoboy': 'indisponível (motoboy leva até 5 kg)'}
```

A tela "escolha a entrega" sai quase de graça: basta percorrer as estratégias. Com a escada de `if`, seria outra escada.

**Consequências.** Cada fórmula se testa sozinha. O custo: *alguém* ainda escolhe, em geral uma fábrica (capítulo 20), e todas precisam caber nos mesmos parâmetros. Se uma fórmula precisa do CEP e outra do peso, passe um objeto `Remessa` com os dois.

## Template Method

**Problema.** O roteiro é fixo, e só alguns passos variam.
**Solução.** A classe-mãe escreve o roteiro; as filhas preenchem os passos.

```py
class Importador:
    def importar(self, arquivo):             # o roteiro, que ninguém altera
        linhas = self.ler(arquivo)           # varia
        validas = [l for l in linhas if self.valida(l)]
        self.gravar(validas)
        self.registrar(len(linhas), len(validas))

    def valida(self, linha):                 # tem padrão; pode ser trocado
        return linha.get("quantidade", 0) > 0

class ImportadorDePlanilha(Importador):
    def ler(self, arquivo): ...
```

É o parente do Factory Method (capítulo 20), em que o passo variável é *criar* algo.

**Consequências.** Garante que ninguém esqueça de registrar. O custo é a herança: quem altera a classe-mãe pode quebrar todas as filhas. Se só um ou dois passos variam, passe-os como estratégias.

**Strategy ou Template Method?** O primeiro troca o algoritmo *inteiro*, por composição. O segundo troca *pedaços*, por herança. Na dúvida, Strategy.

## Chain of Responsibility

**Problema.** Um pedido passa por várias conferências, em ordem, e qualquer uma pode encerrá-lo. O conjunto muda com o tempo.
**Solução.** Cada conferência é uma peça; uma fila as percorre.

A lista do capítulo 6 (*entendi? quem é? pode? faz sentido?*) é exatamente isso:

```python
def formato(pedido):
    if "quantidade" not in pedido:
        return 400, "campo ausente"


def identidade(pedido):
    if not pedido.get("cliente"):
        return 401, "entre na sua conta"


def feira_aberta(pedido):
    if pedido.get("dia") != "sábado":
        return 409, "a feira está fechada"


def atender(pedido, corrente):
    for elo in corrente:
        recusa = elo(pedido)
        if recusa:
            return (*recusa, f"parou em: {elo.__name__}")
    return 201, "pedido criado"


corrente = [formato, identidade, feira_aberta]
print(atender({"quantidade": 1}, corrente))
print(atender({"quantidade": 1, "cliente": "beto", "dia": "terça"}, corrente))
print(atender({"quantidade": 1, "cliente": "beto", "dia": "sábado"}, corrente))
```

Saída:

```text
(401, 'entre na sua conta', 'parou em: identidade')
(409, 'a feira está fechada', 'parou em: feira_aberta')
(201, 'pedido criado')
```

Frameworks web chamam os elos de ***middleware***. Na versão original do GoF, cada elo conhece o próximo e decide se passa adiante; a lista percorrida por um laço é a forma mais simples de obter o mesmo efeito.

**Consequências.** Conferência nova é um item na lista. O custo: a ordem importa, como nos embrulhos do capítulo 21. E, se nenhum elo tratar o pedido, ele passa em silêncio, portanto decida o que acontece no fim da fila.

## Command

**Problema.** Uma ação precisa ser guardada, listada, executada depois ou desfeita. Uma chamada de função não deixa rastro: acontece e pronto.
**Solução.** Transformar a ação em objeto.

```python
class MudarPreco:
    def __init__(self, produto, novo):
        self.produto, self.novo, self.anterior = produto, novo, None

    def executar(self, precos):
        self.anterior = precos[self.produto]
        precos[self.produto] = self.novo

    def desfazer(self, precos):
        precos[self.produto] = self.anterior


class Painel:
    def __init__(self, precos):
        self.precos, self.feitos = precos, []

    def fazer(self, comando):
        comando.executar(self.precos)
        self.feitos.append(comando)

    def desfazer(self):
        if self.feitos:
            self.feitos.pop().desfazer(self.precos)


painel = Painel({"queijo": 4500, "mel": 3000})
painel.fazer(MudarPreco("queijo", 450))  # o produtor esqueceu um zero
painel.fazer(MudarPreco("mel", 3200))
print("depois:          ", painel.precos)
painel.desfazer()
painel.desfazer()
print("desfazendo as 2: ", painel.precos)
```

Saída:

```text
depois:           {'queijo': 450, 'mel': 3200}
desfazendo as 2:  {'queijo': 4500, 'mel': 3000}
```

Note que se desfaz **na ordem inversa**. O log do capítulo 14, com valor antigo e novo, é parente próximo desta lista.

**Consequências.** Além de desfazer, dá para registrar quem fez o quê, agendar e pôr em fila, o que será muito útil no capítulo 43. O custo é uma classe por ação. E nem tudo se desfaz: um e-mail enviado não volta. Pior, desfazer restaura o valor *antigo*, e, se outra pessoa mudou o preço no meio, a mudança dela some.

## State

**Problema.** O que se pode fazer depende da situação atual, e as verificações se espalham: `if pedido.estado == ...` em cada operação.
**Solução.** Reunir em um lugar as situações, o que cada uma permite e para onde vai.

Comece desenhando. Se o desenho não fecha, o código também não fecharia:

```text
PENDENTE ──pagar──> PAGO ──despachar──> ENVIADO ──entregar──> ENTREGUE
    │                │
    └───cancelar─────┴──────────> CANCELADO
```

Esse desenho se chama **máquina de estados**. Há duas formas de escrevê-la:

- **Uma tabela** de passagens permitidas. Boa quando a diferença entre situações é só *para onde se pode ir*. Veremos na situação-problema.
- **Uma classe por situação**, a forma do GoF. Boa quando o *comportamento* muda bastante de uma para outra:

```py
class Pendente:
    def cancelar(self, pedido):
        pedido.estado = Cancelado()            # nada foi cobrado

class Pago:
    def cancelar(self, pedido):
        pedido.pagamento.estornar(pedido.total)
        pedido.estado = Cancelado()

class Enviado:
    def cancelar(self, pedido):
        raise NaoPermitido("já saiu para entrega; peça a devolução")
```

**Consequências.** Situação nova é uma linha ou uma classe. O custo da versão com classes é que a visão do conjunto se espalha. Mantenha o desenho junto do código.

**Strategy ou State?** O desenho das classes é igual. Na Strategy, *quem usa* escolhe, e as peças não se conhecem. No State, o objeto **muda sozinho** de uma situação para outra.

## Situação-problema: o pedido cancelado que foi entregue

> **A cena.** Carla cancela às 14h00min02s. O produtor clica em "despachar" no mesmo segundo. O código usa State, com todas as passagens testadas. Mesmo assim, Carla recebe o dinheiro de volta *e* o queijo.

**O que acontece.** Cada requisição carregou o pedido do banco para a memória. As duas viram `PAGO`, situação em que tanto cancelar quanto despachar são permitidos. Cada objeto fez a passagem correta, na *sua* cópia. A última gravação venceu.

**A teoria.** Um padrão de projeto organiza o código **dentro de um processo**. Ele não sabe que existe outra cópia do mesmo pedido em outra requisição. É o "ler, decidir, gravar" do capítulo 10, e o árbitro precisa ser o banco.

**A solução.** O State decide se a passagem *faz sentido*; o banco garante que a situação de partida **ainda vale**. A condição vai junto da gravação:

```python
import sqlite3

PASSAGENS = {
    ("PENDENTE", "pagar"): "PAGO",
    ("PENDENTE", "cancelar"): "CANCELADO",
    ("PAGO", "cancelar"): "CANCELADO",
    ("PAGO", "despachar"): "ENVIADO",
    ("ENVIADO", "entregar"): "ENTREGUE",
}

banco = sqlite3.connect(":memory:")
banco.execute("CREATE TABLE pedidos (id INTEGER PRIMARY KEY, estado TEXT NOT NULL)")
banco.execute("INSERT INTO pedidos VALUES (512, 'PAGO')")
banco.commit()


def ler(id):
    return banco.execute("SELECT estado FROM pedidos WHERE id = ?", (id,)).fetchone()[0]


def passar(id, visto, acao):
    destino = PASSAGENS.get((visto, acao))
    if destino is None:
        return f"{acao}: não permitido em {visto}"
    with banco:
        r = banco.execute(
            "UPDATE pedidos SET estado = ? WHERE id = ? AND estado = ?", (destino, id, visto)
        )
    return f"{acao}: agora {destino}" if r.rowcount == 1 else f"{acao}: o pedido mudou, releia"


visto_pela_carla = ler(512)
visto_pelo_produtor = ler(512)  # as duas leituras antes de qualquer gravação
print(passar(512, visto_pela_carla, "cancelar"))
print(passar(512, visto_pelo_produtor, "despachar"))
print(passar(512, ler(512), "despachar"))
```

Saída:

```text
cancelar: agora CANCELADO
despachar: o pedido mudou, releia
despachar: não permitido em CANCELADO
```

São duas recusas diferentes. A segunda linha é a *corrida*, barrada pelo banco. A terceira é a *regra*, barrada pela tabela. O estorno só acontece depois que a passagem para `CANCELADO` for confirmada, nunca antes.

**O que custa.** Quem perde a corrida precisa reler e decidir de novo, e a tela deve explicar: "este pedido acabou de ser cancelado".

## Resumo

- Strategy troca o algoritmo; muitas vezes é só uma função.
- Template Method fixa o roteiro, ao preço da herança.
- Chain of Responsibility enfileira conferências; decida o que ocorre no fim.
- Command transforma ação em dado: guardar, listar, desfazer.
- State concentra as passagens permitidas. Desenhe antes de programar.
- Padrões organizam um processo. Entre requisições, quem arbitra é o banco.

## Para praticar

1. A Ana quer "pontos em dobro na semana do aniversário". O cálculo de pontos está em uma função só. É caso de Strategy?
2. No desenho acima, falta uma passagem importante para o negócio. Qual?

<details>
<summary>Respostas comentadas</summary>

1. Ainda não. É um multiplicador com data de início e fim, ou seja, um *dado* em uma tabela. Vira Strategy quando houver *fórmulas* diferentes convivendo, não quando muda um número.
2. O que acontece quando a entrega falha: endereço errado, ninguém em casa. De `ENVIADO` só se sai por `entregar`, e o pedido ficaria preso para sempre. Falta algo como `ENVIADO ──devolver──> DEVOLVIDO`. Procurar situações sem saída é a melhor revisão que uma máquina de estados pode receber.

</details>

## O problema que fica

Quando um pedido é pago, é preciso avisar o produtor, dar pontos, atualizar a busca e mandar um e-mail. O módulo `pedidos` chama os quatro, e portanto *conhece* os quatro. As setas de dependência do capítulo 17 estão voltando a se cruzar. Como avisar sem conhecer?

**Fontes:** complemento, com base em *Design Patterns* (Gamma, Helm, Johnson e Vlissides), capítulo sobre padrões comportamentais. A situação-problema une o padrão State ao bloqueio otimista do capítulo 10 e é elaboração própria.

---
[← 21. Padrões estruturais](21-padroes-estruturais.md) · [Sumário](SUMARIO.md) · Próximo: [23. Padrões comportamentais: conversar →](23-padroes-comportamentais-conversar.md)
