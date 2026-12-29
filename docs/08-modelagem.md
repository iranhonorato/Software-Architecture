# 8. Modelagem: descobrir as tabelas certas

> **Vem do capítulo 7:** tabelas, chaves, restrições e a regra "cada fato em um lugar só".
> **Ao final você saberá:** transformar uma conversa em entidades e relacionamentos, traduzi-los em tabelas, usar dependências funcionais para provar que uma tabela está mal dividida e decidir quando repetir dados de propósito.

## De onde vieram aquelas tabelas?

No capítulo 7 as tabelas `clientes`, `produtos`, `pedidos` e `itens_do_pedido` apareceram prontas. Alguém precisou descobri-las. O trabalho tem três etapas, e cada uma responde a uma pergunta diferente:

| Modelo | Pergunta | Quem entende |
|---|---|---|
| **Conceitual** | Do que o negócio fala? | A Ana |
| **Lógico** | Que tabelas, colunas e chaves? | Quem programa |
| **Físico** | Que tipos, índices e arquivos? | Quem cuida do banco |

Pular a primeira é tentador e caro: um erro de entendimento custa uma conversa no papel e uma migração depois que há dados.

## Entidades e relacionamentos

A Ana descreve o Festival: "*Cada **edição** do Festival tem vários **shows**. Um **show** acontece em um **palco**, e o palco tem **assentos** numerados. Um **cliente** compra **ingressos**. Cada show tem um ou mais **artistas**, e um artista pode tocar em vários shows.*"

- **Entidade:** coisa sobre a qual guardamos fatos e que se distingue das demais. Costuma ser um substantivo: show, palco, cliente.
- **Atributo:** um fato sobre a entidade. Nome do palco, horário do show.
- **Relacionamento:** a ligação entre elas. Costuma ser um verbo: *acontece em*, *compra*, *toca em*.

Esse vocabulário é o **modelo entidade-relacionamento** (ER).

### Cardinalidade: quantos de cada lado?

É a pergunta que mais muda as tabelas. Faça-a sempre **nos dois sentidos**:

| Pergunta e resposta | Cardinalidade | Como vira tabela |
|---|---|---|
| Um palco recebe vários shows; um show ocorre em um palco | **1:N** | Chave estrangeira no lado N: `shows.palco_id` |
| Um show tem vários artistas; um artista toca em vários shows | **N:N** | Tabela nova: `apresentacoes (show_id, artista_id)` |
| Um produtor tem um contrato vigente; o contrato é de um produtor | **1:1** | Chave estrangeira com `UNIQUE` |

Pergunte também o **mínimo**. "Todo show tem palco?" Se sim, `palco_id` é `NOT NULL`. Se a programação é anunciada antes de definir o palco, a coluna precisa aceitar vazio.

```text
 PALCOS 1 ───< N SHOWS 1 ───< N APRESENTACOES N >─── 1 ARTISTAS
   1                1              (show, artista, cachê)
   │                │
   N                N
 ASSENTOS 1 ──< N INGRESSOS N >── 1 CLIENTES
```

Leia `<` como "vários". Duas observações:

- **O relacionamento N:N pode ter fatos próprios.** O cachê não é do artista (varia por show) nem do show (varia por artista). É *do encontro* dos dois. Foi assim que `itens_do_pedido` ganhou `quantidade`.
- **Ingresso liga assento e show.** O assento A12 existe uma vez no palco e é vendido uma vez *por show*. A regra "não vender duas vezes" é, portanto, `UNIQUE (show_id, assento_id)`. No capítulo 7 usamos `assento_id UNIQUE` porque havia um show só. Achar a unicidade correta é achar a regra do negócio.

### Entidades que dependem de outra

"A12" não identifica nada sozinho: há um A12 em cada palco. Assento é uma **entidade fraca**, que precisa da chave de outra para se identificar: `PRIMARY KEY (palco_id, fila, numero)`.

### Tipos de uma mesma coisa

Produtores podem ser pessoa física (CPF) ou cooperativa (CNPJ, número de cooperados). É uma **generalização**, e há três traduções:

| Opção | Ganho | Preço |
|---|---|---|
| Uma tabela, com colunas vazias conforme o tipo | Consultas simples | Muitos vazios; regras por tipo em `CHECK` |
| Uma tabela comum e uma por tipo, com a mesma chave | Cada fato no lugar certo | Junção para ver tudo |
| Uma tabela completa por tipo | Leitura direta de um tipo | "Todos os produtores" vira união; nada garante chave única entre as duas |

Poucas diferenças? A primeira. Muitas? A segunda. A terceira raramente compensa.

