# 15. O que são design patterns, e para que servem

> **Vem do capítulo 14:** interfaces, polimorfismo, composição e a pergunta "o que muda, e o que fica igual?".
> **Ao final você saberá:** o que é (e o que não é) um padrão de projeto, de onde vieram, como ler a ficha de um, como se organiza o catálogo clássico e quando *não* usar nenhum.

## Uma solução com nome

Um **design pattern**, ou padrão de projeto, é uma **solução com nome para um problema de design que se repete em um certo contexto**. Não é um trecho de código para copiar. É a descrição de quais peças existem, quem conhece quem e o que se ganha e se perde.

Na cozinha, "refogar" não é uma receita. É uma técnica com nome: qualquer cozinheiro entende "refogue a cebola", e cada um adapta ao prato. Padrões são o *refogar* do código.

A ideia veio da construção de prédios. Em 1977, o arquiteto Christopher Alexander e colegas publicaram *A Pattern Language*, um catálogo de soluções recorrentes para casas e cidades. Em 1987, Kent Beck e Ward Cunningham levaram a ideia ao software. Em 1994, Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides publicaram ***Design Patterns***, com 23 padrões. Os quatro ficaram conhecidos como *Gang of Four*, e o livro, como **GoF**.

Eles não inventaram os padrões: *observaram* soluções que apareciam em sistemas bons e lhes deram nome.

## Para que servem

1. **Vocabulário.** "Põe um Adapter na frente da operadora" substitui dez minutos de explicação e um desenho no quadro.
2. **Experiência emprestada.** A solução já foi testada por muita gente, inclusive nos pontos em que falha.
3. **Consequências conhecidas.** O custo vem descrito junto. Você decide antes, em vez de descobrir depois.
4. **Leitura de código alheio.** Bibliotecas estão cheias deles. Reconhecer a forma acelera a compreensão.

### E o que não são

| Não é | Por quê |
|---|---|
| Biblioteca | Não se instala. Cada implementação é escrita para o seu caso |
| Algoritmo | Um algoritmo diz os passos de um cálculo; um padrão diz como *organizar* as peças |
| Meta de qualidade | Código com mais padrões não é código melhor |
| Estilo de arquitetura | "Monólito modular" organiza o sistema; um padrão organiza algumas classes |

A última linha é questão de escala, medida pelo teste do capítulo 1 (*quanto custa voltar atrás?*):

| Nível | Exemplo | Alcance | Custo de desfazer |
|---|---|---|---|
| **Idioma** | `with` para fechar um arquivo em Python | Linhas | Minutos |
| **Padrão de projeto** | Os 23 do GoF | Algumas classes | Horas ou dias |
| **Estilo de arquitetura** | Camadas, monólito modular | O sistema | Meses |

## Como ler um padrão

Todo padrão tem quatro partes. Vamos usá-las como ficha nos próximos capítulos:

1. **Nome:** para conversar.
2. **Problema:** a dor, e em que contexto ela aparece.
3. **Solução:** as peças e quem conhece quem.
4. **Consequências:** o que se ganha e o que se paga. É a parte mais ignorada e a mais importante.

### Um primeiro padrão: Objeto Nulo

Este é pequeno, não está no GoF e serve bem de exemplo.

**Problema.** Nem todo pedido tem cupom. O código se enche da mesma verificação, e basta esquecer uma para o programa cair:

```py
if cupom is not None:
    total -= cupom.desconto(total)
...
if cupom is not None:
    fatura.append(cupom.descricao())
```

**Solução.** Um objeto com a mesma interface, que não faz nada:

```python
class CupomDezPorCento:
    def desconto(self, total):
        return total * 10 // 100

    def descricao(self):
        return "FEIRA10: 10% de desconto"


class SemCupom:  # o Objeto Nulo
    def desconto(self, total):
        return 0

    def descricao(self):
        return "sem cupom"


def fechar(total, cupom):
    return f"{total - cupom.desconto(total)} ({cupom.descricao()})"


print(fechar(4500, CupomDezPorCento()))
print(fechar(4500, SemCupom()))
```

