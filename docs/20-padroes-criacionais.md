# 20. Padrões criacionais: como os objetos nascem

> **Vem do capítulo 18:** interfaces, injeção de dependência e ponto de montagem. **Do capítulo 19:** a ficha de um padrão e o teste da frase.
> **Ao final você saberá:** concentrar decisões de criação em fábricas, montar objetos por etapas, copiar com segurança e por que o Singleton é o padrão mais usado e mais lamentado.

## Usar é fácil; escolher é que acopla

Quem *usa* uma forma de pagamento só conhece a interface. Mas quem escreve `Pix()` conhece a classe concreta. Se essa escolha estiver em dez lugares, a forma nova exige mexer em dez lugares.

Os criacionais respondem a uma pergunta: **quem sabe qual classe usar?** A resposta é sempre parecida: *um lugar só*.

## Fábrica simples

Não é um dos 23, mas é a mais usada de todas, e as outras partem dela.

**Problema.** O JSON diz `"pix"`; o código precisa de um objeto.
**Solução.** Uma função que conhece todas as opções:

```python
class Pix:
    def cobrar(self, centavos):
        return f"Pix de {centavos}"


class Cartao:
    def __init__(self, parcelas=1):
        self.parcelas = parcelas

    def cobrar(self, centavos):
        return f"cartão em {self.parcelas}x de {centavos // self.parcelas}"


FORMAS = {"pix": Pix, "cartao": Cartao}  # o único lugar que conhece as classes


def criar_forma(tipo, **opcoes):
    if tipo not in FORMAS:
        raise ValueError(f"forma de pagamento desconhecida: {tipo}")
    return FORMAS[tipo](**opcoes)


print(criar_forma("pix").cobrar(4500))
print(criar_forma("cartao", parcelas=3).cobrar(4500))
try:
    criar_forma("fiado")
except ValueError as erro:
    print("400:", erro)
```

Saída:

```text
Pix de 4500
cartão em 3x de 1500
400: forma de pagamento desconhecida: fiado
```

O último `if` do sistema virou um dicionário. O texto que veio do cliente é apenas *procurado* em uma lista fechada, nunca usado para montar o nome de uma classe. É o princípio do capítulo 7: dado não vira código.

**Consequências.** Forma nova é uma linha. O custo é um ponto por onde tudo passa. Se houver uma classe só, a fábrica é burocracia: chame a classe.

## Factory Method

**Problema.** Um roteiro é sempre igual, mas *um dos objetos* que ele usa varia.
**Solução.** O roteiro chama um método de criação, e cada subclasse o preenche.

```py
class ExportadorDeRepasses:
    def exportar(self, repasses):            # o roteiro, igual para todos
        arquivo = self.criar_arquivo()       # <- o factory method
        for r in repasses:
            arquivo.escrever(r)
        return arquivo.fechar()

    def criar_arquivo(self):
        raise NotImplementedError


class ExportadorPlanilha(ExportadorDeRepasses):
    def criar_arquivo(self):
        return ArquivoCsv()


class ExportadorBanco(ExportadorDeRepasses):
    def criar_arquivo(self):
        return ArquivoDoBanco(convenio=812)
```

**Consequências.** O roteiro não conhece os formatos. O custo é a herança, com o acoplamento que vimos no capítulo 18. Você encontrará esse padrão sobretudo em *frameworks*, que pedem "herde desta classe e diga qual objeto usar". No seu próprio código, receber a criação por parâmetro costuma bastar: `exportar(repasses, criar_arquivo=ArquivoCsv)`.

## Abstract Factory

**Problema.** Vários objetos precisam **combinar entre si**, e misturar famílias é um defeito.

Na Feirinha: em testes, o pagamento é falso *e* o e-mail é falso. Pagamento falso com e-mail real mandaria "compra aprovada" a clientes de verdade.

**Solução.** Uma fábrica por família, todas com a mesma interface:

```python
class PagamentoReal:
    def cobrar(self, valor): return f"[operadora] cobrou {valor}"


class PagamentoFalso:
    def cobrar(self, valor): return f"[simulado] fingiu cobrar {valor}"


class EmailReal:
    def enviar(self, para): return f"[smtp] enviado a {para}"


class EmailFalso:
    def enviar(self, para): return f"[simulado] nada saiu para {para}"


class Producao:
    def pagamento(self): return PagamentoReal()
    def email(self): return EmailReal()


class Ensaio:
    def pagamento(self): return PagamentoFalso()
    def email(self): return EmailFalso()


def comprar(ambiente, cliente, valor):
    return [ambiente.pagamento().cobrar(valor), ambiente.email().enviar(cliente)]


for ambiente in (Ensaio(), Producao()):
    print(type(ambiente).__name__, comprar(ambiente, "beto@exemplo.com", 4500))
```

Saída:

```text
Ensaio ['[simulado] fingiu cobrar 4500', '[simulado] nada saiu para beto@exemplo.com']
Producao ['[operadora] cobrou 4500', '[smtp] enviado a beto@exemplo.com']
```

A escolha é feita *uma vez*, no ponto de montagem, e a família inteira vem junto.

**Consequências.** Combinações erradas ficam impossíveis. Família nova é fácil. *Tipo de peça* novo é caro: acrescentar SMS altera todas as fábricas.

## Builder

**Problema.** Um objeto tem muitas partes opcionais, ou precisa ser montado em etapas e só faz sentido pronto.
**Solução.** Um construtor que acumula as partes e entrega o resultado no fim, já conferido.

O caso clássico no backend é a busca com filtros opcionais. Montar esse SQL na mão leva a colar texto, o erro do capítulo 7:

```python
class BuscaDeProdutos:
    def __init__(self):
        self._condicoes, self._valores, self._limite = [], [], 20

    def da_feira(self, feira_id):
        self._condicoes.append("feira_id = ?")
        self._valores.append(feira_id)
        return self  # devolver self permite encadear

    def ate(self, centavos):
        self._condicoes.append("preco_centavos <= ?")
        self._valores.append(centavos)
        return self

    def limite(self, n):
        self._limite = n
        return self

    def construir(self):
        if not self._condicoes:
            raise ValueError("busca sem filtro leria a tabela inteira")
        sql = "SELECT * FROM produtos WHERE " + " AND ".join(self._condicoes)
        return sql + " LIMIT ?", [*self._valores, self._limite]


sql, valores = BuscaDeProdutos().da_feira(812).ate(5000).construir()
print(sql)
print(valores)
try:
    BuscaDeProdutos().limite(10).construir()
except ValueError as erro:
    print("recusado:", erro)
```

Saída:

```text
SELECT * FROM produtos WHERE feira_id = ? AND preco_centavos <= ? LIMIT ?
[812, 5000, 20]
recusado: busca sem filtro leria a tabela inteira
```

Só textos escritos por nós entram no SQL; o que veio de fora segue como parâmetro. E a regra "nenhuma busca sem filtro" tem um dono.

**Consequências.** Leitura clara e conferência em um lugar. O custo é uma classe extra. Em linguagens com argumentos nomeados e valores padrão, como Python, `Pedido(cliente=1, presente=True)` já resolve o caso "muitos parâmetros". Guarde o Builder para montagem em etapas de verdade.

## Prototype

**Problema.** Criar do zero é trabalhoso, e já existe um exemplar quase igual.
**Solução.** Copiar e ajustar.

O Festival deste ano é o do ano passado com outra data e um palco a mais. A armadilha está em *como* se copia:

```python
import copy

festival_2026 = {"ano": 2026, "palcos": ["Principal", "Coreto"]}

raso = copy.copy(festival_2026)  # copia o dicionário, mas a lista é a MESMA
raso["ano"] = 2027
raso["palcos"].append("Lago")
print("2026 depois da cópia rasa:    ", festival_2026)

festival_2026["palcos"].remove("Lago")
fundo = copy.deepcopy(festival_2026)  # copia tudo o que está dentro
fundo["ano"] = 2027
fundo["palcos"].append("Lago")
print("2026 depois da cópia profunda:", festival_2026)
print("2027:                         ", fundo)
```

Saída:

```text
2026 depois da cópia rasa:     {'ano': 2026, 'palcos': ['Principal', 'Coreto', 'Lago']}
2026 depois da cópia profunda: {'ano': 2026, 'palcos': ['Principal', 'Coreto']}
2027:                          {'ano': 2027, 'palcos': ['Principal', 'Coreto', 'Lago']}
```

A cópia rasa pôs um palco no festival que já aconteceu. **Consequências:** é rápido e prático, desde que esteja decidido o que é copiado e o que é compartilhado. Identificadores nunca se copiam: a cópia precisa de um `id` próprio.

## Singleton

**Problema.** Deve existir só uma instância de algo, como a configuração do sistema.
**Solução do GoF.** A própria classe guarda a instância única e a entrega a quem pedir, de qualquer lugar.

O padrão junta duas ideias muito diferentes:

- **existir um só:** muitas vezes razoável;
- **acesso global:** quase sempre um problema.

O acesso global cria uma dependência *escondida*. A assinatura `fechar_pedido(pedido)` não revela que a função consulta `Config.instancia()`, e o teste descobre da pior forma. É o acoplamento escondido do capítulo 15.

**A alternativa:** criar *um* objeto no ponto de montagem e **passá-lo** a quem precisa. Continua sendo um só, e a dependência fica à vista:

```py
def montar():
    config = ler_configuracao()          # criado uma vez...
    repositorio = Repositorio(config)    # ...e entregue por parâmetro
    return ServicoDePedidos(repositorio)
```

