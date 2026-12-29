# 9. SQL na prática: fazer perguntas sem se enganar

> **Vem dos capítulos 7 e 8:** tabelas normalizadas, chaves e a junção básica.
> **Ao final você saberá:** ler uma consulta na ordem em que ela é avaliada, agrupar, preservar quem "não tem nada", escapar das armadilhas do vazio (`NULL`), paginar direito e dar a cada usuário só o acesso necessário.

SQL é uma linguagem **declarativa**: você descreve *o resultado* que quer, e o banco escolhe *como* obtê-lo (capítulo 13). O perigo típico, portanto, não é o erro na tela. É a consulta que roda, devolve um número plausível e está errada.

## A ordem em que se escreve não é a ordem em que se avalia

```text
Escreve-se:  SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT

Avalia-se:   1. FROM / JOIN   juntar as tabelas
             2. WHERE         descartar linhas
             3. GROUP BY      formar grupos
             4. HAVING        descartar grupos
             5. SELECT        calcular as colunas do resultado
             6. ORDER BY      ordenar
             7. LIMIT         cortar
```

Isso explica quase todas as dúvidas de iniciante. `WHERE SUM(total) > 100` falha porque no passo 2 ainda não existem grupos: condição sobre grupo vai no `HAVING`. E sem `ORDER BY` **não há ordem garantida**, mesmo que ontem tenha vindo ordenado.

## Junção interna e externa

A pergunta da Ana era "quanto cada feira vendeu, *inclusive as que não venderam nada*":

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE feiras  (id INTEGER PRIMARY KEY, nome TEXT);
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, feira_id INTEGER, total INTEGER);
    INSERT INTO feiras  VALUES (1, 'Centro'), (2, 'Lago'), (3, 'Bosque');
    INSERT INTO pedidos VALUES (1, 1, 50), (2, 1, 70), (3, 2, 30);
""")

print("JOIN:")
for linha in banco.execute("""
    SELECT f.nome, SUM(p.total) FROM feiras f
    JOIN pedidos p ON p.feira_id = f.id
    GROUP BY f.id, f.nome ORDER BY f.id
"""):
    print("  ", linha)

print("LEFT JOIN:")
for linha in banco.execute("""
    SELECT f.nome, COUNT(*), COUNT(p.id), COALESCE(SUM(p.total), 0) FROM feiras f
    LEFT JOIN pedidos p ON p.feira_id = f.id
    GROUP BY f.id, f.nome ORDER BY f.id
"""):
    print("  ", linha)
```

Saída:

```text
JOIN:
   ('Centro', 120)
   ('Lago', 30)
LEFT JOIN:
   ('Centro', 2, 2, 120)
   ('Lago', 1, 1, 30)
   ('Bosque', 1, 0, 0)
```

- **`JOIN`** (interna) só devolve pares. O Bosque desaparece, e ninguém percebe a ausência.
- **`LEFT JOIN`** (externa) preserva todas as linhas da esquerda e preenche com `NULL` o que não tem par.

Repare no Bosque: `COUNT(*)` conta *linhas* e diz 1, embora não haja pedido. `COUNT(p.id)` conta valores não nulos e diz 0. Quase sempre é o segundo que você quer.

**A cilada:** com `LEFT JOIN`, uma condição sobre a tabela da direita no `WHERE` desfaz o efeito. `WHERE p.total > 40` elimina o Bosque, porque o `NULL` dele não passa. Coloque a condição no `ON`: `LEFT JOIN pedidos p ON p.feira_id = f.id AND p.total > 40`.

## O vazio não é um valor

`NULL` significa "desconhecido" ou "não se aplica". Não é zero nem texto vazio. E comparar com o desconhecido dá um terceiro resultado, que não é verdadeiro nem falso:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
nomes = {1: "verdadeiro", 0: "falso", None: "desconhecido"}
for expressao in (
    "NULL = NULL",
    "NULL <> 5",
    "NULL IS NULL",
    "NULL AND 0",
    "NULL OR 1",
    "3 NOT IN (1, 2)",
    "3 NOT IN (1, 2, NULL)",
):
    print(f"{expressao:24}", nomes[banco.execute(f"SELECT {expressao}").fetchone()[0]])
```

Saída:

```text
NULL = NULL              desconhecido
NULL <> 5                desconhecido
NULL IS NULL             verdadeiro
NULL AND 0               falso
NULL OR 1                verdadeiro
3 NOT IN (1, 2)          verdadeiro
3 NOT IN (1, 2, NULL)    desconhecido
```

É a **lógica de três valores**. Duas regras a tornam previsível: `WHERE` só deixa passar o que é *verdadeiro*, e o desconhecido só se resolve quando o outro lado decide sozinho (falso `AND` qualquer coisa é falso; verdadeiro `OR` qualquer coisa é verdadeiro). Para testar o vazio, use `IS NULL`.

A melhor defesa vem do capítulo 8: coluna que não pode faltar é `NOT NULL`.

## Situação-problema: a lista de convidados que voltou vazia

> **A cena.** A equipe quer mandar uma promoção a quem *nunca* comprou. A consulta, que sempre funcionou, hoje devolve zero pessoas.

```sql
SELECT nome FROM clientes
WHERE id NOT IN (SELECT cliente_id FROM pedidos);
```

**O que acontece.** Ontem passou a existir a compra sem cadastro, que grava `cliente_id` vazio. Bastou **um** `NULL` na lista.

**A teoria.** `3 NOT IN (1, 2, NULL)` equivale a `3<>1 AND 3<>2 AND 3<>NULL`. O último termo é desconhecido, e o conjunto nunca chega a verdadeiro. O banco está sendo rigoroso: "não sei se 3 está na lista, pois um dos itens é desconhecido".

**A solução.** Perguntar por *existência*, que só pode ser sim ou não:

```sql
SELECT c.nome FROM clientes c
WHERE NOT EXISTS (SELECT 1 FROM pedidos p WHERE p.cliente_id = c.id);
```

**O que custa.** Nada em desempenho, na maioria dos bancos. Adote `NOT EXISTS` como padrão para "os que não têm".

## Situação-problema: o faturamento que dobrou

> **A cena.** O relatório mostra R$ 260 de faturamento. O extrato mostra R$ 150. Ninguém mexeu nos dados; só acrescentaram a coluna "quantidade de itens".

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, frete INTEGER, total INTEGER);
    CREATE TABLE itens (pedido_id INTEGER, produto TEXT);
    INSERT INTO pedidos VALUES (1, 10, 110), (2, 10, 40);
    INSERT INTO itens VALUES (1, 'queijo'), (1, 'mel'), (2, 'pão');
""")

