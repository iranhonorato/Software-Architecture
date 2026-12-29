# 24. Padrões de aplicação: entre a regra e o banco

> **Vem do capítulo 6:** camadas e o primeiro repositório. **Dos capítulos 7 a 10:** tabelas, junções e transações. **Do capítulo 18:** inversão de dependência. **Do capítulo 21:** Adapter.
> **Ao final você saberá:** onde pôr as regras, como ligar objetos a tabelas, quem deve abrir e fechar a transação e como desenhar o módulo para que banco e HTTP sejam detalhes.

O GoF cuida de objetos em geral. Os padrões deste capítulo nasceram em sistemas de negócio com banco de dados. A referência é *Patterns of Enterprise Application Architecture* (2002), de Martin Fowler. São maiores que os do GoF e menores que um estilo de arquitetura.

## Onde mora a regra?

**Roteiro de transação** (*Transaction Script*). Uma função por operação, de cima a baixo: valida, consulta, calcula, grava.

**Modelo de domínio** (*Domain Model*). Objetos que representam o negócio e carregam suas regras. O pedido *sabe* que não aceita item depois de pago:

```py
class Pedido:
    def acrescentar(self, item):
        if self.estado != "PENDENTE":
            raise PedidoFechado()
        self.itens.append(item)
```

| | Roteiro de transação | Modelo de domínio |
|---|---|---|
| Começo | Rápido e direto | Exige desenho |
| Regras simples | Ótimo | Exagero |
| Muitas regras que se cruzam | Repetição entre roteiros | Cada regra tem um dono |
| Cadastro de feiras (criar, ler, alterar) | ✔ | |
| Cálculo de pedido, cupom, frete, repasse | | ✔ |

Os dois convivem no mesmo sistema. Escolha por módulo.

Cuidado com o meio do caminho: classes que só têm dados, com todas as regras em um `PedidoService` ao lado. Fowler chama isso de **modelo anêmico**: paga o custo do modelo de domínio e não recebe o benefício.

## Objeto de valor

**Problema.** `4500` são centavos, gramas ou o `id` do cliente? Um número solto aceita qualquer soma.
**Solução.** Um tipo pequeno, **imutável**, definido pelo *conteúdo* e não por uma identidade, que recusa valores e operações sem sentido.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Dinheiro:
    centavos: int

    def __post_init__(self):
        if not isinstance(self.centavos, int):
            raise TypeError("use centavos inteiros")

    def __add__(self, outro):
        if not isinstance(outro, Dinheiro):
            return NotImplemented
        return Dinheiro(self.centavos + outro.centavos)

    def dividir(self, partes):
        base, sobra = divmod(self.centavos, partes)
        return [Dinheiro(base + (1 if i < sobra else 0)) for i in range(partes)]

    def __str__(self):
        return f"R$ {self.centavos // 100},{self.centavos % 100:02d}"


print(0.1 + 0.2 == 0.3)
print(Dinheiro(10) + Dinheiro(20) == Dinheiro(30))
parcelas = Dinheiro(10000).dividir(3)
print([str(p) for p in parcelas], "soma", sum(p.centavos for p in parcelas))
try:
    Dinheiro(4500) + 700
except TypeError:
    print("não se soma dinheiro com gramas")
