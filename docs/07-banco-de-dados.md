# 7. Banco de dados: a parte que lembra

> **Vem do capítulo 6:** o backend decide, mas não deve guardar nada importante na própria memória.
> **Ao final você saberá:** modelar tabelas, entender chaves e junções, usar índices, evitar os erros mais comuns e deixar o banco arbitrar disputas simples.

## Por que não um arquivo?

Poderíamos gravar os pedidos em `pedidos.json`. Funciona até surgirem as perguntas: e se dois pedidos gravarem juntos? E se faltar luz no meio da escrita? Como achar os pedidos do Beto sem ler tudo?

Um **banco de dados** é um programa especializado nessas respostas. O tipo mais comum é o **relacional** (PostgreSQL, MySQL, SQLite), que organiza dados em tabelas e se consulta com a linguagem **SQL**. Existem outros tipos (capítulo 35), mas o relacional é o melhor ponto de partida para a maioria dos sistemas.

A rigor, *banco de dados* é o conjunto dos dados, e o programa que cuida deles é o **SGBD** (sistema gerenciador de banco de dados). No dia a dia, chama-se tudo de "banco". Comparado com um arquivo, ele entrega:

| Você teria de programar | O banco já faz | Onde veremos |
|---|---|---|
| Achar um pedido sem ler tudo | Índices e escolha de caminho | Capítulos 12 e 13 |
| Impedir dado inválido | Tipos e restrições | Aqui |
| Várias pessoas gravando juntas | Transações e travas | Capítulos 10 e 11 |
| Não corromper na queda de energia | Log e recuperação | Capítulo 14 |
| Decidir quem vê o quê | Usuários e privilégios | Capítulo 9 |

Este capítulo dá o panorama; os sete seguintes aprofundam cada parte.

## Cada fato em um lugar só

Uma primeira tentativa, em estilo planilha:

| pedido | cliente | telefone | produto | preço |
|---|---|---|---|---|
| 1 | Beto | 9999-1111 | Queijo | 45,00 |
| 2 | Beto | 9999-1111 | Mel | 30,00 |
| 3 | Beto | 9999-**2222** | Pão | 12,00 |

Qual é o telefone do Beto? O fato foi guardado três vezes e as cópias discordam. A solução é a **normalização**: guardar cada fato uma única vez e *apontar* para ele. (O capítulo 8 mostra como chegar a estas tabelas e provar que estão certas.)

```sql
CREATE TABLE clientes (
    id       INTEGER PRIMARY KEY,
    nome     TEXT NOT NULL,
    telefone TEXT NOT NULL
);

CREATE TABLE produtos (
    id             INTEGER PRIMARY KEY,
    nome           TEXT NOT NULL,
    preco_centavos INTEGER NOT NULL CHECK (preco_centavos > 0),
    estoque        INTEGER NOT NULL CHECK (estoque >= 0)
);

CREATE TABLE pedidos (
    id         INTEGER PRIMARY KEY,
    cliente_id INTEGER NOT NULL REFERENCES clientes(id),
    criado_em  TEXT NOT NULL
);

CREATE TABLE itens_do_pedido (
    pedido_id      INTEGER NOT NULL REFERENCES pedidos(id),
    produto_id     INTEGER NOT NULL REFERENCES produtos(id),
    quantidade     INTEGER NOT NULL CHECK (quantidade > 0),
    preco_centavos INTEGER NOT NULL,
    PRIMARY KEY (pedido_id, produto_id)
);
```

- **Chave primária** (`PRIMARY KEY`): identifica a linha de forma única.
- **Chave estrangeira** (`REFERENCES`): aponta para uma linha de outra tabela. O banco recusa pedido de cliente que não existe.
- **Restrições** (`NOT NULL`, `CHECK`): regras que o banco faz valer *sempre*, mesmo que o código tenha um defeito.

### Uma repetição que não é repetição