errada = "SELECT SUM(p.total), COUNT(*) FROM pedidos p JOIN itens i ON i.pedido_id = p.id"
certa = """
    SELECT SUM(p.total), SUM(i.quantos)
    FROM pedidos p
    JOIN (SELECT pedido_id, COUNT(*) AS quantos FROM itens GROUP BY pedido_id) i
      ON i.pedido_id = p.id
"""
print("Somar depois de multiplicar:", banco.execute(errada).fetchone())
print("Agrupar antes de juntar:    ", banco.execute(certa).fetchone())
```

Saída:

```text
Somar depois de multiplicar: (260, 3)
Agrupar antes de juntar:     (150, 3)
```

**A teoria.** Toda junção 1:N **repete** o lado 1. O pedido 1 tem dois itens, aparece em duas linhas e seu total é somado duas vezes. O "grão" do resultado (o que cada linha representa) mudou de *pedido* para *item* sem que ninguém notasse.

**A solução.** Agrupar cada tabela até o mesmo grão *antes* de juntar. `SUM(DISTINCT total)` parece resolver, mas é outra armadilha: dois pedidos de mesmo valor contariam como um.

**O hábito que evita.** Antes de somar, diga em voz alta: "cada linha deste resultado é um ___". E confira contra uma fonte independente, como o extrato.

## Perguntas dentro de perguntas

**Subconsulta** é um `SELECT` dentro de outro. "Pedidos acima da média":

```sql
SELECT id, total FROM pedidos
WHERE total > (SELECT AVG(total) FROM pedidos);
```

Quando a consulta cresce, dê nome às etapas com `WITH`. E para comparar uma linha com as *vizinhas* sem perder o detalhe, existem as **funções de janela**. "Os dois produtos mais vendidos de cada feira":

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE vendas (feira TEXT, produto TEXT, quantidade INTEGER);
    INSERT INTO vendas VALUES
        ('Centro', 'queijo', 40), ('Centro', 'mel', 25), ('Centro', 'pão', 60),
        ('Lago', 'mel', 15), ('Lago', 'queijo', 5), ('Lago', 'pão', 10);
""")
for linha in banco.execute("""
    WITH classificadas AS (
        SELECT feira, produto, quantidade,
               ROW_NUMBER() OVER (PARTITION BY feira ORDER BY quantidade DESC) AS posicao
        FROM vendas
    )
    SELECT feira, posicao, produto, quantidade
    FROM classificadas WHERE posicao <= 2 ORDER BY feira, posicao
"""):
    print(linha)
```

Saída:

```text
('Centro', 1, 'pão', 60)
('Centro', 2, 'queijo', 40)
('Lago', 1, 'mel', 15)
('Lago', 2, 'pão', 10)
```

`GROUP BY` funde as linhas do grupo em uma; a janela calcula sobre o grupo e **mantém** cada linha.

## Situação-problema: o pedido que aparece em duas páginas

> **A cena.** A equipe percorre os pedidos de 20 em 20 para conferi-los. Alguns aparecem repetidos, e um cliente jura que o dele nunca foi visto.

**O que acontece.** A página 2 pede `ORDER BY criado_em DESC LIMIT 20 OFFSET 20`: "pule 20". Entre uma página e outra entraram três pedidos novos no topo. Os três últimos da página 1 escorregaram para a 2. Com cancelamentos ocorre o contrário: alguém sobe e é pulado.

**A teoria.** `OFFSET` é uma posição em uma lista que se mexe. Há ainda um custo: para pular 100 mil linhas, o banco precisa produzi-las e jogá-las fora. E, se dois pedidos têm o mesmo `criado_em`, a ordem entre eles pode variar de uma execução para outra.

**A solução.** Continuar a partir de **onde parou**, e não de quantos já viu, com um desempate único:

```sql
SELECT id, criado_em, total FROM pedidos
WHERE (criado_em, id) < (:ultimo_criado_em, :ultimo_id)
ORDER BY criado_em DESC, id DESC
LIMIT 20;
```

**O que custa.** Perde-se o "ir para a página 37". Para rolagem contínua e para processar tudo em lotes, é a escolha certa. Com um índice em `(criado_em, id)`, a página mil é tão rápida quanto a primeira (capítulo 12).

## Quando o banco guarda mais que dados

| Recurso | O que é | Bom para | Cuidado |
|---|---|---|---|
| **Visão** (*view*) | Consulta com nome, usada como tabela | Esconder junções e colunas sensíveis | Não acelera: é executada a cada uso |
| **Visão materializada** | O resultado gravado | Leitura cara e repetida | Envelhece até ser atualizada |
| **Procedimento** | Código que roda no banco | Muitas idas e vindas viram uma | Lógica fora do repositório e dos testes habituais |
| **Gatilho** (*trigger*) | Código disparado por uma gravação | Auditoria: quem mudou o quê | Efeito invisível para quem lê o programa |

Prefira o mecanismo mais simples: restrição (`CHECK`, `UNIQUE`) antes de gatilho, e gatilho só para o que deve valer *não importa quem grave*. Um gatilho de auditoria:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE produtos (id INTEGER PRIMARY KEY, nome TEXT, preco INTEGER);
    CREATE TABLE auditoria_precos (produto_id INTEGER, de INTEGER, para INTEGER);
    CREATE TRIGGER registra_preco AFTER UPDATE OF preco ON produtos
    WHEN OLD.preco <> NEW.preco
    BEGIN
        INSERT INTO auditoria_precos VALUES (OLD.id, OLD.preco, NEW.preco);
    END;
    INSERT INTO produtos VALUES (1, 'queijo', 4500), (2, 'mel', 3000);
