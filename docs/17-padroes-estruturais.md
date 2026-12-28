# 17. Padrões estruturais: como as peças se encaixam

> **Vem do capítulo 14:** composição e interfaces. **Do capítulo 16:** objetos montados em um ponto só.
> **Ao final você saberá:** encaixar código que não pode mudar, simplificar um conjunto complicado, acrescentar comportamento sem editar classes e tratar item e grupo do mesmo jeito.

Quase todos os estruturais são o mesmo gesto: **um objeto embrulha outro**. O que os distingue é o motivo.

## Adapter

**Problema.** Duas peças precisam conversar e falam línguas diferentes; pelo menos uma não pode ser alterada.
**Solução.** Um tradutor no meio, como o adaptador de tomada na viagem.

```python
class PagaFacil:
    """Biblioteca da operadora. Não podemos mudar nada aqui."""

    def make_payment(self, amount: str, currency: str) -> dict:
        return {"st": 0 if float(amount) <= 1000 else 51}


class Recusado(Exception):
    pass


class PagaFacilAdapter:
    """Fala a NOSSA língua por fora e a deles por dentro."""

    MOTIVOS = {51: "limite insuficiente"}

    def __init__(self, operadora):
        self.operadora = operadora

    def cobrar(self, centavos):
        valor = f"{centavos // 100}.{centavos % 100:02d}"
        codigo = self.operadora.make_payment(amount=valor, currency="BRL")["st"]
        if codigo != 0:
            raise Recusado(self.MOTIVOS.get(codigo, f"código {codigo}"))
        return f"cobrado {valor}"


cartao = PagaFacilAdapter(PagaFacil())
print(cartao.cobrar(4505))
try:
    cartao.cobrar(250000)
except Recusado as motivo:
    print("recusado:", motivo)
```

Saída:

```text
cobrado 45.05
recusado: limite insuficiente
```

O adaptador traduz três coisas: *nomes*, *formatos* (centavos para texto) e *erros*. A última é a mais esquecida. Se o código `51` escapar para o resto do sistema, estaremos acoplados à operadora do mesmo jeito.

**Consequências.** Trocar de operadora é escrever outro adaptador. O custo é uma tradução a manter e o risco de esconder diferenças reais: se a nova operadora não faz estorno parcial, nenhum adaptador resolve.

## Facade

**Problema.** Para fazer uma coisa simples, é preciso conhecer muitas peças e a ordem certa de usá-las.
**Solução.** Uma porta de entrada com as operações que importam.

Você já fez uma. O `__init__.py` do módulo `pedidos`, no capítulo 13, é uma fachada: por fora, `aplicar_desconto`; por dentro, tabelas, regras e validações.

```py
class Checkout:
    def finalizar(self, cesta, forma):
        itens = self.estoque.reservar(cesta)
        total = self.precos.calcular(itens)
        recibo = forma.cobrar(total)
        return self.pedidos.registrar(itens, recibo)
```

**Consequências.** Quem usa conhece uma peça em vez de quatro. O risco é virar o "gerenciador de tudo", com 60 métodos e coesão zero. Uma fachada **delega**. Se começa a ter regras próprias, algo está no lugar errado.

**Adapter ou Facade?** O Adapter faz caber em uma interface que *já existe*. A Facade *inventa* uma mais simples.

## Decorator

**Problema.** Acrescentar comportamentos opcionais e combináveis, sem editar a classe nem criar uma subclasse por combinação.
**Solução.** Um embrulho com a **mesma interface** do embrulhado, que faz algo a mais e repassa o pedido.

```python
class Pix:
    def cobrar(self, centavos):
        return f"Pix de {centavos}"


class ComRegistro:
    def __init__(self, interno, diario):
        self.interno, self.diario = interno, diario

    def cobrar(self, centavos):
        self.diario.append(f"vai cobrar {centavos}")
        resultado = self.interno.cobrar(centavos)
        self.diario.append(f"resultado: {resultado}")
        return resultado


class ComTaxa:
    def __init__(self, interno, taxa):
        self.interno, self.taxa = interno, taxa

    def cobrar(self, centavos):
        return self.interno.cobrar(centavos + self.taxa)


diario = []
forma = ComTaxa(ComRegistro(Pix(), diario), taxa=99)
print(forma.cobrar(4500))
print(diario)
```

Saída:

```text
Pix de 4599
['vai cobrar 4599', 'resultado: Pix de 4599']
```

Quem chama não percebe quantas camadas existem, como quem recebe um presente em três caixas. Registro, medição de tempo e conferência de permissão são usos típicos: comportamentos que atravessam muitas classes sem pertencer a nenhuma.

