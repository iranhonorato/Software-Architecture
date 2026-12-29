# 35. Escolhendo o tipo de banco

> **Vem dos capítulos 7, 33 e 34:** modelo relacional, partição e consistência ajustável.
> **Ao final você saberá:** o que cada família de banco faz bem, o que ela cobra em troca e quando *não* trocar.

## Por que existem outros

O relacional é flexível: você modela os dados e depois faz qualquer pergunta. O preço aparece em escala, porque junções e transações são difíceis de espalhar por várias máquinas (capítulo 33).

Os bancos chamados **NoSQL** fazem a aposta contrária. Em geral abrem mão de parte da flexibilidade, das junções ou das garantias, para se espalhar com facilidade ou tratar muito bem um formato específico.

A inversão mental é esta:

> **Relacional:** modele os *dados*, pergunte depois.
> **NoSQL:** descubra as *perguntas*, modele para elas.

## O agregado

Um pedido no relacional mora em várias tabelas. Mas a aplicação quase sempre o quer *inteiro*. Um **agregado** é esse conjunto, tratado como unidade:

```json
{
  "id": 512,
  "cliente": {"id": 42, "nome": "Beto"},
  "itens": [
    {"produto": "Queijo da Serra", "quantidade": 1, "preco_centavos": 4500},
    {"produto": "Mel", "quantidade": 2, "preco_centavos": 3000}
  ]
}
```

Uma leitura traz tudo, e o agregado cabe inteiro em um shard. O custo aparece na pergunta *atravessada*: "quanto mel vendemos no mês?" obriga a abrir todos os pedidos. E o nome do Beto está copiado em cada um.

## As famílias

### Chave-valor
**Como é:** um dicionário gigante. Dada a chave, devolve o valor. *(Redis, DynamoDB, Memcached)*
**Bom para:** sessões, cache, preferências.
**Não serve para:** perguntar pelo *conteúdo*. "Quais sessões são de Manaus?" não tem resposta eficiente.

### Documentos
**Como é:** guarda agregados como JSON e consegue consultar e indexar campos internos. *(MongoDB, Couchbase)*
**Bom para:** catálogos em que cada item tem campos diferentes. Queijo tem maturação; mel tem florada.
**Cuidado:** "sem esquema" é ilusão. O esquema continua existindo, só que espalhado no código, que precisa lidar com documentos de todas as épocas.

### Família de colunas
**Como é:** linhas agrupadas por chave de partição, cada uma com suas próprias colunas. *(Cassandra, ScyllaDB, HBase)*
**Bom para:** volume enorme de escritas: histórico de eventos, mensagens, medições.
**Cuidado:** é preciso saber as consultas de antemão; uma pergunta nova pode exigir uma tabela nova. É o caso típico do N, W e R ajustáveis.

### Grafos
**Como é:** nós e ligações, ambos com propriedades. *(Neo4j)*
**Bom para:** perguntas sobre *caminhos*: "quem comprou de produtores que meus amigos seguem?"
**Cuidado:** é difícil de particionar, porque qualquer corte atravessa ligações.

### Séries temporais
**Como é:** otimizado para "valor X no instante T", quase sempre só acrescentando. *(InfluxDB, TimescaleDB)*
**Bom para:** métricas, sensores.
**Cuidado:** alterar o passado é caro ou limitado.

### NewSQL
**Como é:** SQL e ACID com distribuição automática. *(CockroachDB, Spanner)*
**Bom para:** quem precisa de transações *e* escala horizontal.
**Cuidado:** não revoga o CAP. Cada transação coordena máquinas, e isso custa latência.

### Busca textual
**Como é:** um índice de palavras para textos. *(Elasticsearch, OpenSearch)*
**Bom para:** "queijo curado" encontrar "queijos com cura longa", com ordenação por relevância.
**Cuidado:** use como *cópia de consulta*, alimentada pelo banco principal, e não como fonte da verdade.

### Colunar analítico
**Como é:** relacional por fora; por dentro, guarda cada coluna separada. *(ClickHouse, BigQuery, DuckDB)*
**Bom para:** somar milhões de linhas em segundos.
**Cuidado:** ruim para gravar ou alterar linha a linha. É o assunto do próximo capítulo.

### Por que cada um é bom no que é

Boa parte das diferenças está na estrutura interna que vimos no capítulo 12:

| Estrutura | Favorece | Quem costuma usar |
|---|---|---|
| Árvore B | Ler e alterar linhas, intervalos | Relacionais e muitos de documentos |
| LSM | Gravar muito, em sequência | Família de colunas, vários chave-valor e NewSQL |
| Tabela em memória | Velocidade, com durabilidade opcional | Redis, Memcached |
| Índice invertido | Achar por palavra | Busca textual |
| Colunas separadas | Resumir muitas linhas | Analíticos |

Quando um fornecedor prometer "rápido em tudo", pergunte qual é a estrutura e o que ela torna caro.

## Situação-problema: "vamos reservar os assentos no Redis"

> **A cena.** Com medo de o relacional não aguentar as 500 pessoas por assento, a equipe propõe reservar em um banco chave-valor em memória, que tem um comando perfeito para isso.

```text
SET assento:A12 beto NX EX 600
     NX = só grava se não existir      EX 600 = some sozinho em 10 minutos
```

**O que acontece.** O comando é indivisível, e só um consegue. É rapidíssimo, e a multidão é barrada longe do relacional. Funciona, até o nó principal do Redis cair *antes de replicar*. A réplica promovida não conhece a reserva do Beto e aceita a da Carla. É a situação do capítulo 32, em outro banco.

