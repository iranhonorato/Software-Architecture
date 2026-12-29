# 23. Padrões comportamentais II: conversar sem se conhecer

> **Vem do capítulo 22:** decisões viraram peças, e sobrou o módulo que precisa avisar todo mundo. **Do capítulo 17:** dependências sem ciclo. **Dos capítulos 10 e 11:** transações, e efeitos externos só depois do `COMMIT`.
> **Ao final você saberá:** avisar interessados sem depender deles, percorrer dados grandes aos poucos, guardar e restaurar estado, acrescentar operações e avaliar regras escritas pelo negócio.

## Observer

**Problema.** Algo aconteceu, e vários outros precisam saber. Quem avisa não deveria conhecer todos.
**Solução.** Os interessados se inscrevem. Quem tem a novidade percorre a lista de inscritos e avisa cada um.

É a assinatura de uma revista: a editora não sabe quem você é nem o que fará com ela; só tem uma lista de endereços.

```python
class Avisos:
    def __init__(self):
        self.inscritos = {}

    def inscrever(self, evento, funcao):
        self.inscritos.setdefault(evento, []).append(funcao)

    def publicar(self, evento, dados):
        for funcao in self.inscritos.get(evento, []):
            funcao(dados)


def pagar(pedido, avisos):  # o módulo de pedidos não conhece mais ninguém
    pedido["estado"] = "PAGO"
    avisos.publicar("pedido_pago", pedido)


pontos = {}


def dar_pontos(pedido):
    pontos[pedido["cliente"]] = pedido["total"] // 100


avisos = Avisos()
avisos.inscrever("pedido_pago", dar_pontos)
avisos.inscrever("pedido_pago", lambda p: print("produtor: separar o pedido", p["id"]))

pagar({"id": 512, "cliente": "beto", "total": 4500}, avisos)
print("pontos:", pontos)
```

Saída:

```text
produtor: separar o pedido 512
pontos: {'beto': 45}
```

As setas se inverteram:

```text
Antes:   pedidos ──> pontos, produtor, busca, e-mail

Depois:  pontos, produtor, busca, e-mail ──> evento "pedido_pago" <── pedidos
```

Um programa de fidelidade novo se inscreve, e o módulo `pedidos` não muda uma linha.

**Consequências.** O acoplamento cai, e a clareza também: lendo `pagar`, não se vê o que acontece depois. Além disso, nesta forma tudo ainda roda **no mesmo processo e na mesma hora**. O Observer desacopla o *conhecimento*, não o *tempo*. A situação-problema mostra o que isso causa, e o capítulo 43 trata da versão que atravessa a rede.

## Mediator

**Problema.** Muitas peças conversam com muitas, e cada uma conhece as demais.
**Solução.** Um centro da conversa. Todas falam só com ele, como os aviões falam com a torre e não entre si.

Na tela de compra: mudar a entrega altera o frete, que altera o total, que altera as parcelas; escolher "retirada" esconde o endereço. Cinco campos que se conhecem formam até 20 ligações dirigidas. Com o centro, são cinco campos ligados a um só ponto:

```py
class TelaDeCompra:                      # o mediador
    def mudou(self, campo):
        if campo is self.entrega:
            self.endereco.visivel = self.entrega.valor != "retirada"
            self.frete.valor = cotar(self.entrega.valor)
        self.total.valor = self.subtotal + self.frete.valor
        self.parcelas.atualizar(self.total.valor)
```

**Consequências.** O fluxo fica legível em um lugar. O custo é que esse lugar cresce e pode virar o objeto que sabe tudo.

**Observer ou Mediator?** No Observer, ninguém coordena: cada interessado reage. No Mediator, alguém conduz. É a escolha entre *espalhar* e *centralizar* o fluxo, e ela voltará em escala muito maior no capítulo 47.

## Iterator

**Problema.** Percorrer uma coleção sem saber como ela é guardada, e sem carregar tudo de uma vez.
**Solução.** Um objeto que entrega um item por vez e lembra onde parou.

Está embutido em quase toda linguagem: o `for` do Python é um Iterator. O valor aparece quando a coleção é grande. Este percorre uma tabela em lotes, continuando de onde parou (capítulo 9), e quem usa vê apenas um `for`:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.execute("CREATE TABLE pedidos (id INTEGER PRIMARY KEY, total INTEGER)")
banco.executemany("INSERT INTO pedidos (total) VALUES (?)", [(1000,)] * 2500)
consultas = 0


def todos_os_pedidos(lote=1000):
    global consultas
    ultimo = 0
    while True:
        consultas += 1
        linhas = banco.execute(
            "SELECT id, total FROM pedidos WHERE id > ? ORDER BY id LIMIT ?", (ultimo, lote)
        ).fetchall()
        yield from linhas
        if len(linhas) < lote:
            return
        ultimo = linhas[-1][0]