## Dependência funcional: a ferramenta para provar

"Cada fato em um lugar só" é uma boa intuição, mas às vezes duas pessoas discordam sobre o que é *um fato*. Existe um critério objetivo.

Dizemos que `A → B` (*A determina B*) quando duas linhas com o mesmo A têm **obrigatoriamente** o mesmo B. É uma **dependência funcional**. `cpf → nome` vale. `nome → cpf` não: há homônimos.

> Dependência é uma regra **do negócio**, não uma coincidência dos dados. Olhar a tabela só serve para *desmentir* uma dependência; quem a confirma é a Ana.

Esta é a planilha que o Festival usava, com uma linha por ingresso:

| show | assento | cliente | telefone | palco | capacidade |
|---|---|---|---|---|---|
| Sexta | A12 | Beto | 9999-1111 | Lago | 800 |
| Sexta | A13 | Carla | 9999-3333 | Lago | 800 |
| Sábado | A12 | Beto | 9999-1111 | Bosque | 300 |

As dependências: `show, assento → cliente`; `cliente → telefone`; `show → palco`; `palco → capacidade`. (Para simplificar, o nome identifica o cliente.)

### O que dá errado: anomalias

- **De atualização.** O Lago passa a ter 900 lugares. Quem altera uma linha e esquece a outra cria duas verdades.
- **De remoção.** Carla e Beto cancelam os ingressos de sexta. Ao apagar as linhas, some também a informação de que o show de sexta é no Lago.
- **De inserção.** Um palco novo, ainda sem ingressos vendidos, não tem onde ser registrado.

As três têm a mesma causa: a tabela fala de **mais de um assunto**.

### Deixar o computador conferir

O **fecho** de um conjunto de colunas é tudo o que ele determina, direta ou indiretamente. Se o fecho contém todas as colunas, o conjunto identifica a linha; se for mínimo, é uma **chave**. Com isso dá para achar os problemas mecanicamente:

```python
from itertools import combinations

COLUNAS = {"show", "assento", "cliente", "telefone", "palco", "capacidade"}
DEPENDENCIAS = [
    ({"show", "assento"}, {"cliente"}),
    ({"cliente"}, {"telefone"}),
    ({"show"}, {"palco"}),
    ({"palco"}, {"capacidade"}),
]


def fecho(partida):
    conhecidas = set(partida)
    mudou = True
    while mudou:
        mudou = False
        for esquerda, direita in DEPENDENCIAS:
            if esquerda <= conhecidas and not direita <= conhecidas:
                conhecidas |= direita
                mudou = True
    return conhecidas


def chaves():
    achadas = []
    for tamanho in range(1, len(COLUNAS) + 1):
        for grupo in map(set, combinations(sorted(COLUNAS), tamanho)):
            minimo = not any(chave <= grupo for chave in achadas)
            if minimo and fecho(grupo) == COLUNAS:
                achadas.append(grupo)
    return achadas


print("Fecho de show:", sorted(fecho({"show"})))
print("Chaves:", [sorted(c) for c in chaves()])
for esquerda, direita in DEPENDENCIAS:
    if fecho(esquerda) != COLUNAS:
        print("Assunto misturado:", sorted(esquerda), "->", sorted(direita))
```

Saída:

```text
Fecho de show: ['capacidade', 'palco', 'show']
Chaves: [['assento', 'show']]
Assunto misturado: ['cliente'] -> ['telefone']
Assunto misturado: ['show'] -> ['palco']
Assunto misturado: ['palco'] -> ['capacidade']
```

A chave é `(show, assento)`. As outras três dependências partem de algo que *não* identifica a linha: são assuntos hospedados na tabela errada.

## As formas normais

São degraus de qualidade. Cada um elimina um tipo de mistura:

| Forma | Exigência | Violação na Feirinha |
|---|---|---|
| **1FN** | Um valor por célula, sem listas nem colunas repetidas | `assentos = "A12, A13"` |
| **2FN** | Nada depende só de *parte* da chave | `palco` depende só de `show`, não de `(show, assento)` |
| **3FN** | Coluna comum não depende de outra coluna comum | `capacidade` depende de `palco`; `telefone`, de `cliente` |
| **BCNF** | *Toda* dependência parte de uma chave | Qualquer uma das anteriores |

A **BCNF** (forma normal de Boyce-Codd) é a mais simples de lembrar, porque é uma regra só: **quem determina tem de ser chave**. Um lembrete tradicional para a 3FN diz quase o mesmo: cada coluna depende da chave, da chave inteira e de nada além da chave.