**Consequências.** Cada comportamento fica em uma classe pequena, e a combinação é montada de fora. O custo: a **ordem importa** (com as duas camadas trocadas, o diário registraria 4500 em vez de 4599), e seguir o erro por cinco embrulhos cansa.

> O `@decorador` do Python tem a mesma ideia e o mesmo nome, aplicada a uma função no momento em que ela é definida. O padrão do GoF embrulha *objetos*, na hora de montar.

## Proxy

**Problema.** É preciso controlar *o acesso* a um objeto: quem pode usar, quando criá-lo, se já temos a resposta.
**Solução.** Um substituto com a mesma interface, que decide se e quando chamar o verdadeiro.

| Tipo | O que controla | Na Feirinha |
|---|---|---|
| **De proteção** | Quem pode | Só o dono vê o pedido (a autorização do capítulo 4) |
| **Virtual** | Quando criar | A foto em alta só é lida se alguém abrir |
| **De cópia** | Se precisa chamar | Guarda a última resposta na memória |
| **Remoto** | Onde está | Parece um objeto local, mas o verdadeiro está em outra máquina |

O último é traiçoeiro. Uma chamada que atravessa a rede e *parece* local convida a esquecer que ela demora e falha. O capítulo 30 inteiro é sobre isso.

**Decorator ou Proxy?** O desenho é idêntico. O Decorator **acrescenta** algo e sempre repassa. O Proxy **decide** se repassa.

## Composite

**Problema.** Existem itens e grupos de itens, e grupos dentro de grupos. O código vive perguntando "é um ou são vários?".
**Solução.** Os dois têm a mesma interface, e o grupo repassa o pedido aos filhos.

```python
class Produto:
    def __init__(self, nome, centavos):
        self.nome, self.centavos = nome, centavos

    def preco(self):
        return self.centavos

    def linhas(self, nivel=0):
        yield "  " * nivel + f"{self.nome}: {self.preco()}"


class Kit:
    def __init__(self, nome, partes, desconto=0):
        self.nome, self.partes, self.desconto = nome, partes, desconto

    def preco(self):
        soma = sum(p.preco() for p in self.partes)  # cada parte sabe o seu
        return soma - soma * self.desconto // 100

    def linhas(self, nivel=0):
        yield "  " * nivel + f"{self.nome}: {self.preco()}"
        for parte in self.partes:
            yield from parte.linhas(nivel + 1)


cafe = Kit("Café da manhã", [Produto("pão", 1200), Produto("mel", 3000)], desconto=10)
presente = Kit("Cesta de presente", [cafe, Produto("queijo", 4500)])
print("\n".join(presente.linhas()))
```

Saída:

```text
Cesta de presente: 8280
  Café da manhã: 3780
    pão: 1200
    mel: 3000
  queijo: 4500
```

**Consequências.** Quem fecha a compra só chama `preco()`. O custo é aceitar operações que não fazem sentido em todos (um pão não tem `adicionar(parte)`) e o cuidado com ciclos: um kit que contém a si mesmo nunca termina de somar.

## Bridge

**Problema.** Duas dimensões variam de forma *independente*, e a herança as multiplica.

A Feirinha manda avisos (pedido confirmado, feira cancelada, lembrete) por canais (e-mail, SMS, aplicativo). Com uma classe por par, são 3 × 3 = 9; com mais um canal, 12.

**Solução.** Separar as dimensões, e uma *ter* a outra:

```py
class Aviso:
    def __init__(self, canal):      # a ponte
        self.canal = canal

class FeiraCancelada(Aviso):
    def enviar(self, pessoa, motivo):
        self.canal.entregar(pessoa, f"A feira foi cancelada: {motivo}", urgente=True)

FeiraCancelada(Sms()).enviar(beto, "chuva")
```

São 3 + 3 = 6 classes; o quarto canal soma uma. É a composição do capítulo 14 com nome próprio.

**Consequências.** Só compensa se as *duas* dimensões variam mesmo. E o que for exclusivo de um canal (assunto do e-mail, limite de letras do SMS) precisa caber na interface comum.

## Flyweight

**Problema.** Muitos objetos quase iguais esgotam a memória.
**Solução.** Separar o que é **igual** (compartilhado) do que é **próprio** de cada um.

O mapa do Festival tem 50 mil assentos. Cor, preço, regras e desenho pertencem ao *setor*, e há só quatro:

```py
@dataclass(frozen=True)          # frozen: ninguém altera depois de criado
class Setor:
    nome: str
    centavos: int
    regras: str

class Assento:
    __slots__ = ("codigo", "setor")   # só o que é próprio, e uma referência
```

É a *normalização* do capítulo 5 aplicada à memória: cada fato em um lugar só. **Consequências:** o objeto compartilhado precisa ser imutável, ou mudar um assento muda 12 mil. É o mais raro da lista; use só depois de medir.