print("soma:", sum(total for _, total in todos_os_pedidos()))
print("consultas:", consultas)

consultas = 0
print("primeiro:", next(todos_os_pedidos()))
print("consultas:", consultas)
```

Saída:

```text
soma: 2500000
consultas: 3
primeiro: (1, 1000)
consultas: 1
```

Nunca há mais de mil linhas na memória, e quem só quer a primeira não paga pelas outras.

**Consequências.** Memória constante e código simples. O custo é a ilusão de que é tudo de graça: um `for` inocente pode esconder consultas ao banco, e um iterador já percorrido não volta ao início.

## Memento

**Problema.** Voltar a um estado anterior sem expor o interior do objeto.
**Solução.** O próprio objeto produz uma **fotografia** de si e sabe restaurá-la. Quem a guarda não a examina.

```py
class Cesta:
    def fotografar(self):
        return tuple(self._itens)        # uma cópia imutável
    def restaurar(self, foto):
        self._itens = list(foto)

foto = cesta.fotografar()
cesta.aplicar_sugestoes()
if cliente_nao_gostou:
    cesta.restaurar(foto)
```

**Command ou Memento?** O Command guarda *o que foi feito* e sabe inverter. O Memento guarda *como estava*. São as duas ideias do capítulo 14: o log e a cópia. A fotografia é mais simples e ocupa mais espaço; use-a quando inverter a ação for difícil.

## Visitor

**Problema.** Um conjunto de classes é estável, mas as *operações* sobre elas não param de crescer: preço, peso, nota fiscal, exportação.
**Solução.** Pôr cada operação fora das classes, em um lugar que sabe tratar todos os tipos.

É a resposta ao custo apontado no capítulo 18: com polimorfismo, operação nova mexe em todas as classes. O Visitor inverte: **operação nova é fácil, tipo novo é difícil**. Em Python há uma forma curta:

```py
from functools import singledispatch

@singledispatch
def nota_fiscal(item):
    raise TypeError(f"não sei emitir nota de {type(item).__name__}")

@nota_fiscal.register
def _(item: Produto): ...

@nota_fiscal.register
def _(item: Kit): ...
```

Na versão do GoF, para linguagens sem esse recurso, cada classe tem um método `aceitar(visitante)`, que chama de volta `visitante.visitar_produto(self)`.

**Consequências.** `Produto` não acumula métodos fiscais. O custo é que ele precisa expor seus dados, e esquecer um tipo só aparece na execução. É raro fora de compiladores e editores de documentos.

## Interpreter

**Problema.** O negócio quer combinar regras simples de muitas formas, sem pedir programação a cada vez.
**Solução.** Cada regra é um pequeno objeto que sabe se avaliar, e as combinações também são regras. É um Composite (capítulo 21) de condições.

```python
class Regra:
    def __init__(self, teste, texto):
        self.vale, self.texto = teste, texto

    def __and__(self, outra):
        return Regra(lambda p: self.vale(p) and outra.vale(p), f"({self.texto} E {outra.texto})")

    def __or__(self, outra):
        return Regra(lambda p: self.vale(p) or outra.vale(p), f"({self.texto} OU {outra.texto})")


def minimo(centavos):
    return Regra(lambda p: p["total"] >= centavos, f"total >= {centavos}")


primeira_compra = Regra(lambda p: p["compras"] == 0, "primeira compra")
aniversario = Regra(lambda p: p["aniversario"], "aniversário")