Saída:

```text
4050 (FEIRA10: 10% de desconto)
4500 (sem cupom)
```

**Consequências.** *Ganho:* o caso vazio deixa de ser especial. *Custo:* ele também deixa de *aparecer*. Se a ausência for um erro, como um pedido sem cliente, um objeto que não reclama esconde o defeito. Use quando "não ter" é normal.

Repare que o padrão é só polimorfismo com um propósito. Quase todos os outros também: **as peças são as do capítulo 14; o que muda é a intenção.**

## O catálogo

O GoF separa os 23 por *finalidade*:

- **Criacionais:** como os objetos nascem.
- **Estruturais:** como se encaixam.
- **Comportamentais:** como dividem o trabalho e conversam.

Não decore a tabela. Ela é um mapa para voltar depois.

| Família | Padrão | Em uma frase | Cap. |
|---|---|---|---|
| Criacional | **Factory Method** | A subclasse decide que objeto criar | 16 |
| | **Abstract Factory** | Cria famílias de objetos que combinam entre si | 16 |
| | **Builder** | Monta um objeto complexo por etapas | 16 |
| | **Prototype** | Cria copiando um exemplar | 16 |
| | **Singleton** | Uma única instância, com acesso global | 16 |
| Estrutural | **Adapter** | Converte uma interface em outra | 17 |
| | **Facade** | Uma entrada simples para um conjunto complicado | 17 |
| | **Decorator** | Acrescenta comportamento embrulhando o objeto | 17 |
| | **Proxy** | Um substituto que controla o acesso | 17 |
| | **Composite** | Trata o item e o grupo do mesmo jeito | 17 |
| | **Bridge** | Separa duas dimensões que variam sozinhas | 17 |
| | **Flyweight** | Compartilha o que é igual em muitos objetos | 17 |
| Comportamental | **Strategy** | Algoritmos trocáveis | 18 |
| | **Template Method** | Roteiro fixo, com passos variáveis | 18 |
| | **State** | O comportamento muda com a situação | 18 |
| | **Chain of Responsibility** | O pedido passa por uma fila de tratadores | 18 |
| | **Command** | Uma ação guardada como objeto | 18 |
| | **Observer** | Avisa interessados que algo aconteceu | 19 |
| | **Mediator** | Centraliza uma conversa de muitos com muitos | 19 |
| | **Iterator** | Percorre sem revelar como se guarda | 19 |
| | **Memento** | Guarda uma fotografia do estado para voltar a ela | 19 |
| | **Visitor** | Acrescenta operações sem mexer nas classes | 19 |
| | **Interpreter** | Avalia expressões de uma pequena linguagem | 19 |

O catálogo não acabou em 1994. O capítulo 20 traz padrões de outra origem, sobre a conversa entre regras e banco de dados.

**Se for estudar poucos primeiro:** Strategy, Adapter, Facade, Decorator, Observer e Factory. São os que mais aparecem no dia a dia.

## A linguagem muda o padrão

O GoF foi escrito com C++ e Smalltalk. Em linguagens em que funções podem ser guardadas em variáveis, como Python e JavaScript, vários padrões encolhem:

```py
# Com classes
class DezPorCento:
    def calcular(self, total): return total * 10 // 100

# Com função: a mesma ideia
def dez_por_cento(total): return total * 10 // 100

fechar(4500, desconto=dez_por_cento)
```

O padrão não sumiu. A *decisão de design* ("o cálculo é uma peça trocável, entregue de fora") é idêntica; só a cerimônia diminuiu. Em 1996, Peter Norvig mostrou que 16 dos 23 ficam mais simples ou invisíveis em linguagens dinâmicas.

Daí uma regra prática: **reconheça o padrão pela intenção, não pelo desenho das classes**. E use a forma mais curta que sua linguagem oferecer. Prefira função se há uma só operação e nenhum dado guardado; classe, se há várias operações ou estado.