O preço está em `produtos` e também em `itens_do_pedido`. Violamos a regra? Não: são **fatos diferentes**. Um é "quanto o queijo custa hoje"; o outro, "quanto Beto pagou naquele dia". Se guardássemos só o primeiro, reajustar o queijo reescreveria a história das vendas.

## Juntando de volta

Os dados foram separados para gravar bem. Para ler, usamos a **junção** (`JOIN`):

```sql
SELECT c.nome, p.nome AS produto, i.quantidade
FROM pedidos pe
JOIN clientes c        ON c.id = pe.cliente_id
JOIN itens_do_pedido i ON i.pedido_id = pe.id
JOIN produtos p        ON p.id = i.produto_id
WHERE pe.id = 1;
```

Guarde a facilidade disso: uma pergunta, quatro tabelas, uma resposta. No capítulo 46, quando os dados estiverem em bancos separados, sentiremos falta.

## Índices: achar sem ler tudo

Para achar "trade-off" num livro, você pode ler todas as páginas ou consultar o índice remissivo. Bancos fazem igual. Podemos pedir que o banco conte seu plano:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.execute("CREATE TABLE pedidos (id INTEGER PRIMARY KEY, cliente_id INTEGER, total INTEGER)")
banco.executemany(
    "INSERT INTO pedidos (cliente_id, total) VALUES (?, ?)",
    [(n % 10_000, 1000) for n in range(200_000)],
)


def plano(consulta):
    return banco.execute("EXPLAIN QUERY PLAN " + consulta).fetchone()[-1]


consulta = "SELECT * FROM pedidos WHERE cliente_id = 42"
print("Sem índice:", plano(consulta))
banco.execute("CREATE INDEX idx_pedidos_cliente ON pedidos (cliente_id)")
print("Com índice:", plano(consulta))
print("Linhas encontradas:", len(banco.execute(consulta).fetchall()))
```

Saída:

```text
Sem índice: SCAN pedidos
Com índice: SEARCH pedidos USING INDEX idx_pedidos_cliente (cliente_id=?)
Linhas encontradas: 20
```

`SCAN` é ler a tabela inteira: 200 mil linhas para achar 20. `SEARCH` é ir direto ao ponto.

Então por que não indexar tudo? **Trade-off:** cada índice é uma estrutura a mais, que ocupa espaço e precisa ser atualizada a cada gravação. Você acelera leituras e encarece escritas. Indexe as colunas que aparecem nos filtros e junções frequentes. O capítulo 12 abre essa estrutura.

## Dois erros que quase todo mundo comete

### 1. Montar SQL colando texto

```py
# NUNCA faça isto
banco.execute("SELECT * FROM clientes WHERE nome = '" + nome + "'")
```

Se alguém digitar `' OR '1'='1`, o texto vira parte do comando e a consulta devolve *todos* os clientes. É a **injeção de SQL**. A defesa é simples e definitiva: passar valores como parâmetros.

```py
banco.execute("SELECT * FROM clientes WHERE nome = ?", (nome,))
```

É o mesmo princípio do XSS no capítulo 5: *dado nunca deve ser interpretado como código*.

### 2. Consultar dentro de um laço

```py
pedidos = banco.execute("SELECT id FROM pedidos LIMIT 100").fetchall()
for (id,) in pedidos:
    banco.execute("SELECT * FROM itens_do_pedido WHERE pedido_id = ?", (id,))  # +100 idas