```

Saída:

```text
False
True
['R$ 33,34', 'R$ 33,33', 'R$ 33,33'] soma 10000
não se soma dinheiro com gramas
```

O `dividir` distribui o centavo que sobra. Sem um dono para essa regra, cada tela arredondaria de um jeito, e o repasse não bateria com a venda.

O oposto é a **entidade**: o pedido 512 continua sendo ele mesmo depois de mudar de estado. *Tem identidade? Entidade. Importa só o conteúdo? Objeto de valor.*

## Ligar objetos a tabelas

**Active Record.** O objeto sabe se gravar: `pedido.save()`, `Pedido.find(512)`. Cada classe espelha uma tabela. É direto e produtivo quando as duas formas coincidem.

**Data Mapper.** O objeto não sabe que existe banco. Um tradutor separado converte linhas em objetos e vice-versa. É mais trabalho, e permite que as formas divirjam.

Bibliotecas que fazem essa ligação são chamadas de **ORM** (*object-relational mapping*). Duas armadilhas acompanham quase todas:

- **Carga preguiçosa** (*lazy loading*). `pedido.itens` só consulta o banco quando alguém acessa. É um Proxy virtual (capítulo 21), e dentro de um laço é o **N+1** do capítulo 7, agora invisível. Peça a junção explicitamente nas listagens.
- **Esquecer o SQL.** O ORM escreve as consultas simples. Relatórios e casos lentos continuam exigindo o que os capítulos 9 e 13 ensinaram.

## Repository

**Problema.** As regras precisam de objetos guardados, mas não deveriam conhecer SQL.
**Solução.** Algo que *se comporta* como uma coleção do negócio.

O capítulo 6 já usou um. Falta dizer o que o torna bom:

- fala a língua do negócio: `pendentes_ha_mais_de(horas=1)`, não `query(filtros)`;
- a **interface** pertence ao negócio; a implementação, à persistência;
- há um por **conjunto que se grava junto**, não um por tabela. O pedido e seus itens têm *um* repositório.

**Consequências.** Testes sem banco e consultas em um lugar conhecido. O custo é mais uma camada: se ela só repassa chamadas a um ORM que já faz isso, é o *sinkhole* do capítulo 6. E "trocar de banco um dia" é justificativa fraca, porque quase nunca acontece. A boa razão é manter a regra legível e testável.

## Unidade de trabalho

**Problema.** Uma operação usa vários repositórios, e tudo tem de valer ou nada.
**Solução.** Um objeto que representa a transação: abre, entrega os repositórios que participam dela e confirma *uma vez*, no fim. É a *Unit of Work*, e a situação-problema mostra por que ela existe.

## Camada de serviço

**Problema.** A mesma operação é pedida pelo site, pela planilha dos restaurantes e por uma tarefa agendada.
**Solução.** Uma função por **operação que o sistema oferece** ("criar pedido", "cancelar pedido"). Ela abre a unidade de trabalho, chama o domínio e confirma. É uma Facade (capítulo 21) sobre as regras.

Ela *coordena*; não decide. Se há um `if` sobre desconto ali, ele pertence ao domínio.

## DTO: o que sai não é o que se guarda

Um **DTO** (*Data Transfer Object*) é um objeto só de dados, com o formato que atravessa uma fronteira:

```py
@dataclass(frozen=True)
class ResumoDoPedido:          # o que a API mostra
    numero: int
    situacao: str
    total: str                 # "R$ 45,00"
```

Devolver direto o objeto do banco parece econômico, até alguém criar a coluna `margem_do_produtor` e ela aparecer no JSON para todo cliente. O DTO também protege o contrato (capítulo 5): a tabela muda, a API não.

**O que custa.** Código de conversão. Dentro do módulo ele é desnecessário; use DTO nas *fronteiras*.

## Portas e adaptadores

Junte tudo e olhe para onde apontam as setas:

```text
   HTTP ────┐                                  ┌──── SQLite / PostgreSQL
            v                                  v
  planilha ─> [porta: criar pedido]  DOMÍNIO  [porta: Repositorio]
            ^                                  ^
 agendador ─┘                                  └──── em memória (testes)
