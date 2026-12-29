# 18. Princípios de design: preparar o código para mudar

> **Vem do capítulo 6:** o negócio não conhece HTTP nem SQL, e o repositório pode ser trocado. **Do capítulo 15:** acoplamento e coesão. **Do capítulo 17:** módulos com porta de entrada.
> **Ao final você saberá:** usar interfaces e polimorfismo, preferir composição a herança, injetar dependências e ler as cinco letras do SOLID sem decorá-las.

## A função que só cresce

O módulo `pagamentos` tem uma porta de entrada bem desenhada. Atrás dela, está isto:

```py
def cobrar(forma, centavos, dados):
    if forma == "pix":
        ...  # 30 linhas
    elif forma == "cartao":
        ...  # 80 linhas
        if dados["parcelas"] > 1:
            ...
    elif forma == "boleto":
        ...  # 50 linhas
```

A Ana pede o **vale-feira**, um cartão-presente. É mais um `elif`. O problema está em volta: `estornar`, `consultar` e `descrever_na_fatura` têm a *mesma* escada de `if`, e é preciso lembrar de todas. Quem esquecer uma só descobrirá quando alguém pedir estorno.

O capítulo 17 cuidou do acoplamento *entre* módulos. Este cuida do que acontece *dentro* deles. A pergunta que guia tudo é: **o que muda, e o que fica igual?**

## Quatro palavras antes de começar

- **Objeto:** dados e as operações sobre eles, juntos. Uma **classe** é o molde.
- **Interface:** a lista do que se pode pedir a um objeto, sem dizer como ele faz. É um contrato, como o da API no capítulo 5, só que dentro do programa.
- **Polimorfismo:** objetos diferentes atendem ao mesmo pedido, cada um a seu modo. Quem pede não precisa saber com quem está falando.
- **Herança:** uma classe recebe o código de outra e o modifica.

A tomada da parede é uma interface. O liquidificador e a luminária se ligam nela, e a parede não tem um `if` para cada aparelho.

## Trocar a pergunta por um pedido

Na escada de `if`, o código *pergunta* o tipo e decide por ele. Com polimorfismo, ele *pede*, e o objeto decide:

```python
from typing import Protocol


class FormaDePagamento(Protocol):  # a interface: o que todas sabem fazer
    def cobrar(self, centavos: int) -> str: ...
    def estornar(self, centavos: int) -> str: ...


class Pix:
    def cobrar(self, centavos):
        return f"QR code de {centavos} centavos"

    def estornar(self, centavos):
        return f"devolve {centavos} para a chave Pix"


class ValeFeira:
    def __init__(self, saldo):
        self.saldo = saldo

    def cobrar(self, centavos):
        if centavos > self.saldo:
            return "saldo insuficiente"
        self.saldo -= centavos
        return f"vale debitado, restam {self.saldo}"

    def estornar(self, centavos):
        self.saldo += centavos
        return f"vale recarregado, saldo {self.saldo}"


def finalizar(total: int, forma: FormaDePagamento) -> str:
    return forma.cobrar(total)  # nenhum "if" sobre o tipo


vale = ValeFeira(saldo=5000)
print(finalizar(4500, Pix()))
print(finalizar(4500, vale))
print(finalizar(4500, vale))
print(vale.estornar(4500))
```

Saída:

```text
QR code de 4500 centavos
vale debitado, restam 500
saldo insuficiente
vale recarregado, saldo 5000
```

O vale-feira entrou como uma classe nova, sem tocar em `finalizar` nem em `Pix`. E tudo o que diz respeito a ele está em um lugar: é a *alta coesão* do capítulo 15 em escala menor.

`Protocol` é o modo do Python de escrever uma interface. As classes não precisam declará-la: basta ter os métodos com aquela forma. Em Java, C# e outras linguagens, declara-se `implements`.

**O que custa.** Para ler o fluxo inteiro, agora se abrem vários arquivos em vez de um. E, se surgir uma *operação* nova ("emitir recibo"), todas as classes mudam. A escada de `if` tem o custo inverso: operação nova é fácil, tipo novo é difícil. Escolha pelo que muda mais. Dois casos que nunca mudaram ficam bem num `if`.

## Composição antes de herança

A Ana quer variações na entrega: refrigerada, expressa, com seguro. Com herança, cada variação é uma subclasse:

```text
Entrega
├── EntregaRefrigerada
├── EntregaExpressa
├── EntregaComSeguro
├── EntregaRefrigeradaExpressa
├── EntregaRefrigeradaComSeguro
├── EntregaExpressaComSeguro
└── EntregaRefrigeradaExpressaComSeguro
```