## Situação-problema: a caixa certa, na ordem errada

> **A cena.** A página do pedido está lenta. Alguém acrescenta um embrulho que guarda a resposta na memória. A autorização já existia, também como embrulho, e está testada. Mesmo assim, Beto digita o número do pedido da Carla e o vê inteiro.

**O que acontece.** As duas peças estão corretas. A montagem não:

```python
class Repositorio:
    pedidos = {512: {"dono": "carla", "item": "queijo"}}

    def buscar(self, numero, quem):
        return self.pedidos[numero]


class SoODono:  # proxy de proteção
    def __init__(self, interno):
        self.interno = interno

    def buscar(self, numero, quem):
        pedido = self.interno.buscar(numero, quem)
        if pedido["dono"] != quem:
            return "403 proibido"
        return pedido["item"]


class ComMemoria:  # proxy de cópia
    def __init__(self, interno):
        self.interno, self.copias = interno, {}

    def buscar(self, numero, quem):
        if numero not in self.copias:
            self.copias[numero] = self.interno.buscar(numero, quem)
        return self.copias[numero]


montagens = {
    "memória por fora": ComMemoria(SoODono(Repositorio())),
    "autorização por fora": SoODono(ComMemoria(Repositorio())),
}
for nome, repositorio in montagens.items():
    print(nome)
    for quem in ("carla", "beto"):
        print("  ", quem, "->", repositorio.buscar(512, quem))
```

Saída:

```text
memória por fora
   carla -> queijo
   beto -> queijo
autorização por fora
   carla -> queijo
   beto -> 403 proibido
```

Com a memória por fora, a segunda consulta nem chega à autorização. A resposta guardada para Carla é entregue a Beto. E o inverso também acontece: se Beto pedir primeiro, o `403` dele fica guardado, e a Carla é barrada do próprio pedido.

**A teoria.** Embrulhos têm interface igual, e por isso o programa aceita *qualquer* ordem. Mas eles não são independentes: a cópia supõe que a resposta depende só do que está na chave (`numero`), e com a autorização por dentro ela passou a depender também de `quem`. **Interface compatível não garante montagem correta.**

**A solução.** Autorização por fora de tudo o que guarda respostas. E, como a ordem é uma *regra*, ela merece dono: uma única função no ponto de montagem, com um teste que pede o pedido de outra pessoa **duas vezes**. A primeira tentativa não revela o defeito.

**O que custa.** A autorização roda sempre, mesmo com a resposta na memória. É barato perto do vazamento.

## Quatro embrulhos, quatro intenções

| Padrão | Interface do lado de fora | Para quê |
|---|---|---|
| Adapter | **Outra**, a que esperamos | Fazer caber |
| Decorator | A mesma | Acrescentar |
| Proxy | A mesma | Controlar o acesso |
| Facade | **Nova**, menor | Simplificar um conjunto |

## Resumo

- Adapter traduz nomes, formatos *e erros*.
- Facade simplifica e delega; não acumula regras.
- Decorator acrescenta; Proxy decide se repassa. O desenho é o mesmo.
- Composite trata um e muitos do mesmo jeito.
- Bridge troca multiplicação de classes por soma.
- Flyweight compartilha o que é igual, desde que imutável.
- A ordem dos embrulhos é regra: dê um dono e um teste a ela.

## Para praticar

1. A Ana troca de operadora, e o novo adaptador devolve `False` quando recusa, em vez de lançar `Recusado`. O que quebra, e qual princípio foi violado?
2. Quer-se medir quanto tempo leva cada busca de pedido. Que padrão, e em que posição em relação a `ComMemoria`?

<details>
<summary>Respostas comentadas</summary>

1. Quem chama espera uma exceção e trata o retorno como sucesso: a venda é concluída sem pagamento. Foi violada a substituição de Liskov (capítulo 14). O contrato inclui os erros, não só os nomes dos métodos.
2. Decorator. Por fora da memória, mede o que o cliente sente, com e sem cópia. Por dentro, mede o banco. São duas perguntas diferentes, e dá para usar os dois.

</details>

## O problema que fica

As peças se encaixam. Mas o cálculo do frete tem agora cinco fórmulas, o pedido muda de situação a cada etapa e uma dúzia de conferências roda antes da venda. O problema deixou de ser *como encaixar* e passou a ser *como decidir o que fazer*.

**Fontes:** complemento, com base em *Design Patterns* (Gamma, Helm, Johnson e Vlissides), capítulo sobre padrões estruturais. Os exemplos são próprios.

---
[← 16. Padrões criacionais](16-padroes-criacionais.md) · [Sumário](SUMARIO.md) · Próximo: [18. Padrões comportamentais: decidir →](18-padroes-comportamentais-decidir.md)