```

O domínio fica no centro e define **portas**: interfaces do que ele oferece e do que precisa. Do lado de fora, **adaptadores** ligam cada porta a uma tecnologia. É o Adapter do capítulo 21 usado como princípio de organização. Alistair Cockburn deu o nome em 2005; também se chama **arquitetura hexagonal**, e *Clean Architecture* é uma variação próxima.

A diferença para as camadas do capítulo 6 é uma seta só. Lá, o negócio ficava *em cima* da persistência e dependia dela. Aqui, a persistência depende do negócio.

**Consequências.** O domínio se testa em milissegundos. O custo são interfaces e conversões em cada borda. Vale em módulos com regras ricas, como `pedidos`. Num cadastro simples, camadas bastam.

## Situação-problema: a venda pela metade

> **A cena.** O estoque do queijo está baixo demais, e ninguém sabe por quê. A equipe descobre: quando a gravação do pedido falha, o estoque *já foi baixado*. Mas o capítulo 10 não resolveu isso com transações?

**O que acontece.** Cada repositório foi escrito para "funcionar sozinho" e termina com seu próprio `commit()`. São duas transações, e não uma. O teste da queda passou despercebido porque, lendo o serviço, o `commit` não aparece.

**A teoria.** O repositório não tem como saber se é o único participante. Quem conhece os limites da operação é quem a coordena. **A transação pertence à operação, não ao repositório.** Foi por isso que, no capítulo 17, `cupons.consumir` recebia a transação já aberta.

**A solução.** Tirar o `commit` dos repositórios e dá-lo à unidade de trabalho:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE produtos (id INTEGER PRIMARY KEY, estoque INTEGER CHECK (estoque >= 0));
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, cliente TEXT NOT NULL, produto_id INTEGER);
    INSERT INTO produtos VALUES (7, 10);
""")


class Estoque:
    def __init__(self, conexao, confirma_sozinho=False):
        self.conexao, self.confirma_sozinho = conexao, confirma_sozinho

    def baixar(self, produto_id, quantidade):
        self.conexao.execute(
            "UPDATE produtos SET estoque = estoque - ? WHERE id = ?", (quantidade, produto_id)
        )
        if self.confirma_sozinho:  # o defeito
            self.conexao.commit()


class Pedidos:
    def __init__(self, conexao):
        self.conexao = conexao

    def salvar(self, cliente, produto_id):
        self.conexao.execute(
            "INSERT INTO pedidos (cliente, produto_id) VALUES (?, ?)", (cliente, produto_id)
        )


class UnidadeDeTrabalho:
    def __init__(self, conexao, com_defeito=False):
        self.conexao = conexao
        self.estoque = Estoque(conexao, confirma_sozinho=com_defeito)
        self.pedidos = Pedidos(conexao)  # os dois na MESMA conexão

    def __enter__(self):
        return self

    def __exit__(self, tipo, erro, rastro):
        if tipo is None:
            self.conexao.commit()
        else:
            self.conexao.rollback()


def criar_pedido(unidade, cliente, produto_id):  # a camada de serviço
    with unidade as u:
        u.estoque.baixar(produto_id, 1)
        u.pedidos.salvar(cliente, produto_id)


def tentar(rotulo, unidade, cliente):
    try:
        criar_pedido(unidade, cliente, 7)
        resultado = "venda feita"
    except sqlite3.IntegrityError:
        resultado = "venda falhou"
    estoque = banco.execute("SELECT estoque FROM produtos").fetchone()[0]
    pedidos = banco.execute("SELECT COUNT(*) FROM pedidos").fetchone()[0]
    print(f"{rotulo}: {resultado}; estoque {estoque}, pedidos {pedidos}")


# cliente None viola o NOT NULL e derruba a segunda gravação
tentar("repositório que confirma", UnidadeDeTrabalho(banco, com_defeito=True), None)
tentar("unidade de trabalho     ", UnidadeDeTrabalho(banco), None)
tentar("unidade de trabalho     ", UnidadeDeTrabalho(banco), "beto")
```

Saída:

```text
repositório que confirma: venda falhou; estoque 9, pedidos 0
unidade de trabalho     : venda falhou; estoque 9, pedidos 0
unidade de trabalho     : venda feita; estoque 8, pedidos 1
```

Na primeira linha sumiu um queijo sem pedido. Na segunda, a falha não deixou rastro.

**O que custa.** A unidade de trabalho convida a crescer: é fácil deixar dentro do `with` a chamada à operadora e segurar travas por segundos, o erro do capítulo 10. Dentro dela, só banco.

E ela alcança apenas **um** banco. Quando houver mais de um, o capítulo 47 apresenta a alternativa.

## Como testar

O repositório em memória deixa os testes rápidos, com um risco: ele pode se comportar *diferente* do verdadeiro. A saída é escrever as verificações uma vez e aplicá-las **aos dois**:

```python
import sqlite3


class EmMemoria:
    def __init__(self):
        self.pedidos = {}

    def salvar(self, id, cliente):
        self.pedidos[id] = cliente  # aceita repetido, em silêncio

    def buscar(self, id):
        return self.pedidos.get(id)


class EmSqlite:
    def __init__(self):
        self.banco = sqlite3.connect(":memory:")
        self.banco.execute("CREATE TABLE pedidos (id INTEGER PRIMARY KEY, cliente TEXT)")

    def salvar(self, id, cliente):
        try:
            self.banco.execute("INSERT INTO pedidos VALUES (?, ?)", (id, cliente))
        except sqlite3.IntegrityError:
            raise ValueError("pedido repetido") from None

    def buscar(self, id):
        linha = self.banco.execute("SELECT cliente FROM pedidos WHERE id = ?", (id,)).fetchone()
        return linha[0] if linha else None


def recusa_repetido(repositorio):
    repositorio.salvar(1, "beto")
    try:
        repositorio.salvar(1, "carla")
    except ValueError:
        return True
    return False


def encontra_o_que_salvou(repositorio):
    repositorio.salvar(1, "beto")
    return repositorio.buscar(1) == "beto" and repositorio.buscar(2) is None


for verificar in (encontra_o_que_salvou, recusa_repetido):
    for classe in (EmMemoria, EmSqlite):
        print(f"{verificar.__name__:<22} {classe.__name__:<10}", "passou" if verificar(classe()) else "FALHOU")
```

Saída:

```text
encontra_o_que_salvou  EmMemoria  passou
encontra_o_que_salvou  EmSqlite   passou
recusa_repetido        EmMemoria  FALHOU
recusa_repetido        EmSqlite   passou
```

O falso aceitava pedido repetido. Todos os testes que o usavam estavam verdes, e a produção recusaria. Regras do domínio se testam sem repositório algum; o serviço, com o falso; e o falso, contra o real.

## Resumo

- Roteiro de transação para regras simples; modelo de domínio para as que se cruzam.
- Objeto de valor dá tipo e regra a números soltos.
- Active Record une objeto e tabela; Data Mapper separa. Com ORM, vigie o N+1.
- Repository fala a língua do negócio e **não** confirma transação.
- Quem confirma é a unidade de trabalho, aberta pela camada de serviço.
- DTO nas fronteiras protege o contrato e evita vazamento.
- Portas e adaptadores: as setas apontam para o domínio.

## Para praticar

1. O cadastro de feiras tem cinco campos e nenhuma regra. A equipe propõe entidade, repositório, unidade de trabalho, serviço e DTO, "por consistência". O que você acha?
2. A tela "meus pedidos" mostra número, data, total e nome dos produtos. Convém carregar os objetos `Pedido` completos pelo repositório?

<details>
<summary>Respostas comentadas</summary>

1. Consistência tem valor, mas aqui são cinco peças para repassar cinco campos: o *sinkhole*. Um roteiro de transação com Active Record atende. O módulo continua atrás da sua porta de entrada, e pode ser refeito se um dia ganhar regras.
2. Não é preciso. Para *mostrar*, uma consulta com junção que devolve DTOs é mais rápida e evita o N+1. O modelo de domínio protege regras quando se *altera*. Separar o caminho da leitura do caminho da escrita é uma ideia que o capítulo 46 leva adiante.

</details>

## O problema que fica

São agora mais de trinta padrões com nome, e uma tentação: usar todos. Na vida real, o problema não chega com etiqueta. Chega como "a função de pagamento tem 400 linhas e ninguém quer mexer nela", com a loja no ar.

**Fontes:** complemento, com base em *Patterns of Enterprise Application Architecture* (Martin Fowler, 2002) para os nomes e definições, e na ideia de portas e adaptadores de Alistair Cockburn. Camadas e *sinkhole*: *Fundamentals*, cap. 10. A situação-problema é elaboração própria.

---
[← 23. Padrões comportamentais: conversar](23-padroes-comportamentais-conversar.md) · [Sumário](SUMARIO.md) · Próximo: [25. Usando padrões com critério →](25-usando-padroes.md)
