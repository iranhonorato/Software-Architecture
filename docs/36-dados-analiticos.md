# 36. Dados analíticos: perguntas que atravessam tudo

> **Vem do capítulo 35:** cada banco é ótimo em um formato de pergunta. **Dos capítulos 9, 12 e 13:** agrupamentos, páginas e o relatório que derrubou a loja.
> **Ao final você saberá:** por que vender e analisar pedem organizações opostas, como funciona um armazém de dados, o que é um esquema estrela, por que guardar por coluna acelera e como evitar relatórios que mudam o passado.

## Dois trabalhos opostos

"Beto quer comprar o A12" e "quanto mel vendemos por região, mês a mês, nos últimos três anos?" usam os mesmos dados e não têm mais nada em comum:

| | **OLTP** (transações) | **OLAP** (análise) |
|---|---|---|
| Pergunta típica | Um pedido | Milhões de pedidos resumidos |
| Linhas tocadas | Poucas, todas as colunas | Muitas, poucas colunas |
| Gravações | Constantes, pequenas | Em lotes |
| Quem usa | Clientes, milhares ao mesmo tempo | Ana e analistas, poucos |
| Demora aceitável | Milissegundos | Segundos a minutos |
| Modelo | Normalizado, para gravar certo | Repetido de propósito, para ler fácil |

Colocar os dois no mesmo banco faz um atrapalhar o outro: o relatório expulsa as páginas da loja (capítulo 13) e segura versões antigas (capítulo 12).

## O primeiro passo: uma réplica

Apontar os relatórios para uma réplica só deles (capítulo 32) resolve a disputa por recursos, e por bastante tempo. Mantém, porém, três limites: as tabelas continuam normalizadas, o histórico é só o que o sistema guardou, e os dados de *outros* sistemas (pagamentos, redes sociais, planilhas) continuam fora.

## O armazém de dados

Um **armazém de dados** (*data warehouse*) é um banco separado, abastecido a partir dos outros e organizado para análise:

```text
 Loja (OLTP) ─────┐
 Pagamentos ──────┼──> extrair, limpar, unificar ──> ARMAZÉM ──> painéis, relatórios
 Planilhas ───────┘         (de hora em hora,
                             toda madrugada...)
```

O caminho é chamado de **ETL** (extrair, transformar, carregar). Quando se carrega primeiro e se transforma dentro do armazém, **ELT**.

O trabalho difícil está no meio. Um sistema chama de "SP" o que outro chama de "São Paulo"; um guarda centavos e o outro, reais; os dois têm um cliente 101 que não é a mesma pessoa. O armazém existe para resolver isso *uma vez*, e não em cada relatório.

**O preço:** os números têm a idade da última carga. Para decidir a estratégia do mês, ótimo. Para saber se o A12 está livre, inútil.

## Esquema estrela

A organização clássica tem no centro uma tabela de **fatos** (o que aconteceu, com números) e, em volta, as **dimensões** (quem, o quê, onde, quando):

```text
                 dim_tempo
                     |
 dim_produto ── fato_vendas ── dim_feira
                     |
                dim_cliente
```

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE dim_feira   (feira_id INTEGER PRIMARY KEY, nome TEXT, regiao TEXT);
    CREATE TABLE dim_produto (produto_id INTEGER PRIMARY KEY, nome TEXT, categoria TEXT);
    CREATE TABLE fato_vendas (mes TEXT, feira_id INT, produto_id INT, quantidade INT, valor INT);

    INSERT INTO dim_feira VALUES (1, 'Centro', 'Norte'), (2, 'Lago', 'Norte'), (3, 'Bosque', 'Sul');
    INSERT INTO dim_produto VALUES (1, 'queijo', 'laticínios'), (2, 'mel', 'doces');
    INSERT INTO fato_vendas VALUES
        ('2026-05', 1, 1, 10, 450), ('2026-05', 2, 2, 5, 150), ('2026-05', 3, 2, 8, 240),
        ('2026-06', 1, 2, 20, 600), ('2026-06', 2, 1, 4, 180), ('2026-06', 3, 1, 2, 90);
""")

consulta = """
    SELECT {colunas}, SUM(v.valor)
    FROM fato_vendas v
    JOIN dim_feira f   ON f.feira_id = v.feira_id
    JOIN dim_produto p ON p.produto_id = v.produto_id
    GROUP BY {colunas} ORDER BY {colunas}