""")
banco.execute("UPDATE produtos SET preco = 4800 WHERE id = 1")
banco.execute("UPDATE produtos SET preco = 3000 WHERE id = 2")  # não mudou nada
print(banco.execute("SELECT * FROM auditoria_precos").fetchall())
```

Saída:

```text
[(1, 4500, 4800)]
```

Se `preco` aceitasse vazio, `OLD.preco <> NEW.preco` seria *desconhecido* na mudança de vazio para 4800, e ela escaparia da auditoria. É a lógica de três valores de novo.

## Situação-problema: o site que podia apagar tudo

> **A cena.** Uma falha de injeção (capítulo 7) escapou em uma tela esquecida. O invasor não só leu dados: apagou tabelas. A aplicação conectava-se como administradora do banco.

**A teoria.** É o princípio do **menor privilégio**: cada um recebe o mínimo para fazer seu trabalho. Ele não evita a falha; *limita o estrago* quando ela ocorre.

**A solução.** Um usuário do banco por papel:

```sql
CREATE VIEW vendas_por_feira AS
    SELECT feira_id, COUNT(*) AS pedidos, SUM(total) AS total
    FROM pedidos GROUP BY feira_id;

GRANT SELECT, INSERT, UPDATE ON pedidos, itens_do_pedido TO site;   -- sem DELETE nem DROP
GRANT SELECT ON vendas_por_feira TO relatorios;                      -- só o resumo, sem clientes
REVOKE SELECT ON vendas_por_feira FROM relatorios;                   -- e assim se retira, quando não for mais preciso
```

O usuário `relatorios` enxerga totais e não consegue chegar ao telefone de ninguém. As migrações usam um terceiro usuário, com poder para alterar tabelas, que a aplicação não conhece.

**O que custa.** Mais credenciais para guardar, e um "permissão negada" ocasional. É o tipo de erro que se quer receber.

## Como testar

SQL errado raramente dá erro: dá *número errado*. E um dublê não ajuda, porque é justamente o banco que precisa ser consultado. Aqui se usa um **teste de integração**: um banco de verdade, pequeno, com dados escolhidos para provocar as armadilhas deste capítulo.

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE feiras (id INTEGER PRIMARY KEY, nome TEXT);
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, feira_id INTEGER, total INTEGER);
    INSERT INTO feiras VALUES (1, 'Centro'), (2, 'Lago');       -- Lago: sem vendas
    INSERT INTO pedidos VALUES (1, 1, 50), (2, 1, 70), (3, NULL, 30);  -- um sem feira
""")
CANDIDATAS = {
    "junção interna": "SELECT f.nome, SUM(p.total) FROM feiras f JOIN pedidos p ON p.feira_id = f.id GROUP BY f.id",
    "junção externa": """SELECT f.nome, COALESCE(SUM(p.total), 0) FROM feiras f
                         LEFT JOIN pedidos p ON p.feira_id = f.id GROUP BY f.id""",
}
ESPERADO = {("Centro", 120), ("Lago", 0)}
for nome, sql in CANDIDATAS.items():
    obtido = set(banco.execute(sql))
    print(f"{nome}: {'passou' if obtido == ESPERADO else f'FALHOU, veio {obtido}'}")
```

Saída:

```text
junção interna: FALHOU, veio {('Centro', 120)}
junção externa: passou
```

O segredo está nos dados de teste: inclua sempre **um lado sem par, um `NULL`, um empate e uma duplicata**. Use o mesmo produto de banco da produção, porque os detalhes mudam de um para outro.

## Resumo

- Leia a consulta na ordem de avaliação: `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`.
- `JOIN` esconde quem não tem par; `LEFT JOIN` preserva, desde que a condição fique no `ON`.
- `NULL` é desconhecido. Para "os que não têm", use `NOT EXISTS`.
- Junção 1:N repete o lado 1: agrupe antes de somar.
- Pagine a partir do último visto, com desempate único.
- Prefira restrição a gatilho. Visões também servem para limitar acesso.
- Menor privilégio: a aplicação não é administradora.

## Para praticar

1. `SELECT AVG(nota) FROM avaliacoes` com as notas 5, 3 e `NULL`. Qual é o resultado? E se a Ana considera que "sem nota" vale zero?
2. Escreva "feiras com mais de 100 pedidos em junho". O que vai no `WHERE` e o que vai no `HAVING`?
3. Um relatório junta `pedidos` com `itens` *e* com `pagamentos` (um pedido pode ter vários de cada). Um pedido com 3 itens e 2 pagamentos aparece em quantas linhas?

<details>
<summary>Respostas comentadas</summary>

1. 4: as funções de agregação ignoram `NULL`. Se vale zero, `AVG(COALESCE(nota, 0))`, que dá 2,67. A decisão é de negócio, e o SQL escolhe uma em silêncio se você não disser.
2. O mês vai no `WHERE` (é da linha); a contagem, no `HAVING` (é do grupo): `WHERE criado_em >= '2026-06-01' AND criado_em < '2026-07-01' GROUP BY feira_id HAVING COUNT(*) > 100`.
3. Seis (3 × 2). Tanto a soma dos itens quanto a dos pagamentos sairiam erradas. Agrupe os dois antes de juntar.

</details>

## O problema que fica

Sabemos modelar e perguntar. Falta gravar com segurança. Criar um pedido envolve inserir o pedido, inserir os itens e baixar o estoque. E se faltar luz entre o segundo e o terceiro passo? E a falha do final do capítulo 6, com dois clientes disputando o último queijo?

**Fontes:** *SQL: Curso Prático*, caps. 6 a 13 (junções, grupos, subconsultas, visões, direitos); *Database Systems: The Complete Book*, caps. 6 a 8 (lógica de três valores, junções externas, visões, gatilhos, privilégios); *Banco de Dados* (e-Tec), aulas 5 a 7. Paginação por posição, funções de janela e a multiplicação de linhas são complemento.

---
[← 8. Modelagem](08-modelagem.md) · [Sumário](SUMARIO.md) · Próximo: [10. Transações e concorrência →](10-transacoes-e-concorrencia.md)
