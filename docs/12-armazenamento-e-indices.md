# 12. Armazenamento e índices: onde os dados moram

> **Vem do capítulo 7:** índices aceleram leitura e encarecem escrita. **Do capítulo 11:** travas e versões de linhas.
> **Ao final você saberá:** por que o banco pensa em páginas, como uma árvore B encontra uma linha entre milhões, como montar um índice de várias colunas e por que um índice existente pode ser ignorado.

## O banco não lê linhas, lê páginas

Memória é rápida, cara e se apaga sem energia. Disco é lento, barato e permanente. A distância entre eles comanda todo o projeto de um banco:

| Onde | Tempo típico de acesso | Se fosse em escala humana |
|---|---|---|
| Memória | ~100 ns | 1 segundo |
| SSD | ~100 µs | 17 minutos |
| Disco rígido | ~10 ms | mais de 1 dia |

Como a ida ao disco é cara, ninguém vai buscar uma linha só. O banco lê e grava **páginas**: blocos de tamanho fixo, 8 KB no PostgreSQL e 16 KB no MySQL, com dezenas de linhas cada.

Daí a regra que orienta o resto deste capítulo e do próximo: **o custo de uma operação é, em boa aproximação, o número de páginas que ela toca**. O trabalho do processador sobre elas costuma ser pequeno em comparação.

Conta de guardanapo: 10 milhões de pedidos × 200 bytes = 2 GB, cerca de 250 mil páginas de 8 KB. Achar um pedido lendo tudo são 250 mil páginas. Com um índice, veremos, são 4 ou 5.

### A área de memória do banco

Páginas lidas ficam guardadas em uma região chamada ***buffer pool***. Se a próxima consulta precisa da mesma página, não há ida ao disco. Quando falta espaço, sai a que não é usada há mais tempo, ou algo parecido.

Duas consequências práticas:

- **O banco fica rápido quando os dados *ativos* cabem na memória.** Não é preciso caber tudo: pedidos de 2019 podem ficar no disco.
- **A primeira consulta depois de reiniciar é lenta.** A memória está vazia. É o "banco frio", e reaparecerá quando uma réplica assumir (capítulo 32).

E uma alteração? O banco muda a página *na memória*, marca-a como suja e a grava depois. O que impede de perdê-la numa queda é o assunto do capítulo 14.

## A árvore B

Um índice poderia ser uma lista ordenada, com busca binária. Para 10 milhões de chaves seriam uns 23 passos, cada um possivelmente em uma página diferente. A **árvore B** reduz isso colocando *centenas* de chaves por página:

```text
                     [ 300 | 700 ]                        raiz (sempre na memória)
                    /      |      \
        [100 | 200]   [400 | 550]   [800 | 900]           nível intermediário
         /   |   \     /   |   \     /   |   \
       folhas ↔ folhas ↔ folhas ↔ folhas ↔ folhas         em ordem, ligadas entre si
         |
         └─> endereço da linha na tabela
```

Cada página diz "as chaves entre 300 e 700 estão naquela filha". A variante usual (B+) guarda os endereços só nas folhas, que são encadeadas. Por isso ela serve tanto para achar *um* valor quanto para percorrer *um intervalo*: desce-se até o começo e caminha-se para o lado.

O número de níveis cresce muito devagar:

```python
FILHAS_POR_PAGINA = 300  # chave e ponteiro de ~20 bytes, página de 8 KB, 3/4 cheia


def niveis(linhas):
    altura, alcance = 1, FILHAS_POR_PAGINA
    while alcance < linhas:
        altura, alcance = altura + 1, alcance * FILHAS_POR_PAGINA
    return altura


for linhas in (300, 90_000, 27_000_000, 8_100_000_000):
    print(f"{linhas:>13,} linhas -> níveis: {niveis(linhas)}".replace(",", "."))
```

Saída:

