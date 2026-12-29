# 16. Modelagem de domínio: achar os limites pelas regras do negócio

> **Vem do capítulo 2:** o negócio contado em fatos e as palavras da Ana. **Do capítulo 8:** entidades e relacionamentos, para tabelas. **Do capítulo 15:** acoplamento, coesão e o alcance de uma mudança.
> **Ao final você saberá:** construir uma linguagem comum, dividir o negócio em subdomínios, reconhecer limites de contexto, proteger regras com agregados e descrever como os contextos se relacionam.

## Modelar tabelas não basta

No capítulo 8 modelamos *dados*: que fatos guardar, sem repetição. Agora modelamos *responsabilidades*: que regras existem, quem cuida de cada uma e até onde vai cada assunto.

As duas perguntas dão respostas diferentes. Para o banco, "produto" é uma tabela só. Para o negócio, veremos que são três coisas.

**Domínio** é o assunto de que o sistema trata: aqui, feiras de produtores. O conjunto de ideias deste capítulo vem do ***Domain-Driven Design*** (DDD), nome do livro de Eric Evans, de 2003.

## Uma linguagem só

No código está `Loja`, `Order` e `status = 3`. A Ana diz "banca", "pedido" e "separado". Cada conversa passa por uma tradução, e é na tradução que os erros entram.

A **linguagem ubíqua** é um acordo: as mesmas palavras na conversa, no código, na tela e no banco.

```py
# Antes                            # Depois
order.status = 3                   pedido.separar()
if order.status == 3: ...          if pedido.separado: ...
```

O teste é ler o código em voz alta para a Ana. Se ela puder dizer "não, isso está errado", a linguagem funciona.

Mantenha um pequeno dicionário e desconfie de dois sinais: **uma palavra com dois sentidos** e **duas palavras para a mesma coisa**. O primeiro é o mais valioso, como veremos.

## Nem toda parte merece o mesmo cuidado

Um domínio se divide em **subdomínios**, e eles não têm o mesmo valor:

| Tipo | O que é | Na Feirinha | O que fazer |
|---|---|---|---|
| **Núcleo** | O que faz o negócio ser escolhido | Pedidos por feira, rateio e repasse aos produtores | Fazer em casa, com o melhor cuidado |
| **Apoio** | Necessário e específico, mas não diferencia | Cadastro de feiras, agenda de entregas | Fazer simples |
| **Genérico** | Igual em qualquer empresa | Pagamento por cartão, envio de e-mail | Comprar ou usar pronto |

É um mapa de *investimento*. O erro caro é inverter: três meses fazendo um sistema próprio de e-mail, e o repasse aos produtores numa planilha.

## Limites de contexto

Pergunte a três pessoas o que é um "produto":

- **Quem cuida da vitrine:** "tem foto, descrição, categoria e avaliação."
- **Quem entrega:** "tem peso, volume e precisa ou não de gelo."
- **Quem faz o repasse:** "tem dono, preço e comissão."

Ninguém está errado. A palavra muda de sentido conforme o assunto, e o ponto em que ela muda é uma fronteira. Um **contexto delimitado** (*bounded context*) é a região em que um modelo e suas palavras têm **um só sentido**.

```text
┌── Catálogo ──────┐   ┌── Entregas ─────┐   ┌── Repasses ──────┐
│ Produto          │   │ Volume          │   │ ItemVendido      │
│  foto, descrição │   │  gramas, gelo   │   │  produtor, preço │
│  categoria       │   │                 │   │  comissão        │
└──────────────────┘   └─────────────────┘   └──────────────────┘
          └── o mesmo produto 7, visto por três assuntos ──┘
```

O que liga os três é a identidade (o produto 7), e mais nada. Cada contexto guarda o que *ele* precisa.

### Como encontrá-los

- **A palavra muda de sentido.** O sinal mais forte.
- **Mudam as pessoas que decidem.** Preço é do produtor; rota é da logística.
- **Muda o ritmo.** A vitrine muda toda semana; o repasse, uma vez por ano.
- **Um fato encerra um assunto.** Nos fatos do capítulo 2, `pagamento recebido` termina a compra e começa a separação. As costuras costumam estar aí.

Um contexto **não é** uma tela, uma tabela nem uma equipe, embora no fim seja bom que cada um tenha uma equipe só.

## Agregados: quem protege a regra

Dentro de um contexto, algumas coisas precisam mudar *juntas* para que as regras valham. "O total do pedido é a soma dos itens" só é verdade se ninguém mexer em um item por fora.

Um **agregado** é um grupo de objetos tratado como unidade, com uma única porta: a **raiz**. Quem está fora fala só com ela.