Para corrigir, tire cada dependência problemática para uma tabela própria e deixe a referência:

```text
ingressos (show, assento, cliente)     chave: show + assento
clientes  (cliente, telefone)          chave: cliente
shows     (show, palco)                chave: show
palcos    (palco, capacidade)          chave: palco
```

Agora a capacidade do Lago está em *uma* linha, e um palco sem ingressos pode existir.

**Valores calculáveis** seguem a mesma lógica. O total do pedido é determinado pelos itens; guardá-lo cria a chance de discordarem. Só guarde se houver um motivo, como veremos adiante.

**Uma mistura que escapa da BCNF.** A tabela `(artista, instrumento, idioma)`, para um artista que toca viola e flauta e canta em português e guarani, exige quatro linhas, uma por combinação de dois fatos que nada têm a ver um com o outro. São duas listas independentes na mesma tabela, e a **4FN** manda separá-las em duas. Na prática, desconfie de tabelas com três chaves estrangeiras e pergunte: *os três se ligam juntos, ou são dois pares?*

## Situação-problema: a divisão que inventou vendas

> **A cena.** Animado com a normalização, alguém divide `vendas (cliente, show, vendedor)` em `(cliente, show)` e `(show, vendedor)`. Na primeira junção, o relatório de comissões aparece com vendas que nunca ocorreram.

**O que acontece.**

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE vendas (cliente TEXT, show TEXT, vendedor TEXT);
    INSERT INTO vendas VALUES ('Beto', 'Sexta', 'Davi'), ('Carla', 'Sexta', 'Eva');

    CREATE TABLE parte1 AS SELECT DISTINCT cliente, show FROM vendas;
    CREATE TABLE parte2 AS SELECT DISTINCT show, vendedor FROM vendas;
""")

originais = set(banco.execute("SELECT cliente, show, vendedor FROM vendas"))
juntadas = set(banco.execute("""
    SELECT p1.cliente, p1.show, p2.vendedor
    FROM parte1 p1 JOIN parte2 p2 ON p2.show = p1.show