"""
for colunas in ("f.regiao", "f.regiao, p.categoria", "f.regiao, f.nome"):
    print("Por", colunas.replace("f.", "").replace("p.", ""))
    for linha in banco.execute(consulta.format(colunas=colunas)):
        print("   ", *linha)
```

Saída:

```text
Por regiao
    Norte 1380
    Sul 330
Por regiao, categoria
    Norte doces 750
    Norte laticínios 630
    Sul doces 240
    Sul laticínios 90
Por regiao, nome
    Norte Centro 1050
    Norte Lago 330
    Sul Bosque 330
```

Uma única forma de consulta responde a dezenas de perguntas: escolhe-se o que somar e por quais dimensões agrupar. Ir de região para feira é **detalhar** (*drill-down*); o contrário, **resumir** (*roll-up*).

As dimensões costumam violar a 3FN de propósito. Se cada região tivesse um gerente, o nome dele ficaria em `dim_feira`, repetido em todas as feiras da região, em vez de ganhar uma tabela própria. É aceitável: ninguém edita à mão, e a carga refaz tudo a partir da origem. As condições do capítulo 8 para desnormalizar estão cumpridas.

### O grão

Antes de criar a tabela de fatos, complete: "cada linha é ___". Uma venda? Um item? O total do dia? É o **grão**. Um grão fino responde a mais perguntas e ocupa mais espaço. Um grão grosso não volta atrás: do total diário não se recupera o horário de pico. Na dúvida, o mais fino. E nunca misture dois grãos na mesma tabela, ou o faturamento dobra (capítulo 9).

### O cubo

Com três dimensões, pense em um cubo em que cada célula é a soma de um mês, uma feira e um produto. Os totais por face podem ser **pré-calculados**. Com *d* dimensões há 2^d agrupamentos possíveis: 8 com três, mais de mil com dez. Por isso materializam-se só os mais usados, e os demais saem deles: o total do ano vem dos meses, sem reler as vendas.

## Guardar por coluna

"Soma do valor por mês" usa duas colunas de uma tabela que pode ter quarenta. O banco tradicional guarda a linha inteira junta, e lê as quarenta. O **colunar** guarda cada *coluna* junta:

```text
Por linha:   [1,Centro,queijo,450] [2,Lago,mel,150] [3,Lago,mel,240]
Por coluna:  [1,2,3]  [Centro,Lago,Lago]  [queijo,mel,mel]  [450,150,240]
```

São dois ganhos: lê-se só o necessário e **comprime-se** muito melhor, porque valores vizinhos se parecem:

```python
import random
import zlib

random.seed(1)
feiras = ["Centro", "Lago", "Bosque", "Praia"]
linhas = sorted(
    (f"2026-{random.randint(1, 12):02}", random.choice(feiras), f"cliente-{random.randrange(10**6)}",
     f"{random.randrange(100, 9999)}")
    for _ in range(50_000)
)
por_linha = "\n".join(",".join(linha) for linha in linhas).encode()
colunas = ["\n".join(coluna).encode() for coluna in zip(*linhas)]

print("Por linha, precisa ler tudo:  100%")
necessarias = len(colunas[0]) + len(colunas[3])
print(f"Por coluna, só mês e valor:   {necessarias / len(por_linha):.0%}")
comprimidas = len(zlib.compress(colunas[0])) + len(zlib.compress(colunas[3]))
print(f"Por coluna e comprimido:      {comprimidas / len(por_linha):.0%}")
print("A coluna mês, sozinha, encolheu mais de 100 vezes:",
      len(colunas[0]) > 100 * len(zlib.compress(colunas[0])))
```

Saída:

```text
Por linha, precisa ler tudo:  100%
Por coluna, só mês e valor:   38%
Por coluna e comprimido:      6%
A coluna mês, sozinha, encolheu mais de 100 vezes: True
```

**O preço:** gravar *uma* venda toca tantos lugares quantas forem as colunas, e montar um pedido inteiro exige juntá-los. Péssimo para a loja, ótimo para a análise. Há ainda um atalho: guardando o mínimo e o máximo de cada bloco, o banco pula blocos inteiros sem lê-los ("aqui só há maio"). Exemplos: BigQuery, Redshift, Snowflake, ClickHouse, DuckDB e o formato de arquivo Parquet.

Um formato **colunar** não é o mesmo que **família de colunas** (capítulo 35), apesar do nome.

## O lago de dados

Definir o modelo antes de carregar exige adivinhar as perguntas. O **lago de dados** (*data lake*) inverte: guarda-se tudo em estado bruto, em arquivos baratos, e transforma-se quando alguém precisar.

| | Armazém | Lago |
|---|---|---|
| Estrutura | Na carga | Na leitura |
| Bom para | Perguntas conhecidas, repetidas | Exploração, dados variados, aprendizado de máquina |
| Risco | Rígido; a carga quebra quando a origem muda | Virar **pântano**: ninguém sabe o que há ali, nem se está certo |
| Dados pessoais | Tratados na entrada | Copiados sem controle, se ninguém cuidar |

A última linha merece atenção. Um lago com cópias brutas de clientes multiplica o risco de vazamento e dificulta atender a um pedido de exclusão. Retire ou troque os dados pessoais na entrada: para "vendas por região" ninguém precisa do telefone do Beto.

Hoje os dois se aproximam: arquivos baratos e abertos, com uma camada por cima que lhes dá tabelas e transações (o ***lakehouse***).

## Situação-problema: a venda que mudou de região

> **A cena.** A feira do Lago mudou da região Norte para a Sul em junho. O relatório de *maio*, já apresentado aos sócios, agora mostra outro valor para o Norte.

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE vendas (feira TEXT, mes TEXT, valor INT);
    INSERT INTO vendas VALUES ('Centro', '2026-05', 450), ('Lago', '2026-05', 150), ('Lago', '2026-06', 180);

    CREATE TABLE so_o_atual (feira TEXT, regiao TEXT);
    INSERT INTO so_o_atual VALUES ('Centro', 'Norte'), ('Lago', 'Sul');

    CREATE TABLE com_historico (feira TEXT, regiao TEXT, desde TEXT, ate TEXT);
    INSERT INTO com_historico VALUES
        ('Centro', 'Norte', '2020-01', '9999-12'),
        ('Lago', 'Norte', '2020-01', '2026-06'), ('Lago', 'Sul', '2026-06', '9999-12');
""")
print("Só o atual:   ", banco.execute("""
    SELECT regiao, SUM(valor) FROM vendas JOIN so_o_atual USING (feira)
    WHERE mes = '2026-05' GROUP BY regiao ORDER BY regiao""").fetchall())
