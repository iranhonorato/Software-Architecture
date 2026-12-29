# 10. Transações: tudo ou nada

> **Vem do capítulo 7:** tabelas e restrições. **Do capítulo 9:** SQL e a pergunta sobre a luz que acaba no meio do pedido.
> **Ao final você saberá:** o que significa ACID, como o banco decide quem vem primeiro, como vender um assento disputado por 500 pessoas uma única vez e por que isolamento custa desempenho.

## O pedido pela metade

Criar um pedido são três gravações. Se o servidor cai no meio, o estoque pode baixar sem que exista pedido, ou o contrário. Precisamos dizer ao banco: *estas gravações são uma coisa só*. Isso é uma **transação**:

```sql
BEGIN;
INSERT INTO pedidos ...;
INSERT INTO itens_do_pedido ...;
UPDATE produtos SET estoque = estoque - 1 WHERE id = 7;
COMMIT;   -- vale tudo. Um ROLLBACK aqui desfaria tudo
```

Vendo acontecer:

```python
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE produtos (id INTEGER PRIMARY KEY, estoque INTEGER CHECK (estoque >= 0));
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, produto_id INTEGER, quantidade INTEGER);
    INSERT INTO produtos VALUES (7, 1);
""")


def comprar(quantidade):
    try:
        with banco:  # abre a transação; confirma no fim ou desfaz se houver erro
            banco.execute("INSERT INTO pedidos (produto_id, quantidade) VALUES (7, ?)", (quantidade,))
            banco.execute("UPDATE produtos SET estoque = estoque - ? WHERE id = 7", (quantidade,))
        return "confirmado"
    except sqlite3.IntegrityError:
        return "desfeito"


def situacao():
    pedidos = banco.execute("SELECT COUNT(*) FROM pedidos").fetchone()[0]
    estoque = banco.execute("SELECT estoque FROM produtos").fetchone()[0]
    return f"pedidos={pedidos} estoque={estoque}"


print("Comprar 5:", comprar(5), "|", situacao())
print("Comprar 1:", comprar(1), "|", situacao())
```

Saída:

```text
Comprar 5: desfeito | pedidos=0 estoque=1
Comprar 1: confirmado | pedidos=1 estoque=0
```

Na primeira compra o pedido *chegou a ser inserido*. O estoque ficaria negativo, a restrição `CHECK` barrou, e a transação desfez também a inserção. Não sobrou pedido fantasma.

## ACID

Quatro garantias, com a letra que as nomeia:

| Letra | Garantia | Na Feirinha |
|---|---|---|
| **A** – Atomicidade | Tudo ou nada | Não existe pedido sem baixa de estoque |
| **C** – Consistência | As regras do banco nunca são violadas | Estoque nunca fica negativo |
| **I** – Isolamento | Transações simultâneas não se atrapalham | Ninguém vê um pedido pela metade |
| **D** – Durabilidade | Confirmado é confirmado | Faltou luz após o `COMMIT`? O pedido está lá |

> **Cuidado com a palavra "consistência".** Aqui, no C de ACID, ela significa "as regras declaradas são respeitadas". No capítulo 34 ela terá *outro* sentido: "todas as cópias mostram o mesmo valor". São ideias diferentes com o mesmo nome.

### Como a durabilidade funciona

Gravar nos lugares definitivos do disco é lento, porque eles estão espalhados. O banco então anota primeiro a mudança, em sequência, num arquivo chamado **log de transações** (*write-ahead log*, WAL). Só depois disso confirma. Se a energia cair, ao religar ele relê o log e refaz o que faltou.

É como o garçom que anota tudo na comanda antes de ir à cozinha. O capítulo 14 mostra o mecanismo por dentro, e no 32 esse mesmo log será a peça central da resiliência.

## O último queijo

Beto e Carla clicam em "Comprar" no mesmo instante. Resta 1 queijo. O código do capítulo 6 lê, decide e grava:

```text
Tempo   Beto                      Carla
  1     lê estoque = 1
  2                               lê estoque = 1
  3     1 >= 1, pode comprar
  4                               1 >= 1, pode comprar
  5     grava estoque = 0
  6                               grava estoque = 0
```