"""))
print("Linhas originais:", len(originais), "| depois de dividir e juntar:", len(juntadas))
for linha in sorted(juntadas - originais):
    print("Inventada:", linha)
```

Saída:

```text
Linhas originais: 2 | depois de dividir e juntar: 4
Inventada: ('Beto', 'Sexta', 'Eva')
Inventada: ('Carla', 'Sexta', 'Davi')
```

**A teoria.** Dividir perdeu a informação de *quem vendeu para quem*. Curiosamente, "perder informação" aparece como linhas **a mais**: sem saber a ligação certa, a junção devolve todas as possíveis. Uma decomposição é **sem perda** quando a coluna comum às duas partes é chave de pelo menos uma delas. Aqui a coluna comum, `show`, não era chave de nenhuma.

**A solução.** Divida *seguindo uma dependência funcional*. Como `show → palco` vale, separar `(show, palco)` é seguro: `show` é chave da tabela nova. Como `show → vendedor` não vale, não havia o que separar.

**O que custa.** Exige escrever as dependências antes. São dez minutos com a Ana.

## Situação-problema: o e-mail que era chave

> **A cena.** `clientes` usa o e-mail como chave primária: é único e todo mundo tem. Dois anos depois, Carla troca de e-mail.

**O que acontece.** O e-mail dela está copiado em pedidos, ingressos, avaliações e cupons. Trocar exige atualizar tudo junto. Pior: o e-mail antigo aparece em links já enviados, em arquivos exportados e no sistema do contador.

**A teoria.** Uma **chave natural** vem do mundo (e-mail, CPF); uma **chave substituta** é inventada pelo sistema (`id`). O mundo muda, tem exceções e erra: e-mail troca, CPF é digitado errado, estrangeiros não têm CPF. E chave que é dado pessoal se espalha por todo o sistema, o que complica cumprir um pedido de exclusão.

**A solução.** Usar as duas, cada uma no seu papel:

```sql
CREATE TABLE clientes (
    id    INTEGER PRIMARY KEY,        -- identidade: nunca muda, não significa nada
    email TEXT NOT NULL UNIQUE        -- regra de negócio: não pode repetir, pode mudar
);
```

O erro oposto também é comum: criar o `id` e **esquecer o `UNIQUE`** da chave natural. A tabela passa a aceitar a Carla duas vezes, com ids diferentes.

**O que custa.** Uma coluna e um índice a mais, e junções para ver o e-mail. Em tabelas de ligação, como `apresentacoes`, a chave composta costuma bastar.

## Situação-problema: "mostre a nota fiscal de março"

> **A cena.** Beto mudou de endereço em maio. Em junho, pede a segunda via da nota de março, e ela sai com o endereço novo.

**O que acontece.** A nota é montada com uma junção até `clientes`, que só sabe o *agora*.

**A teoria.** Há dois fatos diferentes, "onde Beto mora" e "para onde aquele pedido foi". É o mesmo caso do preço em `itens_do_pedido` (capítulo 7). Em termos de dependência: `cliente → endereço` só vale *num dado instante*. Ao longo do tempo, o que vale é `cliente, data → endereço`.

**A solução.** Depende da pergunta:

- **O documento precisa ser fiel ao dia:** copie o valor para o pedido no momento da compra. É um fato do pedido.
- **O negócio precisa do histórico completo:** guarde versões com validade, `enderecos (cliente_id, valido_desde, endereco)`. O endereço em março é o de maior `valido_desde` até aquela data.

**O que custa.** Copiar ocupa espaço. Guardar versões torna toda consulta mais trabalhosa: agora é preciso dizer *quando*.

## Repetir de propósito

Normalizar otimiza a **escrita correta**. Às vezes a leitura pede outra coisa: a vitrine mostra a nota média de cada produto, e calculá-la a partir de milhões de avaliações a cada visita é desperdício. Guardar `nota_media` em `produtos` é **desnormalizar**.

É legítimo, com três condições:

1. **Há um original.** A média é cópia; as avaliações são a verdade. Dá para recalcular a qualquer momento.
2. **Está definido quem atualiza.** A mesma transação (capítulo 10) ou uma tarefa periódica.
3. **Houve medição.** Primeiro o modelo correto, depois um índice (capítulo 12) e só então a cópia.

```text
Decisão:  normalizar até a BCNF por padrão; desnormalizar caso a caso.
Porquê:   gravar errado corrompe para sempre; ler devagar se corrige depois.
Custo:    mais junções, e a obrigação de justificar cada cópia.
```

## Resumo

- Modele em três etapas: conceitual (com o negócio), lógico (tabelas), físico (índices e tipos).
- Pergunte a cardinalidade nos dois sentidos. N:N vira tabela, e ela pode ter fatos próprios.
- `A → B` é regra do negócio. Os dados podem desmenti-la, nunca prová-la.
- BCNF em uma frase: quem determina tem de ser chave.
- Divida seguindo uma dependência; senão, a junção inventa linhas.
- `id` para identidade, `UNIQUE` para a regra. Os dois.
- Se o fato muda com o tempo, decida se guarda o valor do dia ou o histórico.
- Desnormalize com original, responsável e medição.

## Para praticar

1. "Um produto pode estar em várias categorias." Que cardinalidade é essa e quais tabelas ela pede?
2. Em `entregas (pedido_id, entregador, placa_do_veiculo)`, cada entregador usa sempre o mesmo veículo. Qual é a dependência problemática? Que anomalia aparece quando um entregador novo é contratado?
3. Alguém olha a tabela de 50 clientes, vê que não há nomes repetidos e propõe `nome` como chave. Qual é o erro de raciocínio?

<details>
<summary>Respostas comentadas</summary>

1. N:N, porque uma categoria também tem vários produtos. São três tabelas: `produtos`, `categorias` e `produto_categoria (produto_id, categoria_id)`, com a chave formada pelas duas colunas.
2. `entregador → placa`, e entregador não é chave (viola a 3FN). O novo entregador e seu veículo não podem ser cadastrados antes da primeira entrega: anomalia de inserção. Separe `entregadores (id, nome, placa)`.
3. Tomou uma coincidência dos dados por regra do negócio. A dependência `nome → todo o resto` não foi confirmada por ninguém, e o segundo João Silva vai desmenti-la.

</details>

## O problema que fica

As tabelas estão certas e, justamente por isso, cada informação ficou espalhada em várias. A Ana quer saber: "quanto cada feira vendeu, inclusive as que não venderam nada?" Precisamos aprender a perguntar.

**Fontes:** *Database Systems: The Complete Book*, caps. 2 e 3 (ER, dependências funcionais, fecho, anomalias, BCNF, 3FN, 4FN); *Banco de Dados* (e-Tec), aulas 2 e 3 (cardinalidade, generalização, normalização); *SQL: Curso Prático*, caps. 2 e 3 (modelagem e formas normais). Chaves substitutas, histórico com validade e critérios para desnormalizar são complemento.

---
[← 7. Banco de dados](07-banco-de-dados.md) · [Sumário](SUMARIO.md) · Próximo: [9. SQL na prática →](09-sql-na-pratica.md)