```python
from dataclasses import dataclass, field


class RegraViolada(Exception):
    pass


@dataclass
class Pedido:  # a raiz do agregado
    MAXIMO_DE_ITENS = 20
    id: int
    estado: str = "aberto"
    _itens: dict = field(default_factory=dict)  # produto -> (quantidade, centavos)

    def acrescentar(self, produto, quantidade, centavos):
        if self.estado != "aberto":
            raise RegraViolada(f"pedido {self.estado} não aceita itens")
        atuais = sum(q for q, _ in self._itens.values())
        if atuais + quantidade > self.MAXIMO_DE_ITENS:
            raise RegraViolada(f"cabem {self.MAXIMO_DE_ITENS} itens; já há {atuais}")
        anterior, _ = self._itens.get(produto, (0, 0))
        self._itens[produto] = (anterior + quantidade, centavos)

    def fechar(self):
        if not self._itens:
            raise RegraViolada("pedido vazio não fecha")
        self.estado = "fechado"

    @property
    def total(self):
        return sum(q * c for q, c in self._itens.values())


pedido = Pedido(id=512)
pedido.acrescentar("queijo", 2, 4500)
for tentativa in (("mel", 19, 3000), ("pão", 1, 1200)):
    try:
        pedido.acrescentar(*tentativa)
        print(tentativa[0], "entrou; total", pedido.total)
    except RegraViolada as motivo:
        print(tentativa[0], "recusado:", motivo)
pedido.fechar()
try:
    pedido.acrescentar("mel", 1, 3000)
except RegraViolada as motivo:
    print("depois de fechar:", motivo)
```

Saída:

```text
mel recusado: cabem 20 itens; já há 2
pão entrou; total 10200
depois de fechar: pedido fechado não aceita itens
```

Três regras práticas:

1. **Uma transação altera um agregado** (capítulo 10). Se a regra exige dois sempre juntos, talvez sejam um só.
2. **Agregados se referem por identificador**, e não por posse: o pedido guarda `cliente_id`, não o cliente inteiro.
3. **Faça-os pequenos.** Uma feira com todos os seus pedidos dentro seria "correta", e cada venda travaria a feira inteira.

As exceções à primeira regra existem. Pedido e estoque mudam juntos na mesma transação porque o negócio exige, e o monólito permite. Só não deixe isso acontecer por descuido.

## Como os contextos se relacionam

Contextos conversam, e a relação tem um lado mais forte. Desenhar isso é fazer um **mapa de contextos**:

| Relação | Quem manda | Exemplo | Cuidado |
|---|---|---|---|
| **Cliente e fornecedor** | O fornecedor ouve o cliente | Entregas pede um campo novo a Pedidos | Combinar prioridades |
| **Conformista** | O fornecedor, e não ouve ninguém | A operadora de cartão define o formato | Aceitar, ou proteger-se |
| **Camada anticorrupção** | Você, na sua fronteira | Um tradutor entre a operadora e Pagamentos | Mais código a manter |
| **Núcleo compartilhado** | Os dois | Uma definição comum de dinheiro | Manter mínimo: mudar exige acordo |
| **Caminhos separados** | Ninguém | Repasses e Catálogo não se falam | Aceitar alguma repetição |

A **camada anticorrupção** é a mais útil para lembrar. O código `51` da operadora vira `limite insuficiente` *na borda*, e o resto do sistema nunca ouve falar em 51.

```text
              Catálogo ──(fornecedor)──> Pedidos ──(fornecedor)──> Entregas
                                            │
                                            └──(fornecedor)──> Repasses
Operadora ──(impõe)──> [anticorrupção] Pagamentos <── Pedidos
```

## Situação-problema: um Produto para todos

> **A cena.** "Para não repetir, criamos uma classe `Produto` que serve a todo mundo." Dois anos depois ela tem 43 campos. A equipe de entregas torna `peso` obrigatório, e o cadastro de *ingressos* para de funcionar. A equipe da vitrine arquiva um produto fora de época, e o repasse das vendas antigas dele some do relatório.

**O que acontece.** Três assuntos dividem um objeto. Cada um mexe nele por motivos próprios, e os outros sofrem. É o acoplamento do capítulo 15 disfarçado de reaproveitamento.

**A teoria.** O modelo único supõe que "produto" seja *uma* coisa. São três, com o mesmo nome. Juntar o que só coincide no nome é o contrário de "cada fato em um lugar só": são fatos **diferentes**. O peso para entrega não é o mesmo conhecimento que a foto da vitrine.

**A solução.** Um modelo por contexto, e a tradução na fronteira:

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class ProdutoDoCatalogo:
    id: int
    nome: str
    foto: str
    arquivado: bool = False


@dataclass(frozen=True)
class Volume:  # é assim que Entregas vê o mesmo produto
    produto_id: int
    gramas: int
    precisa_de_gelo: bool