**A teoria.** Pergunte a qualquer banco duas coisas: **qual é a unidade que ele altera de forma indivisível** e **o que sobrevive a uma queda**.

| Família | Indivisível, em geral | Atenção |
|---|---|---|
| Relacional | Várias linhas e tabelas | Dentro de um banco |
| Documentos | Um documento (vários, em alguns produtos) | Reservas em documentos separados não são "tudo ou nada" por padrão |
| Chave-valor | Um comando sobre uma chave | Durabilidade depende da configuração |
| Família de colunas | Uma linha ou partição | Condição na gravação existe, e custa várias idas à rede |
| Busca textual | Um documento | Não serve de árbitro |

**A solução.** Combinar papéis: o Redis é a **peneira** e o relacional é o **juiz**. A peneira recusa 499 pessoas em microssegundos. Quem passa é registrado no relacional, com o `UPDATE` condicional e o `UNIQUE`. Se a peneira falhar e deixar passar duas, o juiz recusa a segunda. Um erro da peneira custa uma tentativa frustrada; nunca, dois donos.

Antes, porém, meça. Depois do capítulo 28 sabemos que uma reserva curta permite centenas de tentativas por segundo *na mesma linha* e muito mais em linhas distintas. Talvez a peneira nem seja necessária.

## Um roteiro de decisão

```text
Cabe em um relacional bem indexado, com cache e réplicas?
├── Sim ──> Use o relacional. Pare aqui.
└── Não. Qual é a pergunta dominante?
    ├── "Dê-me o valor desta chave"            ──> chave-valor
    ├── "Dê-me este objeto, com formato variável" ──> documentos
    ├── "Grave milhões por minuto"             ──> família de colunas
    ├── "Como estas coisas se ligam?"          ──> grafo
    ├── "Como isto variou no tempo?"           ──> séries temporais
    ├── "Ache textos parecidos com isto"       ──> busca textual
    ├── "Resuma milhões de linhas"            ──> colunar analítico (cap. 36)
    └── "Transações, mas não cabe em um nó"    ──> NewSQL
```

O primeiro ramo resolve a maioria dos casos. Além disso, as fronteiras estão borradas: o PostgreSQL, por exemplo, guarda e indexa JSON, faz busca textual e tem extensões para séries temporais. Um banco bem conhecido fazendo 80% de uma tarefa costuma vencer um especialista desconhecido.

## Persistência poliglota

Usar vários tipos no mesmo sistema tem nome: **persistência poliglota**. Na Feirinha:

| Dado | Banco | Porquê |
|---|---|---|
| Pedidos, estoque, pagamentos | Relacional | Transações |
| Sessões, cache | Chave-valor | Velocidade, perda tolerável |
| Busca de produtos | Busca textual | Relevância |

Cada linha acrescenta mais do que parece: outro sistema para instalar, atualizar, vigiar, proteger, *fazer backup* e aprender. E acrescenta sincronização: quando o produto muda no relacional, a busca precisa saber.

Um erro frequente nesse ponto é a **escrita dupla**:

```py
banco.salvar(produto)
busca.indexar(produto)   # e se o programa cair entre as duas linhas?
```

É o mesmo problema do cache no capítulo 31 e da cobrança no capítulo 10: duas gravações em sistemas diferentes, sem transação comum. A solução boa vem no capítulo 46.

> **Crescer não é dividir.** Um banco especializado não exige um serviço próprio. Um *módulo* pode ser dono do índice de busca, com a mesma porta de sempre (capítulo 17). O critério para separar programas é outro, e vem no capítulo 44.

## Resumo

- Relacional: modele os dados, pergunte depois. NoSQL: comece pelas perguntas.
- Agregados facilitam ler e distribuir um objeto; dificultam perguntas atravessadas.
- Cada família é ótima em um formato e ruim fora dele.
- Comece pelo relacional; acrescente outro banco com um motivo medido.
- Pergunte a cada banco o que ele altera de forma indivisível e o que sobrevive a uma queda.
- Memória rápida pode ser peneira; a decisão final fica com o banco durável.
- Cada banco a mais é operação a mais e sincronização a mais.

## Para praticar

1. "Vamos de documentos porque o esquema ainda está mudando muito." O argumento é bom?
2. Que banco você usaria para registrar a temperatura dos caminhões refrigerados a cada 10 segundos?

<details>
<summary>Respostas comentadas</summary>

1. Em parte. No começo há menos migrações, mas o código terá de lidar com todos os formatos já gravados. E mudar *as perguntas* é mais difícil em documentos, justamente quando ainda não se sabe quais serão. O relacional costuma ser melhor para explorar.
2. Séries temporais é o encaixe natural. Mas faça a conta: 100 caminhões são 10 gravações por segundo. Um relacional dá conta sem esforço.

</details>

## O problema que fica

Todos esses bancos servem à operação: vender, entregar, buscar. Mas a Ana tem outro tipo de pergunta: "quanto mel vendemos por região, mês a mês, nos últimos três anos?" Já vimos que uma pergunta assim, feita na hora errada, derruba a loja. Onde ela deve morar?

**Fontes:** *The Hard Parts*, cap. 6 (famílias e agregados); *System Design Interview*, caps. 1 e 6. Busca textual, estruturas internas por família e o roteiro são complemento.

---
[← 34. Consistência](34-consistencia.md) · [Sumário](SUMARIO.md) · Próximo: [36. Dados analíticos →](36-dados-analiticos.md)
