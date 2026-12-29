# 33. Particionamento: quando não cabe em uma máquina

> **Vem do capítulo 32:** réplicas multiplicam leituras, mas não escritas nem espaço.
> **Ao final você saberá:** quando particionar, como escolher a chave, o que é hashing consistente e como gerar identificadores sem um contador central.

## Antes de particionar

Particionar é caro e difícil de desfazer. Esgote antes o que já vimos, nesta ordem: índices e consultas melhores (caps. 12 e 13), cache (cap. 31), máquina maior (cap. 30), réplicas de leitura (cap. 32), arquivar dados antigos em outro lugar.

Só quando as **escritas** ou o **volume** excedem uma máquina razoável é que se justifica dividir.

## A ideia

**Particionar** (*sharding*) é dividir as linhas de uma tabela entre vários bancos. Cada pedaço é um **shard**, com a mesma estrutura e linhas *diferentes*.

```text
Replicação: a MESMA lista em 3 lugares    Particionamento: a lista CORTADA em 3
  [A-Z] [A-Z] [A-Z]                         [A-H] [I-P] [Q-Z]
```

São complementares: na prática, cada shard tem suas próprias réplicas.

### Antes, dentro de um banco só

Existe um meio-termo que resolve muitos casos sem espalhar nada: dividir a tabela em **partições no mesmo servidor**, por exemplo uma por mês. A aplicação continua vendo uma tabela única. O banco ganha três coisas:

- **poda:** a consulta de junho lê só a partição de junho;
- **descarte instantâneo:** apagar 2019 é remover uma partição, em vez de milhões de linhas com seu log e suas versões mortas;
- **índices menores**, que cabem na memória (capítulo 12).

Não aumenta a capacidade de escrita da máquina. Mas, se o seu problema é *volume antigo*, pare aqui.

## A chave de partição

Uma coluna decide para onde cada linha vai. É a escolha mais importante do capítulo, com dois critérios:

1. **Espalhar bem**, para nenhum shard ficar sobrecarregado.
2. **Manter junto o que é usado junto**, para que a maioria das consultas toque *um* shard.

Avaliando os candidatos para `pedidos`:

| Chave | Espalha? | Consultas em um shard? | Problema |
|---|---|---|---|
| Data | Mal | Relatório diário, sim | Todas as escritas de hoje vão para o *mesmo* shard |
| Estado (UF) | Mal | Sim, por estado | São Paulo é muito maior que o Acre |
| Pedido | Muito bem | Só ao abrir *um* pedido | "Pedidos desta feira" consulta todos |
| **Feira** | Bem | Quase tudo é por feira | Uma feira gigante pode desequilibrar |

A Feirinha escolhe `feira_id`. Produtos, pedidos e estoque de uma feira ficam juntos, e o melhor: **a transação do capítulo 10 continua funcionando**, porque acontece dentro de um só banco.

### A celebridade

Uma feira vira febre nacional e seu shard sofre sozinho. *System Design Interview* chama isso de *problema da celebridade*. Saídas: dar um shard exclusivo a ela, dividir seus dados com uma chave composta ou colocar cache agressivo na frente.

## Em qual shard está?

**Por faixa.** Feiras 1 a 1000 no shard A, 1001 a 2000 no B. Simples e bom para consultar intervalos, mas as feiras novas, geralmente mais ativas, ficam todas no último.

**Por diretório.** Uma tabela diz onde está cada feira. Muito flexível: permite mover uma feira de cada vez. O diretório, porém, vira peça crítica.

**Por hash.** Uma função embaralha a chave num número, e o número decide o shard. Espalha bem, mas a forma ingênua tem um defeito sério.

### O defeito do resto da divisão

A forma óbvia é `hash(chave) % quantidade_de_shards`. Funciona até você acrescentar um shard: muda o divisor e muda *quase tudo* de lugar.

### Hashing consistente

Imagine um relógio. Espalhe os shards pelo mostrador. Para achar o shard de uma chave, calcule a posição dela e ande no sentido horário até o primeiro shard:

```text
              S0
          k1      \
        /          k2
      S3            \
        \           S1
         k3        /
             S2 
   k1 -> S0    k2 -> S1    k3 -> S3
```

Ao acrescentar um shard entre dois outros, só mudam as chaves do trecho que ele assumiu. O resto fica onde estava. Para equilibrar os trechos, cada shard aparece no relógio *várias* vezes, em posições chamadas **nós virtuais**.