Três opções independentes geram até 7 subclasses; com dez, seriam 1.023. A herança força cada combinação a ter um nome.

Com **composição**, a entrega *tem* uma lista de opções, em vez de *ser* cada uma delas:

```py
Entrega(opcoes=[Refrigerada(), Seguro(valor=20000)])
```

Dez opções, dez classes pequenas, qualquer combinação, e ela pode ser montada enquanto o programa roda.

| | Herança ("é um") | Composição ("tem um") |
|---|---|---|
| Decidida quando | Ao escrever a classe | Ao montar o objeto |
| Acoplamento | Alto: a filha conhece a mãe por dentro | Baixo: só a interface |
| Variações independentes | Multiplicam classes | Somam classes |
| Boa quando | A relação é estável e a filha cumpre *tudo* o que a mãe promete | Nos demais casos |

## Receber em vez de construir

Compare as duas versões:

```py
class ServicoDePedidos:
    def __init__(self):
        self.repositorio = RepositorioPostgres("servidor-real")   # constrói


class ServicoDePedidos:
    def __init__(self, repositorio):
        self.repositorio = repositorio                            # recebe
```

A primeira está soldada ao banco real: não há como testá-la sem ele. A segunda é a do capítulo 6, e foi por isso que o teste rodou com o repositório em memória. Entregar a um objeto aquilo de que ele precisa, em vez de deixá-lo buscar, chama-se **injeção de dependência**. O nome assusta mais que a ideia: é um parâmetro.

Repare também em *quem conhece quem*. O negócio define o que precisa ("algo que salve pedidos"), e a persistência se adapta. A seta da dependência aponta para a regra, que muda por motivos de negócio, e não para o banco, que é detalhe. É a **inversão de dependência**.

```text
Antes:   negócio ─────────> RepositorioPostgres

Depois:  negócio ──> [interface Repositorio] <── RepositorioPostgres
                                             <── RepositorioEmMemoria
```

Alguém, em algum lugar, precisa construir os objetos reais e ligá-los. Faça isso em **um ponto só**, na partida do programa. Vamos chamá-lo de **ponto de montagem** (*composition root*).

## SOLID, traduzido

Cinco princípios reunidos por Robert C. Martin. Já usamos quase todos:

| Letra | Princípio | Na Feirinha | Sinal de que falta |
|---|---|---|---|
| **S** | Responsabilidade única: um só motivo para mudar | A regra do frete não sabe formatar o e-mail | "Mexi no e-mail e quebrou o frete" |
| **O** | Aberto a extensão, fechado a modificação | Vale-feira entrou sem alterar `finalizar` | Toda novidade edita a mesma função |
| **L** | Substituição de Liskov: quem implementa cumpre o que a interface promete | Qualquer forma de pagamento serve em `finalizar` | `if isinstance(x, Ingresso)` espalhado |
| **I** | Interfaces pequenas: ninguém depende do que não usa | Quem só cobra não precisa conhecer `emitir_boleto` | Métodos com `raise NotImplementedError` |
| **D** | Inversão de dependência | O serviço recebe o repositório | Teste que precisa de banco para validar um desconto |

São perguntas para fazer ao código, não leis. Um programa de 50 linhas que respeita as cinco letras em 12 arquivos piorou.

### Três freios

- **KISS** (*mantenha simples*): entre duas soluções que atendem, a mais simples.
- **YAGNI** (*você não vai precisar disso*): não construa para o futuro imaginado. É o conselho do capítulo 1, "se um dia for preciso, mudaremos", aplicado ao código.
- **DRY** (*não se repita*): cada *conhecimento* em um lugar só, como cada fato em uma tabela só (capítulo 7). Atenção: trechos **iguais** nem sempre são o mesmo conhecimento. Se o desconto do cupom e a comissão do produtor são ambos 10%, é coincidência. Juntá-los em uma função faz a mudança de um estragar o outro. Uma régua popular é a **regra de três**: tolere a segunda cópia e abstraia na terceira, quando já dá para ver o que varia.

## Situação-problema: o ingresso que era um produto

> **A cena.** Chega o Festival. Alguém escreve `class Ingresso(Produto)`, afinal ingresso também tem nome e preço. Tudo funciona, até o primeiro cliente pôr um queijo *e* um ingresso na mesma cesta. O cálculo do frete quebra.

**O que acontece.** `Produto` promete ter peso. Ingresso não tem. A primeira tentativa lança um erro:

```py
class Ingresso(Produto):
    def peso_gramas(self):
        raise NotImplementedError("ingresso não tem peso")
```