print("Com histórico:", banco.execute("""
    SELECT h.regiao, SUM(v.valor) FROM vendas v
    JOIN com_historico h ON h.feira = v.feira AND v.mes >= h.desde AND v.mes < h.ate
    WHERE v.mes = '2026-05' GROUP BY h.regiao ORDER BY h.regiao""").fetchall())
```

Saída:

```text
Só o atual:    [('Norte', 450), ('Sul', 150)]
Com histórico: [('Norte', 600)]
```

**A teoria.** É a nota fiscal de março do capítulo 8, agora em escala. A dimensão mudou, e sobrescrevê-la reescreveu a história. Chama-se **dimensão de mudança lenta**.

**A solução.** Uma nova *versão* da linha, com período de validade. Repare no `>=` de um lado e `<` do outro: assim nenhum mês cai em duas versões nem em nenhuma.

**O que custa.** Decidir atributo por atributo. Corrigir a grafia do nome deve mesmo sobrescrever; mudar de região, não. Só o negócio sabe a diferença.

## Situação-problema: a carga que rodou duas vezes

> **A cena.** A carga da madrugada falhou no meio, e alguém a executou de novo. As vendas de terça saíram 40% maiores.

**A teoria.** Faltou **idempotência** (capítulo 4). "Acrescente as vendas de terça" repetido acrescenta de novo.

**A solução.** Fazer da carga uma *substituição* de um pedaço bem definido, em uma transação:

```sql
BEGIN;
DELETE FROM fato_vendas WHERE dia = '2026-06-09';
INSERT INTO fato_vendas SELECT ... FROM vendas_brutas WHERE dia = '2026-06-09';
COMMIT;
```

Rodar uma ou cinco vezes dá no mesmo. Isso também resolve os **atrasados**: a venda de terça que só chegou na quinta entra ao recarregar a terça. É comum refazer toda noite os últimos três ou sete dias.

**O que custa.** Reprocessar o que já estava certo. E o número de terça pode mudar até sexta, o que precisa estar escrito no painel: "valores definitivos após 7 dias".

## Situação-problema: dois relatórios, dois faturamentos

> **A cena.** Marketing apresenta R$ 1,2 milhão. Financeiro, R$ 1,05 milhão. A reunião vira uma discussão sobre quem errou.

**O que acontece.** Ninguém. Um soma pedidos *feitos*; o outro, pagamentos *recebidos*, sem cancelados e sem frete.

**A teoria.** Não é um problema de banco, e sim de **vocabulário**. "Faturamento" não foi definido, e cada consulta tomou uma decisão silenciosa.

**A solução.** Uma definição escrita por indicador, com dono, implementada em *um* lugar (uma visão, por exemplo) que todos os painéis usam. E uma conferência automática diária contra uma fonte independente, como o extrato.

**O que custa.** Conversa entre áreas. É a parte mais lenta de qualquer projeto de dados, e a que mais devolve valor.

## Descobrir sem saber a pergunta

Até aqui alguém perguntava. A **mineração de dados** procura padrões que ninguém pediu. O exemplo clássico: *que produtos são comprados juntos?* Testar todos os pares de 10 mil produtos são 50 milhões de combinações. O algoritmo **A-priori** corta quase tudo com uma observação simples: um par só pode ser frequente se **cada um** dos dois for.

```python
from collections import Counter
from itertools import combinations