```

São 101 idas ao banco. É o problema **N+1**. Se cada ida custa 1 ms, são 101 ms; com um `JOIN`, uma ida só. Fica escondido no computador de quem programa, onde há 5 pedidos, e aparece em produção, onde há milhares.

## Situação-problema: dois cadastros com o mesmo e-mail

> **A cena.** O código verifica se o e-mail existe e, se não, cadastra. Mesmo assim aparecem duas contas com `beto@exemplo.com`, criadas com 3 ms de diferença.

**O que acontece.** Beto clicou duas vezes. As duas requisições verificaram *antes* de qualquer uma gravar:

```text
Requisição 1: existe? não ──────────────> grava
Requisição 2:      existe? não ───────────────> grava   (duplicado)
```

**A teoria.** O padrão "verificar e depois agir" (*check-then-act*) é frágil porque o mundo pode mudar entre os dois passos. A verificação só vale se for **inseparável** da ação. E quem consegue garantir isso é o banco, por onde *todas* as requisições passam, venham do servidor que vierem.

**A solução.** Declarar a regra, em vez de programá-la:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.execute("CREATE TABLE contas (id INTEGER PRIMARY KEY, email TEXT NOT NULL UNIQUE)")


def cadastrar(email):
    try:
        with banco:
            banco.execute("INSERT INTO contas (email) VALUES (?)", (email.strip().lower(),))
        return "criada"
    except sqlite3.IntegrityError:
        return "já existe"


print(cadastrar("beto@exemplo.com"))
print(cadastrar("Beto@exemplo.com "))
```

Saída:

```text
criada
já existe
```

Com a restrição `UNIQUE`, não verificamos antes: *tentamos*, e o banco arbitra. A segunda gravação falha mesmo que chegue no mesmo milissegundo. Note a normalização do texto: para o banco, `Beto@` e `beto@` são valores distintos.

O mesmo recurso serve ao Festival. Uma tabela `vendas` com `assento_id UNIQUE` torna *impossível* registrar duas vendas do A12, mesmo que o código tenha um defeito. Chamaremos isso de **rede de proteção**.

> **E os números de pedido?** O contador que gera `id` nunca entrega o mesmo número a dois pedidos simultâneos. Em muitos bancos, porém, ele não volta atrás quando uma gravação falha, e surgem buracos: 101, 102, 104. É normal. Não use `id` como prova de que "não falta pedido" nem como ordem exata de conclusão.

## Mudar a estrutura com gente dentro

Toda mudança de tabela deve ser um script versionado junto com o código, chamado **migração**. Vale a mesma regra dos contratos: acrescentar é seguro, remover ou renomear quebra quem ainda usa. Para renomear `telefone` para `celular` sem parar o site:

1. crie `celular`;
2. passe a gravar nas duas;
3. copie os dados antigos;
4. passe a ler da nova;
5. pare de gravar na antiga e, só então, apague.

## Resumo

- Cada fato em um lugar só; o que parece repetição pode ser um fato histórico distinto.
- Chaves e restrições são a última linha de defesa contra dados inválidos.
- Índices aceleram leitura e encarecem escrita.
- Use parâmetros, nunca texto colado. Desconfie de consulta dentro de laço.
- Não verifique para depois agir: declare a regra (`UNIQUE`, `CHECK`) e trate a recusa.
- Mude a estrutura em passos compatíveis.

## Para praticar

1. A Ana quer que cada produto tenha várias fotos. Colunas `foto1`, `foto2`, `foto3`?
2. A tabela `produtos` recebe 1 gravação e 10 mil leituras por hora. A tabela de registros de acesso recebe 10 mil gravações e 1 leitura. Onde você criaria mais índices?

<details>
<summary>Respostas comentadas</summary>

1. Não: a quarta foto exigiria mudar a tabela. Crie `fotos (id, produto_id, endereco, ordem)`, uma linha por foto.
2. Em `produtos`. Na de registros, cada índice cobraria seu preço 10 mil vezes por hora para ajudar uma leitura.

</details>

## O problema que fica

As quatro tabelas da Feirinha apareceram prontas. Agora a Ana quer o Festival, com palcos, shows, artistas, assentos e ingressos. Que tabelas criar? E como saber que estão certas *antes* de enchê-las de dados?

**Fontes:** *System Design Interview*, cap. 1; *The Hard Parts*, cap. 6. *Banco de Dados* (e-Tec), aulas 1, 3 e 4 (papel do SGBD, chaves, criação de tabelas); *SQL: Curso Prático*, caps. 2 a 5. N+1, *check-then-act* e migrações são complemento.

---
[← 6. Backend](06-backend.md) · [Sumário](SUMARIO.md) · Próximo: [8. Modelagem →](08-modelagem.md)