A segunda devolve `0`, e parece resolver. Mas o frete tem um valor mínimo, e quem compra só o ingresso passa a pagar entrega de um PDF. O remendo seguinte é `if isinstance(item, Ingresso)` no frete, depois na embalagem, depois na nota.

**A teoria.** É a letra L. Barbara Liskov a formulou em 1987: onde se espera o tipo mais geral, o específico deve servir **sem surpresas**. "Ingresso é um produto" soa certo em português e está errado no código, porque a relação que importa não é a das palavras. É a das *promessas*.

**A solução.** Perguntar o que varia. Não é o item: é *como ele chega ao cliente*. Isso vira uma peça separada, e o item a possui:

```python
from dataclasses import dataclass


class PeloCorreio:
    def __init__(self, gramas):
        self.gramas = gramas

    def frete_centavos(self):
        return max(800, self.gramas * 2)  # mínimo de R$ 8,00


class PorEmail:
    def frete_centavos(self):
        return 0


@dataclass
class Item:
    nome: str
    preco_centavos: int
    entrega: PeloCorreio | PorEmail


def fechar(itens):
    produtos = sum(i.preco_centavos for i in itens)
    frete = sum(i.entrega.frete_centavos() for i in itens)
    return f"{' + '.join(i.nome for i in itens)}: produtos {produtos}, frete {frete}"


queijo = Item("queijo", 4500, PeloCorreio(gramas=700))
ingresso = Item("ingresso A12", 15000, PorEmail())

print(fechar([queijo]))
print(fechar([ingresso]))
print(fechar([queijo, ingresso]))
```

Saída:

```text
queijo: produtos 4500, frete 1400
ingresso A12: produtos 15000, frete 0
queijo + ingresso A12: produtos 19500, frete 1400
```

Nenhum `isinstance`, nenhuma exceção. Se amanhã houver "retirar na feira", é uma classe de três linhas.

**O que custa.** Uma peça a mais para entender. E a separação só se justifica porque a variação existe *hoje*. Se a Feirinha vendesse apenas queijo, `gramas` seria um campo e nada mais.

## Como testar

A dificuldade de testar é um **sintoma de design**. Se para conferir um desconto é preciso subir um banco, a regra está presa ao que não deveria. Se o teste precisa preparar oito objetos, a classe faz coisas demais. Antes de procurar uma ferramenta mais esperta, separe o cálculo do que busca e do que grava. Os princípios deste capítulo e o código fácil de testar são quase a mesma coisa.

## Resumo

- Pergunte o que muda e o que fica igual; separe os dois.
- Polimorfismo troca "que tipo você é?" por "faça". Tipo novo fica fácil; operação nova, difícil.
- Composição soma variações; herança as multiplica.
- Receba dependências por parâmetro e monte tudo em um ponto só.
- "É um" vale para promessas, não para palavras.
- SOLID são perguntas. KISS, YAGNI e a regra de três evitam o exagero.

## Para praticar

1. `RepositorioDePedidos` tem os métodos `salvar`, `buscar`, `gerar_relatorio_mensal` e `enviar_por_email`. Que letras do SOLID estão em risco?
2. O frete grátis vale acima de R$ 200, e o parcelamento sem juros também. Alguém cria a constante `VALOR_MINIMO = 20000` e usa nos dois. Boa ideia?

<details>
<summary>Respostas comentadas</summary>

1. S, porque há três motivos distintos para mudar: o banco, o formato do relatório e o e-mail. E I, porque quem só quer salvar passa a depender de e-mail. No teste, seria preciso simular os quatro.
2. Não. São duas regras que hoje coincidem. Quando a Ana baixar o frete grátis para R$ 150, o parcelamento muda junto sem ninguém pedir. Duas constantes, com nomes que digam a regra: `MINIMO_FRETE_GRATIS` e `MINIMO_SEM_JUROS`.

</details>

## O problema que fica

Trocar `if` por objetos, receber em vez de construir, separar o que varia: em cada caso inventamos a estrutura na hora. Mas milhares de equipes já passaram por esses mesmos problemas. Será que alguém anotou as soluções?

**Fontes:** complemento, a partir de ideias consagradas: composição sobre herança e "programe para uma interface", de *Design Patterns* (Gamma, Helm, Johnson e Vlissides); SOLID, de Robert C. Martin; substituição, de Barbara Liskov. Acoplamento e coesão: *Fundamentals*, cap. 3.

---
[← 17. O monólito modular](17-monolito-modular.md) · [Sumário](SUMARIO.md) · Próximo: [19. O que são design patterns →](19-o-que-sao-design-patterns.md)