Dois pedidos, um queijo. Cada um, sozinho, está correto; o erro está no *entrelaçamento*. Chama-se **condição de corrida**, e este caso específico é a **atualização perdida**.

Colocar tudo dentro de `BEGIN` e `COMMIT` resolve? **Nem sempre.** No nível de isolamento padrão de muitos bancos, os dois ainda podem ler 1. Há três remédios.

### Remédio 1: decidir e gravar no mesmo comando

```python
import sqlite3

banco = sqlite3.connect(":memory:", autocommit=True)
banco.execute("CREATE TABLE produtos (id INTEGER PRIMARY KEY, estoque INTEGER)")


def repor():
    banco.execute("INSERT OR REPLACE INTO produtos VALUES (7, 1)")


def ler():
    return banco.execute("SELECT estoque FROM produtos WHERE id = 7").fetchone()[0]


# Errado: os dois leem antes de qualquer um gravar
repor()
visto_por_beto, visto_por_carla = ler(), ler()
vendas = 0
for visto in (visto_por_beto, visto_por_carla):
    if visto >= 1:
        banco.execute("UPDATE produtos SET estoque = ? WHERE id = 7", (visto - 1,))
        vendas += 1
print("Ler e depois gravar: vendas =", vendas)

# Certo: a condição viaja junto com a gravação
repor()
vendas = 0
for _ in ("beto", "carla"):
    resultado = banco.execute(
        "UPDATE produtos SET estoque = estoque - 1 WHERE id = 7 AND estoque >= 1"
    )
    vendas += resultado.rowcount  # 1 se alterou a linha, 0 se não havia estoque
print("Condição no UPDATE:  vendas =", vendas)
```

Saída:

```text
Ler e depois gravar: vendas = 2
Condição no UPDATE:  vendas = 1
```

O banco executa um `UPDATE` por vez sobre a mesma linha. Quem chega depois encontra estoque 0 e altera zero linhas. É o remédio mais simples; prefira-o quando a regra couber em um comando.

### Remédio 2: trava (bloqueio pessimista)

```sql
BEGIN;
SELECT estoque FROM produtos WHERE id = 7 FOR UPDATE;  -- "esta linha é minha até eu terminar"
-- decisões mais complexas aqui
UPDATE produtos SET estoque = ... WHERE id = 7;
COMMIT;
```

Carla *espera* Beto terminar. É seguro, mas quem espera não faz mais nada. E surge um risco novo: Beto trava o queijo e quer o mel, enquanto Carla trava o mel e quer o queijo. Ninguém avança. É o ***deadlock***. O banco detecta e cancela um dos dois; a prevenção é todos travarem sempre na mesma ordem, por exemplo por `id` crescente. (Como ele detecta e quem escolhe? Capítulo 11.)

### Remédio 3: versão (bloqueio otimista)

Cada linha tem um número de versão. Ninguém trava; na gravação, confere-se se nada mudou:

```sql
UPDATE produtos SET descricao = '...', versao = 6
WHERE id = 7 AND versao = 5;   -- 0 linhas? Alguém mudou antes: releia e refaça
```

É "otimista" porque aposta que conflitos são raros.

| Remédio | Quando usar | Custo |
|---|---|---|
| Condição no comando | Regra simples: contador, estoque | Só serve se couber em um comando |
| Trava | Disputa frequente, regra complexa | Fila de espera, risco de *deadlock* |
| Versão | Disputa rara: editar um cadastro | Refazer o trabalho quando há conflito |

## Situação-problema: 500 pessoas, um assento

> **A cena.** Venda do Festival, 10h00. Quinhentas requisições para o assento A12 chegam praticamente juntas. Como o banco sabe qual atender primeiro? Como garantir uma única venda?

### Para o banco, nada é simultâneo

O banco executa muitas transações em paralelo, mas para alterar uma linha é preciso obter a **trava daquela linha**, e só uma transação a tem por vez. Internamente, obter a trava é uma operação indivisível do processador: dois núcleos podem tentar no mesmo nanossegundo, e o hardware garante que um só consegue. As outras transações dormem em uma fila de espera.