cupom = minimo(5000) & (primeira_compra | aniversario)
print(cupom.texto)
print("Beto: ", cupom.vale({"total": 6000, "compras": 3, "aniversario": True}))
print("Carla:", cupom.vale({"total": 4000, "compras": 0, "aniversario": False}))
```

Saída:

```text
(total >= 5000 E (primeira compra OU aniversário))
Beto:  True
Carla: False
```

A regra que decide é a mesma que se explica na tela. Aplicado assim, a condições de negócio, o padrão também é chamado de ***Specification***.

**Consequências.** Combinações livres com poucas peças. O perigo é o entusiasmo: a pequena linguagem ganha variáveis, depois laços, e um dia você mantém uma linguagem de programação ruim. E **nunca** use `eval` para executar regras digitadas por alguém: é dado virando código.

## Situação-problema: o e-mail que cancelou a venda

> **A cena.** O servidor de e-mail cai às 9h de sábado. Nenhuma venda é concluída até as 10h. No Observer, o e-mail era só *um dos inscritos*, e "não é essencial".

**O que acontece.** `publicar` é um laço comum, e avisar é chamar uma função. A exceção do e-mail sobe por `publicar`, chega a `pagar` e desfaz a transação. Pior: os inscritos que vinham *antes* do e-mail já agiram. O produtor foi avisado de uma venda que não existe.

**A teoria.** O Observer trocou a dependência *no texto do código*, mas a dependência *na execução* continua: mesmo processo, mesma pilha de chamadas, mesma transação. Faltou separar dois tipos de interessado:

- **os que fazem parte da operação:** se falharem, a venda *deve* falhar. Baixar o estoque é um deles, e nem deveria ser um aviso: é uma chamada direta;
- **os que só querem saber:** a falha deles é problema deles.

**A solução.** Primeiro a transação; depois do `COMMIT`, os avisos, cada um com sua falha contida:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.execute("CREATE TABLE pedidos (id INTEGER PRIMARY KEY, estado TEXT)")


def avisar_produtor(id):
    print(f"  produtor avisado do pedido {id}")


def enviar_email(id):
    raise ConnectionError("servidor de e-mail fora do ar")


inscritos = [avisar_produtor, enviar_email]


def vender_ingenuo(id):
    with banco:  # avisos DENTRO da transação
        banco.execute("INSERT INTO pedidos VALUES (?, 'PAGO')", (id,))
        for avisar in inscritos:
            avisar(id)


def vender(id):
    with banco:  # só o essencial
        banco.execute("INSERT INTO pedidos VALUES (?, 'PAGO')", (id,))
    for avisar in inscritos:  # já confirmado
        try:
            avisar(id)
        except Exception as erro:
            print(f"  registrado para repetir: {avisar.__name__} ({erro})")


for vender_pedido, id in ((vender_ingenuo, 1), (vender, 2)):
    print(vender_pedido.__name__)
    try:
        vender_pedido(id)
    except ConnectionError:
        print("  o cliente vê um erro")
print("no banco:", [linha[0] for linha in banco.execute("SELECT id FROM pedidos")])
```

Saída:

```text
vender_ingenuo
  produtor avisado do pedido 1
  o cliente vê um erro
vender
  produtor avisado do pedido 2
  registrado para repetir: enviar_email (servidor de e-mail fora do ar)
no banco: [2]
```

**O que custa.** Aplique o teste da queda (capítulo 6): se o programa morrer entre o `COMMIT` e os avisos, a venda existe e ninguém foi avisado. Dentro da transação, avisa-se o que não aconteceu; fora dela, pode-se não avisar o que aconteceu. Nenhuma ordem resolve sozinha. A saída é gravar o aviso *junto* com a venda e entregá-lo depois, assunto do capítulo 46.

## Resumo

- Observer: quem avisa não conhece quem ouve. Desacopla o conhecimento, não o tempo nem a falha.
- Mediator centraliza a conversa; Observer a espalha.
- Iterator entrega um por vez e esconde de onde vem.
- Memento guarda como estava; Command, o que foi feito.
- Visitor facilita operação nova e dificulta tipo novo: o inverso do polimorfismo.
- Interpreter combina regras simples. Pare antes de criar uma linguagem.
- O essencial fica na transação, com chamada direta; o resto é avisado depois do `COMMIT`.

## Para praticar

1. "Baixar o estoque" deve ser um inscrito do evento `pedido_pago`?
2. A tela de inscritos mostra que `dar_pontos` publica `pontos_mudaram`, e um inscrito desse evento dá um pedido-brinde, que publica `pedido_pago`. O que você teme?

<details>
<summary>Respostas comentadas</summary>

1. Não. Vender sem baixar o estoque viola uma invariante. Precisa ser tudo ou nada: chamada direta, na mesma transação. Evento serve para quem pode atrasar ou falhar sem invalidar a venda.
2. Um ciclo. O programa não termina, ou dá brindes sem fim, e ninguém vê isso lendo um arquivo só. É a dependência circular do capítulo 17, agora escondida nos eventos. Mantenha à mão uma lista de quem publica e quem ouve cada evento.

</details>

## O problema que fica

Percorremos os 23 padrões clássicos. Eles tratam de objetos na memória. Só que os da Feirinha vêm de um banco e voltam para ele, e o GoF nada diz sobre isso. Quem carrega um pedido? Quem decide a hora do `COMMIT`? Onde mora a regra?

**Fontes:** complemento, com base em *Design Patterns* (Gamma, Helm, Johnson e Vlissides), capítulo sobre padrões comportamentais. *Specification* foi descrito por Eric Evans e Martin Fowler. A situação-problema é elaboração própria.

---
[← 22. Padrões comportamentais: decidir](22-padroes-comportamentais-decidir.md) · [Sumário](SUMARIO.md) · Próximo: [24. Padrões de aplicação →](24-padroes-de-aplicacao.md)