```text
          300 linhas -> níveis: 1
       90.000 linhas -> níveis: 2
   27.000.000 linhas -> níveis: 3
8.100.000.000 linhas -> níveis: 4
```

De 90 mil para 27 milhões de linhas, *um* nível a mais. E a raiz quase sempre está na memória. É por isso que um bom índice continua rápido quando a tabela cresce trezentas vezes.

### O preço, agora explicado

Inserir uma linha exige inserir uma entrada em **cada** índice, em páginas diferentes. Se a folha está cheia, ela se **divide** em duas, e a página acima ganha uma entrada. Uma tabela com oito índices transforma uma gravação em nove.

A ordem das chaves também pesa. Com `id` crescente, as inserções caem sempre na última folha, já na memória. Com identificadores sorteados (UUID v4), cada uma cai em uma folha ao acaso; quando o índice não cabe na memória, cada inserção vira uma leitura de disco. É mais um motivo para os identificadores que começam pelo tempo (capítulo 33).

## Índices de várias colunas

Um índice em `(feira_id, criado_em)` é como uma lista telefônica: por sobrenome e, dentro dele, por nome. Serve para achar "Silva", ou "Silva, Ana". Não serve para achar todas as "Ana".

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, feira_id INT, criado_em TEXT, total INT, obs TEXT);
    CREATE INDEX idx_feira_data ON pedidos (feira_id, criado_em);
""")


def plano(titulo, consulta):
    etapas = [linha[-1] for linha in banco.execute("EXPLAIN QUERY PLAN " + consulta)]
    print(f"{titulo}\n    {' + '.join(etapas)}")


plano("Só a primeira coluna:", "SELECT * FROM pedidos WHERE feira_id = 7")
plano("As duas:", "SELECT * FROM pedidos WHERE feira_id = 7 AND criado_em >= '2026-06-01'")
plano("Só a segunda:", "SELECT * FROM pedidos WHERE criado_em >= '2026-06-01'")
plano("Filtro e ordem:", "SELECT * FROM pedidos WHERE feira_id = 7 ORDER BY criado_em")
plano("Tudo está no índice:", "SELECT criado_em FROM pedidos WHERE feira_id = 7")
```

Saída:

```text
Só a primeira coluna:
    SEARCH pedidos USING INDEX idx_feira_data (feira_id=?)
As duas:
    SEARCH pedidos USING INDEX idx_feira_data (feira_id=? AND criado_em>?)
Só a segunda:
    SCAN pedidos
Filtro e ordem:
    SEARCH pedidos USING INDEX idx_feira_data (feira_id=?)
Tudo está no índice:
    SEARCH pedidos USING COVERING INDEX idx_feira_data (feira_id=?)
```

Lições:

1. **A ordem das colunas importa.** Primeiro as comparadas por *igualdade*, depois a de *intervalo* ou de ordenação.
2. **Índice também ordena.** No quarto caso não há etapa de ordenação: as entradas já saem na ordem certa.
3. **Índice de cobertura.** No último, a tabela nem é visitada. Tudo o que a consulta pede está no próprio índice.

E um índice em `(feira_id, criado_em)` torna redundante outro só em `(feira_id)`.

## Visitar a tabela custa

O índice comum diz *onde* a linha está. Depois é preciso buscá-la. Se 5.000 pedidos atendem ao filtro e estão espalhados, podem ser 5.000 páginas diferentes.

- **Índice agrupado** (*clustered*): a própria tabela fica guardada na ordem do índice. Linhas vizinhas na chave são vizinhas no disco, e intervalos saem quase de graça. Só pode haver um, já que a tabela tem uma ordem só. No MySQL (InnoDB) é a chave primária.
- **Índice secundário:** todos os demais. Ótimo para achar poucas linhas.

Por isso, se a consulta pede uma fração grande da tabela, ler tudo em sequência sai mais barato. O índice perde bem antes da metade; frequentemente já em poucos por cento.

## Outros formatos

| Índice | Bom para | Não serve para |
|---|---|---|
| **Árvore B** | Igualdade, intervalo, ordem, prefixo | Procurar no meio de um texto |
| **Hash** | Só igualdade | Intervalo e ordem |
| **Invertido** | Palavra → documentos que a contêm. É a base da busca textual | Igualdade simples (exagero) |
| **Bitmap** | Colunas com poucos valores, combinadas com `AND`/`OR`, em dados analíticos (capítulo 36) | Muitas gravações simultâneas |
| **Espacial** (árvore R) | "Feiras num raio de 5 km" | Dados sem geometria |

Na dúvida, árvore B. É o padrão de quase todo banco relacional.

### E se quase tudo for gravação?

A árvore B altera páginas espalhadas. Existe um desenho oposto, a **árvore LSM**: as gravações vão para a memória, são despejadas em arquivos ordenados que nunca mudam, e uma tarefa de fundo os funde de tempos em tempos. Gravar fica muito barato. Ler pode exigir olhar vários arquivos, e a fusão consome disco em segundo plano. É o motor típico dos bancos de família de colunas (capítulo 35).

## Situação-problema: o índice que existe e não é usado

> **A cena.** A busca de cliente por e-mail está lenta. "Mas tem índice!", e tem mesmo.

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE clientes (id INTEGER PRIMARY KEY, email TEXT, nome TEXT);
    CREATE INDEX idx_email ON clientes (email);
""")