```text
             trava da linha A12
T1 (Carla) ──[ UPDATE ... COMMIT ]
T2 (Beto)  ──── espera ──────────[ reavalia o WHERE: 0 linhas ]
T3 (Davi)  ──── espera ─────────────────────────────[ 0 linhas ]
...
T500       ──── espera ...
Outros assentos (B7, C3...) seguem em paralelo: a trava é por linha
```

Então, **quem ganha?** Quem obteve a trava primeiro. Não é necessariamente quem clicou primeiro (capítulo 4), nem há promessa de que a fila seja estritamente por ordem de chegada. O banco garante *exatamente um vencedor*, não *o vencedor mais justo*. São requisitos diferentes. Se justiça importa, ela precisa ser construída antes do banco, com uma sala de espera (capítulos 43 e 51).

O passo que evita a venda dupla é o **reavaliar**. Quando T2 acorda, não usa o que tinha visto: o banco reexamina a condição na versão *atual* da linha. (É assim no nível *read committed* do PostgreSQL. Em níveis mais rígidos, T2 recebe um erro e precisa recomeçar. Nos dois casos, não há segunda venda.)

### Vendo acontecer

Este programa simula 500 compradores atendidos por um servidor com 20 threads, cada uma com sua conexão ao banco. Na primeira rodada forçamos o pior caso do "ler e depois gravar": todos olham antes de qualquer um gravar.

```python
import sqlite3
import tempfile
import threading
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path

arquivo = str(Path(tempfile.mkdtemp()) / "festival.db")
local = threading.local()


def banco():
    """Cada thread do servidor tem a própria conexão."""
    if not hasattr(local, "conexao"):
        local.conexao = sqlite3.connect(arquivo, timeout=30, autocommit=True)
        local.conexao.execute("PRAGMA synchronous = OFF")  # só para o teste ser rápido
    return local.conexao


def abrir_vendas():
    banco().execute("DROP TABLE IF EXISTS assentos")
    banco().execute("CREATE TABLE assentos (id TEXT PRIMARY KEY, dono TEXT)")
    banco().execute("INSERT INTO assentos VALUES ('A12', NULL)")


def ver_se_esta_livre(pessoa):
    return banco().execute("SELECT dono FROM assentos WHERE id = 'A12'").fetchall() == [(None,)]


def gravar_sem_condicao(pessoa):
    banco().execute("UPDATE assentos SET dono = ? WHERE id = 'A12'", (pessoa,))
    return True


def gravar_com_condicao(pessoa):
    resultado = banco().execute(
        "UPDATE assentos SET dono = ? WHERE id = 'A12' AND dono IS NULL", (pessoa,)
    )
    return resultado.rowcount == 1


pessoas = [f"pessoa-{n}" for n in range(500)]
with ThreadPoolExecutor(max_workers=20) as servidor:
    abrir_vendas()
    viram_livre = [p for p, livre in zip(pessoas, servidor.map(ver_se_esta_livre, pessoas)) if livre]
    print("Ler e depois gravar: ", sum(servidor.map(gravar_sem_condicao, viram_livre)), "acham que compraram")

    abrir_vendas()
    print("Condição na gravação:", sum(servidor.map(gravar_com_condicao, pessoas)), "comprou")
```

Saída:

```text
Ler e depois gravar:  500 acham que compraram
Condição na gravação: 1 comprou
```

Rode várias vezes: *quem* ganha muda, *quantos* ganham, não. (O SQLite trava o arquivo inteiro, não a linha. O princípio é o mesmo, com menos paralelismo.)

### Mas a compra tem pagamento no meio

Pagar leva minutos, e não se segura uma trava por minutos. A saída é transformar a posse em **dado**: uma *reserva com prazo*. São duas transações curtas, com o pagamento entre elas, fora de qualquer transação.

