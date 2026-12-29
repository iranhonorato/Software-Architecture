# 6. Backend: a parte que decide

> **Vem do capítulo 5:** o cliente envia intenções e não é confiável.
> **Ao final você saberá:** o caminho de um pedido dentro do backend, como organizar o código em camadas e a diferença entre autenticar e autorizar.

## O que o backend faz com um pedido

Beto confirma a cesta e o frontend envia `POST /pedidos`. O backend precisa responder, em ordem:

1. **Entendi?** O JSON está bem formado e tem os campos necessários?
2. **Quem é você?** *Autenticação*.
3. **Você pode?** *Autorização*.
4. **Faz sentido pelas regras?** Há estoque? A feira está aberta?
5. **Registre.** Grave no banco.
6. **Responda.** `201 Created`, com o número do pedido.

Os itens 2 e 3 vivem sendo confundidos. Autenticar é conferir o crachá na portaria; autorizar é saber se aquele crachá abre o cofre. Um erro clássico é parar no 2: Beto está logado, pede `GET /pedidos/512`, que é de outra pessoa, e o sistema entrega. Estar identificado não basta; é preciso verificar se o pedido 512 é *dele*.

## Tudo junto dá certo, por um tempo

A versão mais direta mistura tudo:

```py
def criar_pedido(requisicao):
    dados = json.loads(requisicao.corpo)                       # formato
    if dados["quantidade"] < 1:                                # regra
        return 400, "quantidade inválida"
    linha = banco.execute("SELECT preco_centavos, estoque ...") # dados
    if linha.estoque < dados["quantidade"]:                    # regra
        return 409, "sem estoque"
    banco.execute("INSERT INTO pedidos ...")                   # dados
    return 201, json.dumps({"ok": True})                       # formato
```

Funciona. Agora a Ana quer aceitar pedidos também por uma planilha que os restaurantes enviam. A regra do estoque está presa a uma requisição HTTP e não dá para reaproveitar. E para testar a regra é preciso subir servidor e banco.

## Camadas

A solução tradicional separa por tipo de responsabilidade:

```text
┌───────────────────────────────┐
│ Apresentação                  │  fala HTTP e JSON
├───────────────────────────────┤
│ Negócio                       │  conhece as regras da feira
├───────────────────────────────┤
│ Persistência                  │  fala com o banco
└───────────────────────────────┘
                │
          banco de dados
```

Cada camada só conversa com a de baixo. O benefício se chama **isolamento**: trocar o formato de resposta não mexe em regra; trocar o banco não mexe em HTTP.

```python
from dataclasses import dataclass


@dataclass
class Produto:
    id: int
    preco_centavos: int
    estoque: int


class SemEstoque(Exception):
    pass


# --- Persistência: sabe guardar e buscar (aqui, em memória)
class RepositorioEmMemoria:
    def __init__(self, produtos):
        self.produtos = {p.id: p for p in produtos}
        self.pedidos = []

    def buscar_produto(self, id):
        return self.produtos[id]

    def salvar_pedido(self, pedido):
        self.pedidos.append(pedido)
        return len(self.pedidos)


# --- Negócio: só regras. Não sabe o que é HTTP nem SQL
class ServicoDePedidos:
    def __init__(self, repositorio):
        self.repositorio = repositorio

    def criar(self, cliente_id, produto_id, quantidade):
        if quantidade < 1:
            raise ValueError("quantidade deve ser pelo menos 1")
        produto = self.repositorio.buscar_produto(produto_id)
        if produto.estoque < quantidade:
            raise SemEstoque()
        produto.estoque -= quantidade
        total = produto.preco_centavos * quantidade  # o preço vem do NOSSO dado
        numero = self.repositorio.salvar_pedido((cliente_id, produto_id, quantidade, total))
        return numero, total


# --- Apresentação: traduz pedidos e erros para HTTP
def post_pedidos(servico, cliente_id, corpo):
    try:
        numero, total = servico.criar(cliente_id, corpo["produto_id"], corpo["quantidade"])
        return 201, {"pedido": numero, "total_centavos": total}
    except KeyError:
        return 400, {"erro": "campo ausente ou produto inexistente"}
    except ValueError as erro:
        return 400, {"erro": str(erro)}
    except SemEstoque:
        return 409, {"erro": "sem estoque"}


servico = ServicoDePedidos(RepositorioEmMemoria([Produto(id=7, preco_centavos=4500, estoque=2)]))
print(post_pedidos(servico, "beto", {"produto_id": 7, "quantidade": 2, "preco_centavos": 1}))
print(post_pedidos(servico, "carla", {"produto_id": 7, "quantidade": 1}))
print(post_pedidos(servico, "carla", {"produto_id": 7, "quantidade": 0}))
```

Saída:

```text
(201, {'pedido': 1, 'total_centavos': 9000})
(409, {'erro': 'sem estoque'})
(400, {'erro': 'quantidade deve ser pelo menos 1'})
```

Três coisas a notar:

- Beto tentou mandar `preco_centavos: 1` e foi ignorado. A regra de ouro do capítulo 5, aplicada.
- A planilha dos restaurantes pode chamar `servico.criar` diretamente.
- O teste rodou sem servidor e sem banco. Trocar `RepositorioEmMemoria` por um que usa banco não altera a regra.

### O preço das camadas