cestas = [
    {"queijo", "mel", "pão"}, {"queijo", "mel"}, {"pão", "café"}, {"queijo", "mel", "vinho"},
    {"pão", "manteiga"}, {"queijo", "pão", "mel"}, {"alface"}, {"tomate", "pão"},
]
MINIMO = 3

produtos = Counter(p for cesta in cestas for p in cesta)
frequentes = {p for p, n in produtos.items() if n >= MINIMO}
pares = Counter(
    par for cesta in cestas for par in combinations(sorted(cesta & frequentes), 2)
)
print("Produtos:", len(produtos), "| frequentes:", sorted(frequentes))
print("Pares possíveis:", len(list(combinations(produtos, 2))),
      "| examinados:", len(list(combinations(frequentes, 2))))
for (a, b), n in pares.items():
    if n >= MINIMO:
        print(f"{a} + {b}: {n} cestas; de quem leva {b}, {n / produtos[b]:.0%} leva {a}; "
              f"no geral, {produtos[a] / len(cestas):.0%} leva {a}")
```

Saída:

```text
Produtos: 8 | frequentes: ['mel', 'pão', 'queijo']
Pares possíveis: 28 | examinados: 3
mel + queijo: 4 cestas; de quem leva queijo, 100% leva mel; no geral, 50% leva mel
```

A última comparação é essencial. "100% leva mel" impressiona só porque, no geral, metade leva. Se quase todos os clientes levassem mel, a associação não diria nada. E cuidado com a conclusão: **juntos não significa que um causa o outro**. Para saber se expor o mel ao lado do queijo aumenta a venda, é preciso experimentar.

```text
Decisão:  réplica para relatórios já; armazém colunar com carga noturna
          idempotente quando houver mais de uma fonte de dados.
Porquê:   a loja não pode disputar recursos com a análise, e os sócios
          precisam de números que não mudem.
Custo:    dados com até um dia de idade; mais um sistema e uma carga a vigiar.
```

> **Crescer não é dividir.** O armazém é um sistema à parte porque o *trabalho* é outro, e não porque a Feirinha cresceu. A venda continua inteira, em um programa e uma transação.

## Resumo

- Vender toca poucas linhas inteiras; analisar toca poucas colunas de muitas linhas. Separe.
- Comece por uma réplica; o armazém vem quando há várias fontes ou histórico a preservar.
- Estrela: fatos no centro, dimensões em volta. Declare o grão.
- Guardar por coluna lê menos e comprime mais, e é ruim para gravar linha a linha.
- Lago sem cuidado vira pântano, com dados pessoais dentro.
- Guarde versões das dimensões, ou o passado muda.
- Carga é substituição, não acréscimo.
- Defina cada indicador uma vez.

## Para praticar

1. A Ana quer um painel "vendas de hoje, ao vivo" durante o Festival. O armazém noturno serve? O que você propõe?
2. O grão da tabela de fatos é "total por feira por dia". Que perguntas ela não responde? Dá para corrigir depois?
3. Por que não criar índices em árvore B para todas as colunas da tabela de fatos, em vez de usar um formato colunar?

<details>
<summary>Respostas comentadas</summary>

1. Não: os dados têm até um dia. Um contador mantido à parte, atualizado a cada venda, ou uma consulta curta na réplica, com índice por data, a cada 10 segundos. Um número só não justifica um armazém em tempo real.
2. Por produto, por horário, por cliente. Só dá para corrigir se os dados brutos ainda existirem na origem; por isso se prefere o grão fino.
3. O índice é bom para achar poucas linhas. A análise lê grande parte da tabela, e aí visitar a linha por meio do índice é mais caro que ler tudo (capítulo 12). Além disso, dez índices encareceriam cada carga.

</details>

## O problema que fica

Os dados cresceram, ganharam cópias, partições e um armazém. O programa, porém, continua um só, e a equipe já tem 25 pessoas mexendo nele. A fila para publicar cresce, e um relatório pesado ainda consegue derrubar uma venda. É hora de dividir o sistema, ou dá para ir mais longe com o que temos?

**Fontes:** *Database Systems: The Complete Book*, cap. 20 (integração, armazéns, OLAP, esquema estrela, cubos, A-priori); *The Hard Parts*, cap. 14 (armazém e lago, com seus trade-offs). Armazenamento colunar, dimensões com histórico, carga idempotente, *lakehouse* e definição de indicadores são complemento.

---
[← 35. Tipos de banco](35-tipos-de-banco.md) · [Sumário](SUMARIO.md) · Próximo: [37. O monólito no limite →](37-monolito-no-limite.md)