@dataclass(frozen=True)
class ItemVendido:  # é assim que Repasses o vê: um fato, não um cadastro
    produto_id: int
    produtor: str
    centavos: int


CATALOGO = {7: ProdutoDoCatalogo(7, "Queijo", "queijo.jpg"), 90: ProdutoDoCatalogo(90, "Ingresso A12", "palco.jpg")}
VOLUMES = {7: Volume(7, gramas=700, precisa_de_gelo=True)}  # ingresso não tem volume, e tudo bem
VENDIDOS = [ItemVendido(7, "Sítio Serra", 4500)]


def peso_da_entrega(ids):
    return sum(VOLUMES[i].gramas for i in ids if i in VOLUMES)


def repasse(produtor):
    return sum(v.centavos for v in VENDIDOS if v.produtor == produtor)


print("peso de queijo + ingresso:", peso_da_entrega([7, 90]), "g")
CATALOGO[7] = ProdutoDoCatalogo(7, "Queijo", "queijo.jpg", arquivado=True)
print("repasse depois de arquivar:", repasse("Sítio Serra"))
```

Saída:

```text
peso de queijo + ingresso: 700 g
repasse depois de arquivar: 4500
```

O ingresso não precisa inventar um peso, e arquivar na vitrine não toca nas vendas.

**O que custa.** O nome "Queijo" pode existir em mais de um lugar, e cadastrar um produto novo envolve dois contextos. Para um sistema pequeno e estável, um modelo só é mais simples e está certo. Divida quando os motivos de mudança começarem a brigar.

## Do fato ao limite: um roteiro

1. Escreva os **fatos** do negócio em ordem (capítulo 2).
2. Marque onde muda **quem decide** ou o **sentido de uma palavra**.
3. Dê a cada região um **nome** que a Ana reconheça. Se não sair um nome bom, o corte está errado.
4. Liste as **regras** de cada uma. Regra que ficou dividida entre duas é alerta.
5. Desenhe as **setas** e classifique as relações.
6. Teste com mudanças reais: "e se criarmos assinatura mensal?" Quantas regiões mudam?

Na Feirinha, o resultado é Catálogo, Pedidos (com estoque), Pagamentos, Cupons, Entregas e Repasses. **São limites de assunto, não de programa.** Todos cabem no mesmo monólito.

```text
Decisão:  seis contextos, com Pedidos e Repasses como núcleo.
Porquê:   as palavras e quem decide mudam entre eles; estoque ficou em
          Pedidos porque a venda exige os dois juntos.
Custo:    alguns dados repetidos e traduções nas fronteiras.
Rever:    se uma mesma mudança passar a atingir três contextos.
```

## Resumo

- Modelar dados responde o que guardar; modelar o domínio, quem cuida de cada regra.
- Use as mesmas palavras na conversa e no código.
- Invista no núcleo, simplifique o apoio, compre o genérico.
- Onde a palavra muda de sentido, há um limite de contexto.
- Agregado protege regras que precisam valer juntas: pequeno, e com uma só porta.
- Modelo do outro se traduz na borda, com uma camada anticorrupção.
- Limite de contexto não é limite de programa.

## Para praticar

1. A Ana usa "cliente" para quem compra na feira e para os restaurantes que compram por mês, com contrato e prazo. Um contexto ou dois?
2. Alguém propõe que `Produtor` seja a raiz de um agregado com todos os produtos, pedidos e repasses. O que acontece no sábado?
3. "Autenticação" é núcleo, apoio ou genérico?

<details>
<summary>Respostas comentadas</summary>

1. Há forte sinal de dois: regras, linguagem ("contrato", "prazo") e ritmo diferentes. Confirme com uma mudança: se o prazo dos restaurantes nunca afeta o cliente da feira, são dois.
2. Cada venda de qualquer produto dele altera o mesmo agregado, e todas passam a esperar umas pelas outras (capítulo 10). A regra que justificaria isso não existe: um pedido não depende dos demais.
3. Genérico. É essencial e difícil de fazer bem, mas igual em toda empresa. Use algo pronto e bem testado.

</details>

## O problema que fica

Temos os limites no papel, com nomes e responsabilidades. O código, porém, não os enxerga: qualquer arquivo ainda pode importar qualquer outro e escrever em qualquer tabela. Como transformar esses limites em paredes de verdade?

**Fontes:** complemento, com base nas ideias de *Domain-Driven Design* (Eric Evans, 2003): linguagem ubíqua, subdomínios, contexto delimitado, agregados e mapa de contextos. Limites e componentes: *Fundamentals*, cap. 8; granularidade: *The Hard Parts*, cap. 7.

---
[← 15. O monólito](15-monolito.md) · [Sumário](SUMARIO.md) · Próximo: [17. O monólito modular →](17-monolito-modular.md)