E um detalhe que surpreende: "único" quer dizer único **por processo**. Com dois servidores, há dois Singletons. No capítulo 30 isso vai importar.

## Situação-problema: o Beto viu os pedidos da Carla

> **A cena.** Para não passar o cliente de função em função, alguém criou `Contexto`, um Singleton com o cliente logado. No computador de quem programou funciona sempre. No sábado, chega uma reclamação grave: "abri *meus pedidos* e apareceram os de outra pessoa".

**O que acontece.** O servidor atende várias requisições intercaladas no mesmo processo. Enquanto a de Beto espera o banco, a de Carla começa e troca o valor compartilhado. O programa abaixo reproduz a troca: cada `yield` representa um momento de espera.

```python
class Contexto:
    _instancia = None

    def __new__(cls):
        if cls._instancia is None:
            cls._instancia = super().__new__(cls)
        return cls._instancia


def pagina_com_singleton(quem):
    Contexto().cliente = quem
    yield  # espera o banco; o servidor atende outra requisição
    yield f"{quem} vê os pedidos de {Contexto().cliente}"


def pagina_com_parametro(quem):
    yield
    yield f"{quem} vê os pedidos de {quem}"


def servir_juntos(pagina):
    requisicoes = [pagina("Beto"), pagina("Carla")]
    for r in requisicoes:
        next(r)  # as duas começam...
    return [next(r) for r in requisicoes]  # ...e só depois terminam


print("singleton:", servir_juntos(pagina_com_singleton))
print("parâmetro:", servir_juntos(pagina_com_parametro))
```

Saída:

```text
singleton: ['Beto vê os pedidos de Carla', 'Carla vê os pedidos de Carla']
parâmetro: ['Beto vê os pedidos de Beto', 'Carla vê os pedidos de Carla']
```

**A teoria.** É uma condição de corrida (capítulo 10), só que na memória do programa, onde nenhum banco arbitra. O defeito de fundo é de *tempo de vida*: o cliente logado vale por **uma requisição**, e foi guardado em algo que vive tanto quanto **o processo**. Regra geral: *um dado não pode morar em algo que vive mais que ele*.

**A solução.** Passar o cliente por parâmetro. Quando isso atravessa funções demais, use o recurso que a linguagem oferece para dados por requisição (em Python, `contextvars`), nunca uma variável global comum.

**O que custa.** Um parâmetro a mais em várias assinaturas. Parece feio e é uma virtude: a assinatura conta a verdade.

**Um só para todos, quando pode?** Quando o objeto **não muda** depois de criado (a configuração lida na partida) ou foi feito para uso simultâneo (um conjunto de conexões com o banco).

## Qual escolher?

| Situação | Use |
|---|---|
| Uma classe só | O construtor. Nada mais |
| Escolher entre classes a partir de um dado | Fábrica simples |
| Um *framework* pede uma subclasse que cria algo | Factory Method |
| Objetos que precisam combinar | Abstract Factory |
| Montagem em etapas, com conferência no fim | Builder |
| Quase igual a um que já existe | Prototype |
| Um só no programa | Criar uma vez no ponto de montagem e passar |

## Resumo

- Criacionais concentram a decisão "qual classe?" em um lugar.
- Fábrica simples resolve a maioria dos casos.
- Abstract Factory impede misturar famílias.
- Builder separa montar de usar, e confere no fim.
- Ao copiar, decida o que é compartilhado.
- Do Singleton, fique com o "um só" e dispense o "global".
- Nenhum dado de uma requisição mora em objeto que vive mais que ela.

## Para praticar

1. A fábrica de formas de pagamento passou a exigir que o vale-feira receba o repositório de saldos, e o Pix, a chave da operadora. Quem fornece essas dependências?
2. Um teste passa sozinho e falha quando roda depois de outro. Que padrão você procuraria no código?

<details>
<summary>Respostas comentadas</summary>

1. O ponto de montagem. A fábrica passa a ser um objeto que *recebe* essas peças ao ser criado e as repassa. Ela não deve buscá-las em variáveis globais.
2. Um Singleton, ou outro estado global. O primeiro teste deixou algo guardado que o segundo encontrou. Com o objeto criado e passado em cada teste, um não enxerga o outro.

</details>

## O problema que fica

Sabemos criar os objetos certos. Agora a operadora de cartão mandou a biblioteca dela: os métodos têm outros nomes, os valores são em reais com ponto e os erros são números. Nada disso encaixa na nossa interface, e não podemos alterar o código deles.

**Fontes:** complemento, com base em *Design Patterns* (Gamma, Helm, Johnson e Vlissides), capítulo sobre padrões de criação. Os exemplos e a crítica ao Singleton são elaboração própria, de conhecimento geral da área.

---
[← 19. O que são design patterns](19-o-que-sao-design-patterns.md) · [Sumário](SUMARIO.md) · Próximo: [21. Padrões estruturais →](21-padroes-estruturais.md)