```python
from bisect import bisect
from collections import Counter
from hashlib import sha256


def posicao(texto):
    return int(sha256(texto.encode()).hexdigest(), 16)


class Anel:
    def __init__(self, shards, nos_virtuais=200):
        self.pontos = sorted(
            (posicao(f"{shard}#{n}"), shard) for shard in shards for n in range(nos_virtuais)
        )
        self.posicoes = [p for p, _ in self.pontos]

    def shard_de(self, chave):
        indice = bisect(self.posicoes, posicao(chave)) % len(self.pontos)
        return self.pontos[indice][1]


chaves = [f"feira-{n}" for n in range(10_000)]


def fracao_movida(antes, depois):
    return sum(antes(c) != depois(c) for c in chaves) / len(chaves)


resto = fracao_movida(lambda c: posicao(c) % 4, lambda c: posicao(c) % 5)
anel4, anel5 = Anel(["S0", "S1", "S2", "S3"]), Anel(["S0", "S1", "S2", "S3", "S4"])
consistente = fracao_movida(anel4.shard_de, anel5.shard_de)

print("De 4 para 5 shards, chaves que mudam de lugar:")
print(f"  resto da divisão:    {resto:.0%}")
print(f"  hashing consistente: {consistente:.0%}")
print("Distribuição com 5 shards:", dict(sorted(Counter(map(anel5.shard_de, chaves)).items())))
```

Saída:

```text
De 4 para 5 shards, chaves que mudam de lugar:
  resto da divisão:    80%
  hashing consistente: 19%
Distribuição com 5 shards: {'S0': 2232, 'S1': 1995, 'S2': 1977, 'S3': 1866, 'S4': 1930}
```

Com o resto da divisão, a grande maioria dos dados teria de viajar pela rede com o site no ar. Com hashing consistente, move-se perto do mínimo teórico, que é um quinto: exatamente a parte do shard novo.

Um meio-termo muito usado: criar desde o início *muitas* partições lógicas (digamos, 1024) e distribuí-las entre poucas máquinas. Para crescer, movem-se partições inteiras, sem recalcular nada.

## Situação-problema: mudar uma feira de shard com as vendas abertas

> **A cena.** A feira 812 precisa ir do shard S1 para o S4. A cópia leva 20 minutos, e ela recebe pedidos o tempo todo. Se copiarmos e trocarmos, perdemos os pedidos feitos durante a cópia.

**A teoria.** É o problema do principal e da réplica (capítulo 32) em miniatura: uma cópia fotografa um instante, e o mundo continua. A saída também é a mesma: *fotografia mais log*.

**A solução:**

1. copie os dados da feira 812 para S4 e anote a posição do log no início;
2. aplique em S4 as mudanças ocorridas desde aquela posição, repetindo até o atraso ser de milissegundos;
3. pause as escritas *só da feira 812* por um instante e aplique o resto;
4. mude o endereço no diretório e libere;
5. mantenha a cópia de S1, sem uso, por alguns dias.

E o servidor que ainda não soube da mudança e grava em S1? O S1 precisa **recusar** escritas da 812 ("não sou mais o dono"), e o servidor consulta de novo o diretório. É a ficha de cerca do capítulo 30: quem confere é o destino.

## Situação-problema: o e-mail único em quatro bancos

> **A cena.** Clientes foram divididos por `cliente_id`. O `UNIQUE` do e-mail continua lá, mas surgem contas repetidas.

**O que acontece.** A restrição vale *dentro de cada shard*. Duas contas com o mesmo e-mail e `id` diferentes caem em bancos distintos, e nenhum vê a repetição.

**A teoria.** É o princípio do capítulo 10 de novo: para proteger uma regra, todos os que podem violá-la precisam disputar a mesma coisa. Ao particionar por `id`, espalhamos quem deveria se encontrar.

**A solução.** Criar um ponto de encontro *particionado pela própria regra*: uma tabela `emails (email PRIMARY KEY, cliente_id)`, dividida por **e-mail**. Dois cadastros iguais caem sempre no mesmo shard, onde a chave primária arbitra. O cadastro vira dois passos em bancos diferentes: reserve o e-mail primeiro e crie o cliente depois. Se cair no meio, sobra um e-mail reservado sem dono, que uma limpeza recolhe após um prazo. É o tipo de resíduo inofensivo que preferimos deixar.

## Situação-problema: o show inteiro em um shard

> **A cena.** Particionamos ingressos por `evento_id`. O Festival abre, e um shard recebe *tudo*, enquanto os outros dormem.

A escolha não está errada: assentos do mesmo evento juntos permitem reservar quatro lugares em uma transação. O preço é a celebridade. Particionar por setor (`evento_id` + `setor`) espalha a carga e mantém a transação para quem quer lugares *no mesmo setor*. Quem quiser dois na pista e dois no camarote precisará de duas reservas. O negócio aceita? Então está resolvido.

## Situação-problema: a busca que pergunta a todos

> **A cena.** Pedidos estão particionados por feira. O atendimento procura "pedidos do cliente 42", e a tela leva 3 segundos.

**O que acontece.** Cada shard tem índice em `cliente_id`, mas só das *próprias* linhas. Ninguém sabe em quais shards o cliente comprou, então pergunta-se a todos.