def plano(consulta):
    return banco.execute("EXPLAIN QUERY PLAN " + consulta).fetchone()[-1]


por_funcao = "SELECT nome FROM clientes WHERE lower(email) = 'beto@exemplo.com'"
print("Coluna pura:       ", plano("SELECT nome FROM clientes WHERE email = 'beto@exemplo.com'"))
print("Dentro de função:  ", plano(por_funcao))
banco.execute("CREATE INDEX idx_email_minusculo ON clientes (lower(email))")
print("Índice da expressão:", plano(por_funcao))
```

Saída:

```text
Coluna pura:        SEARCH clientes USING INDEX idx_email (email=?)
Dentro de função:   SCAN clientes
Índice da expressão: SEARCH clientes USING INDEX idx_email_minusculo (<expr>=?)
```

**A teoria.** O índice está ordenado por `email`, e não por `lower(email)`. É como procurar em uma lista telefônica pela *última* letra do sobrenome. As causas mais comuns:

| Consulta | Por que o índice não ajuda | Correção |
|---|---|---|
| `lower(email) = ...` | Outra ordem | Índice sobre a expressão, ou guardar já normalizado |
| `date(criado_em) = '2026-06-10'` | Idem | `criado_em >= '2026-06-10' AND criado_em < '2026-06-11'` |
| `nome LIKE '%queijo%'` | Não se sabe por onde começar | Índice de busca textual |
| `status = 'entregue'` (95% das linhas) | Ler tudo é mais barato | Nenhuma: o banco está certo |
| `status = 'pendente'` (0,1%) | Pode ajudar muito | Índice **parcial**: `... WHERE status = 'pendente'` |

**O hábito.** Não adivinhe: peça o plano (capítulo 13).

## Situação-problema: criar o índice parou as vendas

> **A cena.** Às 10h20 do Festival, alguém descobre o índice que falta e executa `CREATE INDEX`. O site congela por seis minutos.

**O que acontece.** Construir o índice exige ler e ordenar a tabela inteira. Para que nada mude no meio, a forma comum **bloqueia as gravações** até terminar.

**A teoria.** É a mesma tensão do capítulo 11, com uma operação que precisa da tabela toda. E há um agravante: se o comando fica *esperando* a trava, quem chega depois pode entrar na fila atrás dele. Assim, até um comando rápido trava tudo se houver uma transação longa na frente.

**A solução.** Usar a construção sem bloqueio (`CREATE INDEX CONCURRENTLY` no PostgreSQL; outros têm equivalentes). O banco fotografa, constrói e depois acrescenta o que mudou, o mesmo desenho "fotografia mais log" que voltará várias vezes. Defina também um limite de espera pela trava, para desistir em vez de bloquear.

**O que custa.** Demora mais, não pode rodar dentro de uma transação e, se falhar, deixa um índice inválido a remover.

## Situação-problema: a tabela que incha sem crescer

> **A cena.** `assentos` tem 50 mil linhas e ocupa 9 GB. As consultas pioram a cada hora.

**O que acontece.** No MVCC, cada `UPDATE` cria uma versão nova da linha (capítulo 10). As antigas só podem ser removidas quando nenhuma transação precisa mais delas. E há uma transação aberta desde ontem: alguém deu `BEGIN` em um terminal e foi para casa.

**A teoria.** Aquela transação tem direito à fotografia de ontem. Enquanto ela viver, o banco guarda *todas* as versões criadas desde então, de todas as tabelas. As leituras percorrem páginas cheias de linhas mortas.

**A solução.** Encerrar a transação esquecida e deixar a limpeza (`VACUUM`, no PostgreSQL) trabalhar. Para prevenir: limite de tempo para transações ociosas e um alarme para "transação aberta há mais de 10 minutos".

**O que custa.** Relatórios longos deixam de caber no banco principal. Eles têm lugar melhor (capítulo 36).

## Resumo

- O banco trabalha em páginas; custo é, aproximadamente, páginas tocadas.
- O que importa é os dados *ativos* caberem na memória.
- Árvore B: centenas de filhas por página, 3 ou 4 níveis para milhões de linhas.
- Em índice composto, igualdade primeiro, intervalo depois. Um prefixo serve; um sufixo, não.
- Índice de cobertura evita visitar a tabela.
- Função sobre a coluna e curinga no início anulam o índice.
- Crie índices sem bloquear. Vigie transações abertas.

## Para praticar

1. A consulta mais frequente é `WHERE feira_id = ? AND status = 'pendente' ORDER BY criado_em`. Que índice você criaria?
2. Uma tabela tem índices em `(a)`, `(a, b)`, `(b)` e `(a, b, c)`. Quais podem ser removidos?
3. O banco tem 500 GB de dados e 64 GB de memória, e responde bem. Um colega diz que é impossível. Explique.

<details>
<summary>Respostas comentadas</summary>

1. `(feira_id, status, criado_em)`: duas igualdades e depois a ordenação. Se só interessam pendentes, um parcial em `(feira_id, criado_em) WHERE status = 'pendente'` é ainda menor.
2. `(a)` e `(a, b)`, prefixos de `(a, b, c)`. O `(b)` fica: não é prefixo de nenhum. Antes de remover, confirme que `(a)` não garante um `UNIQUE`.
3. O que conta são os dados ativos. Se 95% dos acessos são aos pedidos das últimas semanas e aos níveis altos dos índices, isso pode ocupar 30 GB e viver na memória.

</details>

## O problema que fica

Criamos os índices, mas quem decide usá-los é o banco, e ele às vezes escolhe outro caminho. Como ele decide? E o que faz quando a consulta junta quatro tabelas?

**Fontes:** *Database Systems: The Complete Book*, caps. 11 (hierarquia de memória, modelo de custo por E/S), 13 (árvores B, hash, índices secundários e invertidos) e 14 (bitmap e multidimensionais); *Banco de Dados* (e-Tec), aula 8. Tempos de acesso são ordens de grandeza conhecidas; LSM, índices parciais, construção sem bloqueio e limpeza de versões são complemento.

---
[← 11. Concorrência por dentro](11-concorrencia-por-dentro.md) · [Sumário](SUMARIO.md) · Próximo: [13. Plano de consulta →](13-plano-de-consulta.md)