- **Camada que só repassa.** Se a maioria dos pedidos atravessa as camadas sem que nenhuma faça algo, há burocracia sem benefício. *Fundamentals* chama isso de *architecture sinkhole* e sugere uma régua: 20% de pedidos assim é normal; 80% indica que o estilo não combina com o problema.
- **Uma mudança atravessa tudo.** Acrescentar "embalagem para presente" mexe na apresentação, no negócio e na persistência. As camadas agrupam por *tipo técnico*, não por *assunto*. Vamos rever essa escolha nos capítulos 17 e 26.

## Onde o backend guarda coisas

O servidor pode ser reiniciado a qualquer momento: atualização, falha, falta de luz. Tudo o que está só na memória do programa some.

Se a cesta do Beto vive numa variável do servidor, ela desaparece no reinício. Por isso, um princípio que vai render frutos no capítulo 30:

> O backend processa; quem lembra é o banco.

## Situação-problema: o servidor morre no meio do pedido

> **A cena.** O backend baixou o estoque e ia gravar o pedido. Nesse instante a máquina reinicia. Ou então: Beto fecha o navegador antes de a resposta chegar.

**O que acontece.** São dois casos com efeitos opostos.

*Beto fechou o navegador.* Em geral o servidor nem percebe e **termina o trabalho**. O pedido existe, embora Beto não saiba. Fechar a aba não cancela nada.

*O servidor morreu.* A execução para na linha em que estava. Cada efeito já produzido fora do processo **fica**; os seguintes nunca ocorrem:

```text
baixar estoque   ✔ gravado
-------- queda aqui --------
gravar pedido    ✘ nunca aconteceu
responder        ✘ o cliente vê um erro
```

O programa reiniciado não lembra que havia algo pela metade. Um `try/except` não ajuda, porque não sobrou processo para executar o `except`.

**A teoria.** Uma operação com vários efeitos tem *estados intermediários*, e uma queda pode congelar o sistema em qualquer um deles. Para cada par de linhas consecutivas, pergunte: **se cair exatamente aqui, o que fica errado e quem percebe?** Vamos chamar isso de *teste da queda*. Ele é a ferramenta mais usada deste livro.

**A solução** depende de onde estão os efeitos:

- todos no mesmo banco: uma *transação* torna o conjunto indivisível (capítulo 10);
- em sistemas diferentes: é preciso anotar a intenção antes e saber retomar (capítulos 42, 46 e 47).

**E uma trava no código?** Uma trava em memória (`Lock`, `synchronized`) impede que duas execuções *do mesmo processo* se atropelem. Não protege contra a queda, e deixa de proteger contra o atropelo assim que houver um segundo servidor. Veremos esse caso no capítulo 30.

## Como testar

Separar as camadas já deu o prêmio: a regra pode ser conferida sem HTTP e sem banco. Um **teste de unidade** prepara uma situação, executa e compara com o esperado:

```python
def pode_vender(estoque, quantidade):
    return 1 <= quantidade <= estoque


CASOS = [
    # (estoque, quantidade, esperado, por quê)
    (2, 1, True, "caso comum"),
    (2, 2, True, "leva o último"),
    (2, 3, False, "falta estoque"),
    (2, 0, False, "quantidade zero"),
    (2, -1, False, "negativa devolveria estoque!"),
]

falhas = [c for c in CASOS if pode_vender(c[0], c[1]) != c[2]]
print(f"{len(CASOS) - len(falhas)} de {len(CASOS)} passaram", falhas)
```

Saída:

```text
5 de 5 passaram []
```

Os casos úteis estão nas **bordas**: o último, o zero, o negativo. Escreva um teste sempre que descobrir um defeito, *antes* de corrigi-lo. Na vida real use uma ferramenta própria, como o `pytest`; a ideia é a mesma. Cada parte do sistema pede um tipo de teste, e seções como esta vão apresentá-los aos poucos. O capítulo 41 junta tudo em uma estratégia.

## Resumo

- Um pedido passa por: formato, identidade, permissão, regra, gravação e resposta.
- Autenticação diz quem é; autorização diz o que pode.
- Camadas isolam mudanças e facilitam testes, ao custo de alguma cerimônia.
- Regra de negócio não deve conhecer HTTP nem SQL.
- Não guarde na memória do processo o que não pode ser perdido.
- Teste da queda: entre cada duas linhas, pergunte o que fica errado se o programa morrer ali.

## Para praticar

1. A Ana pede: "pedidos acima de R$ 200 têm frete grátis". Em qual camada entra?
2. No código acima há uma falha grave se dois clientes comprarem *ao mesmo tempo*. Consegue ver onde?

<details>
<summary>Respostas comentadas</summary>

1. Negócio. O frontend pode *mostrar* "faltam R$ 30 para frete grátis", mas quem decide é o backend.
2. Entre verificar `produto.estoque < quantidade` e subtrair, outro pedido pode fazer a mesma verificação. Ambos veem 1 unidade e ambos compram. É o tema do capítulo 10.

</details>

## O problema que fica

Nosso repositório guarda tudo em memória e acabamos de dizer que isso some. Precisamos de alguém que lembre de verdade.

**Fontes:** *Fundamentals*, cap. 10 (camadas, isolamento, *sinkhole*). Autenticação e autorização são complemento.

---
[← 5. Frontend](05-frontend.md) · [Sumário](SUMARIO.md) · Próximo: [7. Banco de dados →](07-banco-de-dados.md)