```sql
-- 1. Reservar (milissegundos). 1 linha alterada = conseguiu; 0 = outro chegou antes
UPDATE assentos
SET status = 'reservado', reservado_por = :cliente,
    reservado_ate = now() + interval '10 minutes'
WHERE id = 'A12'
  AND (status = 'livre' OR (status = 'reservado' AND reservado_ate < now()));

-- 2. O cliente paga. Nenhuma transação aberta.

-- 3. Confirmar (milissegundos), na mesma transação que registra a venda
UPDATE assentos SET status = 'vendido'
WHERE id = 'A12' AND status = 'reservado' AND reservado_por = :cliente;
INSERT INTO vendas (assento_id, cliente_id) VALUES ('A12', :cliente);
```

Quatro escolhas nesse código:

- **A reserva vencida se libera sozinha**, pela condição do passo 1. Um processo de limpeza é conveniência, não garantia.
- **`now()` é o relógio do banco**, um só, e não o de cada servidor.
- **O passo 3 confere o dono.** Se o prazo venceu e outra pessoa reservou, altera 0 linhas. Aí a transação deve ser desfeita e o dinheiro, devolvido (capítulo 47).
- **`vendas.assento_id` é `UNIQUE`**, a rede de proteção do capítulo 7.

### Variações que mudam a resposta

**"Quero quatro lugares juntos."** É tudo ou nada: reserve os quatro em uma transação e desfaça se vier menos de quatro. Trave sempre na mesma ordem (`SELECT ... WHERE id IN (...) ORDER BY id FOR UPDATE`), ou dois grupos com lugares em comum entram em *deadlock*.

**"Qualquer lugar da pista serve."** Se todos pedirem "o primeiro livre", os 500 formam fila atrás do mesmo assento sem necessidade. Vários bancos permitem pular linhas travadas, e cada transação pega uma diferente:

```sql
SELECT id FROM assentos WHERE setor = 'pista' AND status = 'livre'
LIMIT 1 FOR UPDATE SKIP LOCKED;
```

**"No máximo 4 ingressos por CPF."** Beto tem 3 e abre duas abas. Cada aba conta 3, conclui que pode comprar mais 1 e grava em *linhas diferentes*. Fica com 5. Nenhuma trava de assento percebe, porque as duas transações não tocaram a mesma linha. É a **distorção de escrita** (*write skew*): cada transação está certa sozinha, e juntas violam a regra. Solução: criar um ponto de encontro. Trave a linha *do cliente* antes de contar, mantenha nela um contador com `CHECK (ingressos <= 4)`, ou use o nível *serializable*.

> **O princípio por trás de tudo.** Para proteger uma regra, todas as transações que podem violá-la precisam disputar **a mesma coisa**: a mesma linha, a mesma restrição ou o mesmo contador. Se cada uma mexe em algo diferente, ninguém percebe o conflito.

### E se a conexão cair durante o `COMMIT`?

O programa enviou `COMMIT` e a conexão caiu. Gravou ou não? *Não dá para saber* pela falta de resposta. O banco está coerente de um jeito ou de outro (tudo ou nada); quem está em dúvida é o programa. Não refaça às cegas: reconecte e *pergunte* ("existe venda do A12 para este cliente?").

## Ler enquanto alguém grava

Se as 500 pessoas também estão olhando o mapa, elas esperam a trava? Na maioria dos bancos modernos, não. Eles usam **MVCC** (controle de concorrência por múltiplas versões): ao alterar uma linha, o banco cria uma versão nova e mantém a antiga enquanto alguém puder precisar dela. Quem lê vê a última versão *confirmada*. Leitores não travam escritores, nem o contrário.

O custo: a leitura pode estar prestes a ficar velha (daí o perigo de "ler e depois gravar"), e as versões antigas ocupam espaço até serem limpas (o capítulo 12 conta o que acontece quando não são).

## Níveis de isolamento

Isolamento perfeito seria como se as transações rodassem uma de cada vez. Os bancos oferecem níveis, do mais frouxo ao mais rígido:

- **Read committed:** você só vê dados confirmados, mas duas leituras na mesma transação podem dar valores diferentes. É o padrão do PostgreSQL.
- **Repeatable read:** o que você leu continua igual até o fim da transação.
- **Serializable:** o resultado equivale a alguma execução em fila. O banco pode cancelar transações para garantir isso, e seu código precisa tentar de novo.