## Situação-problema: treze arquivos para dar 10%

> **A cena.** A Feirinha tem um único cupom, de 10%. Uma pessoa recém-chegada, animada com um livro de padrões, abre uma revisão com 13 arquivos: `CupomStrategy`, `AbstractCupomFactory`, `CupomBuilder`, `CupomManagerSingleton`... "Assim fica extensível." Dois meses depois, a Ana pede um cupom que só vale para a primeira compra. Nenhum dos 13 arquivos previa consultar o histórico do cliente, e todos precisam mudar.

**O que acontece.** A estrutura foi copiada, mas o *problema* que ela resolve não existia. O preço foi pago adiantado, e a mudança real veio de outro lado.

**A teoria.** Há dois tipos de complexidade. A **essencial** vem do problema: regras de cupom são o que são. A **acidental** vem da solução. Todo padrão acrescenta um pouco da segunda (indireção, arquivos, nomes) para *domar* a primeira. Sem complexidade essencial a domar, sobra só o custo.

E cada ponto de extensão é uma **aposta** sobre o que vai variar. Aposta feita sem evidência costuma errar a direção.

**A solução.** Começar com uma função:

```py
def desconto(total: int, codigo: str | None) -> int:
    return total * 10 // 100 if codigo == "FEIRA10" else 0
```

Quando a segunda e a terceira regra chegarem, já se *vê* o que varia: neste caso, a condição de uso, e não o cálculo. Aí a estrutura certa se mostra sozinha. O padrão é um **destino da refatoração**, não o ponto de partida.

Um teste antes de aplicar qualquer um deles: complete a frase

> "Sem este padrão, quando acontecer ______, teremos de ______."

Se a primeira lacuna for "sei lá, vai que", não aplique.

**O que custa.** Refatorar depois dá trabalho. Mas, dentro de um módulo com porta de entrada (capítulo 13), é decisão barata de desfazer: horas, não meses. É por isso que dá para esperar.

## Resumo

- Padrão é solução com nome para problema recorrente. O nome já vale metade.
- Ficha: nome, problema, solução, consequências. Não pule a última.
- As peças são sempre interface, polimorfismo e composição. O que distingue um padrão do outro é a intenção.
- Três famílias: criar, encaixar, conversar.
- Em linguagens com funções de primeira classe, muitos padrões cabem em poucas linhas.
- Padrão sem problema é custo puro. Espere a variação aparecer.

## Para praticar

1. Alguém diz: "nosso projeto usa 14 design patterns". Isso é um elogio?
2. Um pedido pode não ter observação do cliente, e pode, por defeito, não ter endereço. Em qual dos dois casos um Objeto Nulo cai bem?

<details>
<summary>Respostas comentadas</summary>

1. Não diz nada. A pergunta útil é que dor cada um resolveu e o que ficaria difícil sem ele. Se ninguém souber responder, há complexidade acidental.
2. Na observação: não ter é normal, e um texto vazio basta. Falta de endereço é erro. Um "endereço nulo" silencioso faria o pacote ser despachado para lugar nenhum; é melhor recusar cedo.

</details>

## O problema que fica

Já sabemos ler um padrão. Comecemos pelo começo da vida de um objeto. O capítulo 14 trocou os `if` por classes, mas alguém ainda precisa olhar para o texto `"pix"` que chegou no JSON e decidir *qual* classe criar. Onde mora esse último `if`?

**Fontes:** complemento, com base no catálogo de *Design Patterns: Elements of Reusable Object-Oriented Software* (Gamma, Helm, Johnson e Vlissides, 1994). Objeto Nulo foi descrito por Bobby Woolf. Complexidade essencial e acidental: Fred Brooks, *No Silver Bullet*. Arquitetura e design: *Fundamentals*, cap. 2.

---
[← 14. Princípios de design](14-principios-de-design.md) · [Sumário](SUMARIO.md) · Próximo: [16. Padrões criacionais →](16-padroes-criacionais.md)