**A teoria.** Um índice pode ser particionado de dois jeitos. **Local:** cada shard indexa o que tem. Gravar é simples; buscar por outra coluna consulta todos. **Global:** o próprio índice é uma tabela particionada por `cliente_id`. Buscar vai a um lugar só; gravar um pedido passa a tocar dois shards, com os problemas de transação da próxima seção.

**A solução.** Manter um índice global alimentado *depois* da gravação, aceitando que ele atrase alguns instantes. O atendimento tolera; a venda não fica mais lenta.

**O que custa.** Mais uma cópia para manter correta, e a chance de um pedido recém-feito demorar a aparecer nessa tela.

## O que se perde

- **Junções entre shards.** O `JOIN` só funciona dentro de um. A saída é duplicar um pouco de dado (**desnormalizar**), abrindo mão da regra "cada fato em um lugar só".
- **Transações entre shards.** Uma compra em duas feiras toca dois bancos. Ou se evita (um pedido por feira, a escolha da Feirinha), ou se usam as técnicas do capítulo 47.
- **Consultas globais.** "Os 10 mais vendidos do país" pergunta a *todos* os shards e junta as respostas. É tão lento quanto o shard mais lento, a cauda longa do capítulo 28. Somas e contagens se espalham bem: cada shard devolve o seu total e alguém soma os totais. A **média**, não: a média das médias está errada. Peça a cada um a soma *e* a contagem.
- **Contador central.** Cada shard com sua sequência geraria dois pedidos nº 101.

## Identificadores sem coordenação

| Opção | Como funciona | Prós | Contras |
|---|---|---|---|
| **Servidor de tickets** | Um banco só para distribuir números | Simples, numérico | Ponto único de falha |
| **UUID** aleatório (v4) | 128 bits sorteados | Sem coordenação | Grande, sem ordem no tempo |
| **Snowflake** | Tempo + máquina + sequência em 64 bits | Compacto, ordenável, rápido | Depende de relógios acertados |

O Snowflake, criado pelo Twitter, divide os 64 bits assim:

```text
| 0 | 41 bits: milissegundos | 5: datacenter | 5: máquina | 12: sequência |
```

Cada máquina gera sozinha até 4.096 identificadores por milissegundo, sem perguntar nada a ninguém. (E se o relógio da máquina for ajustado *para trás*? Ela poderia repetir números. Uma implementação cuidadosa se recusa a gerar até o relógio passar do último valor usado.) Fica um princípio que vale além dos identificadores: **a melhor coordenação é a que não precisa acontecer**. (Há também UUIDs que começam pelo tempo, os v7, que resolvem a questão da ordem.)

> **Crescer não é dividir.** Particionar divide os **dados**, não o **programa**. O mesmo código atende todas as feiras; só muda a qual banco ele se liga. São decisões separadas, e a segunda não decorre da primeira.

## Resumo

- Particione por último, quando escrita ou volume não couberem.
- A chave deve espalhar bem e manter junto o que é usado junto.
- Resto da divisão embaralha tudo ao crescer; hashing consistente move pouco.
- Perdem-se junções, transações e consultas globais fáceis.
- `UNIQUE` e transação só valem dentro de um shard: particione pela regra que quer proteger.
- Mover dados ao vivo é fotografia mais log, com o antigo dono recusando escritas.
- Volume antigo se resolve com partições dentro do mesmo banco.
- Índice local grava fácil e busca em todos; índice global, o contrário.
- Gere identificadores sem coordenação central.

## Para praticar

1. Um aplicativo de mensagens quer particionar. `mensagem_id` ou `conversa_id`?
2. Com 10 shards e hashing consistente, um quebra em definitivo. Que fração dos dados é afetada? E se fosse resto da divisão?

<details>
<summary>Respostas comentadas</summary>

1. `conversa_id`: a consulta dominante é "últimas mensagens desta conversa". Com `mensagem_id`, abrir uma conversa consultaria todos os shards. Fique de olho em grupos gigantes, que são as celebridades.
2. Cerca de 10%, e essas chaves passam para os vizinhos no anel. Com resto da divisão, passar de 10 para 9 moveria cerca de 90%.

</details>

## O problema que fica

Agora temos cache, réplicas e shards: o mesmo dado em vários lugares, trocando mensagens por uma rede que falha. Já esbarramos três vezes em "as cópias discordam". Chegou a hora de encarar isso de frente.

**Fontes:** *System Design Interview*, caps. 1, 5 e 7; *The Hard Parts*, cap. 6. *Database Systems: The Complete Book*, cap. 15 (divisão de tabelas e operações em paralelo). Diretório, partições no mesmo servidor, índices locais e globais, partições lógicas e UUID v7 são complemento.

---
[← 32. Resiliência do banco](32-resiliencia-do-banco.md) · [Sumário](SUMARIO.md) · Próximo: [34. Consistência →](34-consistencia.md)