Quanto mais rígido, mais espera ou cancelamentos. Os detalhes variam entre produtos, portanto consulte a documentação do seu. O capítulo 11 traz a tabela completa do que cada nível deixa passar.

## Transação curta

Uma transação segura recursos enquanto está aberta. O erro típico é fazer algo lento lá dentro:

```py
with banco:                                   # NÃO faça isto
    baixar_estoque()
    cobrar_cartao()      # chamada pela internet: 3 segundos com a linha travada
    gravar_pedido()
```

Durante 3 segundos ninguém mais compra queijo. E há um problema mais fundo: se a gravação falhar depois da cobrança, o `ROLLBACK` desfaz o banco, mas **não desfaz a cobrança**, que ocorreu em outro sistema. Transação só protege o que está dentro do mesmo banco. Essa limitação volta no capítulo 46 e só se resolve no 47.

## Como testar

Defeito de concorrência não aparece com um usuário só. Há duas técnicas, e este capítulo já usou as duas:

- **Forçar a ordem ruim.** Faça as duas transações *lerem* antes que qualquer uma grave. O defeito aparece sempre, e não "às vezes".
- **Soltar a multidão e conferir uma invariante.** Quinhentas tentativas e, no fim, *exatamente uma* venda. Não importa quem ganhou.

E para a atomicidade: provoque uma falha entre cada par de comandos e confira que nada mudou. É o teste da queda, automatizado.

## Resumo

- Transação agrupa gravações: tudo ou nada.
- ACID: atomicidade, consistência, isolamento, durabilidade.
- "Ler, decidir, gravar" é perigoso com acesso simultâneo.
- Três remédios: condição no comando, trava, versão.
- O banco cria a ordem com travas por linha: garante um único vencedor, não o mais justo.
- Processo longo não segura trava: vira reserva com prazo, em transações curtas.
- Para proteger uma regra, todos os que podem violá-la têm de disputar a mesma coisa.
- Transações devem ser curtas e não alcançam sistemas externos.

## Para praticar

1. Cada produto tem um contador de visualizações. O código lê, soma 1 e grava. Qual é o defeito e a correção?
2. Dois administradores abrem a tela do mesmo produto. Um altera a descrição, o outro o preço, cada um salvando a tela inteira. O que ocorre? Qual remédio usar?
3. A regra é "sempre deve haver ao menos um produtor de plantão". Dois estão de plantão e ambos pedem folga no mesmo instante. O código conta os plantonistas antes de liberar. O que pode ocorrer?

<details>
<summary>Respostas comentadas</summary>

1. Atualização perdida: visitas simultâneas contam como uma. Correção: `UPDATE produtos SET visitas = visitas + 1 WHERE id = ?`.
2. Quem salva por último apaga a mudança do outro sem perceber. Versão (bloqueio otimista): o segundo recebe "este produto foi alterado, revise". Trava seria ruim, porque alguém pode abrir a tela e sair para o almoço.
3. Distorção de escrita. Cada um vê 2 plantonistas, conclui que pode sair e altera *a própria* linha. Sobram zero. É preciso um ponto em comum: travar uma linha que represente a escala daquele dia, ou usar *serializable*.

</details>

## O problema que fica

Usamos travas, versões e níveis de isolamento como caixas-pretas. Mas como o banco *sabe* que uma execução misturada deu certo? Por que às vezes ele cancela a sua transação sem que você tenha errado? E o que escolher quando a regra envolve linhas que ainda não existem?

**Fontes:** *The Hard Parts*, cap. 9 (ACID em detalhe); *Fundamentals*, cap. 9. *System Design Interview*, cap. 4 (condição de corrida). *Database Systems: The Complete Book*, cap. 8 (transações e isolamento em SQL); *Banco de Dados* (e-Tec), aula 9. MVCC, distorção de escrita e reserva com prazo são complemento.

---
[← 9. SQL na prática](09-sql-na-pratica.md) · [Sumário](SUMARIO.md) · Próximo: [11. Concorrência por dentro →](11-concorrencia-por-dentro.md)
