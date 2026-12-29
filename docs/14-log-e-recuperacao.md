# 14. Log e recuperação: sobreviver à queda de energia

> **Vem do capítulo 10:** atomicidade e durabilidade. **Do capítulo 12:** páginas alteradas na memória e gravadas depois.
> **Ao final você saberá:** como o banco se reconstrói depois de uma queda, por que gravar o log basta, o que é um *checkpoint*, como confirmar milhares de transações por segundo e o que fazer quando o próprio disco morre.

## Quatro tipos de desastre

| Falha | Exemplo | Quem resolve |
|---|---|---|
| Dado errado | Preço digitado com um zero a mais | Restrições (capítulo 7) |
| Transação interrompida | *Deadlock*, `CHECK` violado | `ROLLBACK`, com a ajuda do log |
| **Queda do sistema** | Falta de energia; a memória some, o disco fica | **O log**, neste capítulo |
| **Perda do disco** | Disco queima; datacenter inunda | Cópia mais log, aqui e no capítulo 32 |

## O problema, em câmera lenta

Beto transfere R$ 30 para Carla. São duas páginas, alteradas na memória:

```text
Memória:  Beto 70   Carla 80
Disco:    Beto 100  Carla 50
```

O banco pode gravar as páginas quando quiser. Se a energia cair:

- **depois** de confirmar e **antes** de gravar as páginas: perdeu-se uma transação confirmada. Viola a **durabilidade**;
- com só a página do Beto gravada: R$ 30 sumiram. Viola a **atomicidade**.

"Então grave tudo antes de confirmar!" Seria lento, porque as páginas estão espalhadas. E *continua errado*: a energia pode cair entre a primeira e a segunda.

## A ideia: anotar antes de fazer

O **log** é um arquivo em que só se acrescenta no fim. Cada alteração vira um registro com o valor **antigo** e o **novo**:

```text
<T1 começa>
<T1, Beto,  antigo 100, novo 70>
<T1, Carla, antigo 50,  novo 80>
<T1 confirma>
```

Duas regras sustentam tudo:

1. **O registro vai para o disco antes da página que ele descreve.** É o *write-ahead* do nome WAL.
2. **O cliente só ouve "confirmado" depois que `<T1 confirma>` está no disco.**

As páginas podem ser gravadas a qualquer momento, antes ou depois da confirmação. Ao religar, o log diz o que fazer:

- a transação **tem** `confirma`: **refaça** (*redo*) com os valores novos, do início para o fim;
- **não tem**: **desfaça** (*undo*) com os valores antigos, do fim para o início.

Há variantes que usam só metade:

| Log | Guarda | Exige | Consequência |
|---|---|---|---|
| Só desfazer | Valor antigo | Páginas no disco *antes* de confirmar | Confirmar é lento |
| Só refazer | Valor novo | Nenhuma página no disco antes de confirmar | Transação grande ocupa muita memória |
| **Desfazer e refazer** | Os dois | Só as duas regras acima | Liberdade total, log maior |

Bancos com MVCC podem dispensar parte do desfazer: a versão antiga da linha ainda existe, e basta considerar inválida a versão nova. É o que faz o PostgreSQL.

## Vendo acontecer

Este programa derruba o banco em **todos os pontos possíveis**, com **todas as combinações** de páginas gravadas permitidas pela regra 1, e confere a recuperação:

```python
from itertools import combinations

INICIAL = {"Beto": 100, "Carla": 50}
FINAL = {"Beto": 70, "Carla": 80}
LOG = [
    ("começa",),
    ("altera", "Beto", 100, 70),
    ("altera", "Carla", 50, 80),
    ("confirma",),
]


def recuperar(disco, log):
    disco = dict(disco)
    alteracoes = [r for r in log if r[0] == "altera"]
    if ("confirma",) in log:
        for _, conta, _, novo in alteracoes:
            disco[conta] = novo
    else:
        for _, conta, antigo, _ in reversed(alteracoes):
            disco[conta] = antigo
    return disco


def quedas():
    for tamanho in range(len(LOG) + 1):
        log = LOG[:tamanho]
        anotadas = [r[1] for r in log if r[0] == "altera"]
        for n in range(len(anotadas) + 1):
            for gravadas in combinations(anotadas, n):
                disco = {c: FINAL[c] if c in gravadas else INICIAL[c] for c in INICIAL}
                yield log, disco


cenarios = estranhos = errados = 0
for log, disco in quedas():
    cenarios += 1
    estranhos += sum(disco.values()) != 150
    esperado = FINAL if ("confirma",) in log else INICIAL
    recuperado = recuperar(disco, log)
    errados += recuperado != esperado
    errados += recuperar(recuperado, log) != esperado  # caiu de novo e recuperou outra vez

print("Quedas simuladas:", cenarios)
print("Disco com dinheiro sumido ou inventado:", estranhos)
print("Errados depois da recuperação:", errados)
```

Saída:

```text
Quedas simuladas: 12
Disco com dinheiro sumido ou inventado: 5
Errados depois da recuperação: 0
```

A última verificação importa: a energia pode cair *durante a recuperação*. Como registramos valores ("ponha 70") e não ações ("tire 30"), repetir não faz mal. É a **idempotência** do capítulo 4, dentro do banco.

## Por que gravar o log é mais barato?

Afinal, também é disco. Três razões:

1. **É sequencial.** Tudo no fim do mesmo arquivo, em vez de páginas espalhadas.
2. **É pequeno.** Mudar um preço são algumas dezenas de bytes, não uma página de 8 KB.
3. **É compartilhado.** Uma ida ao disco pode confirmar muitas transações.

### Confirmação em grupo

Suponha que garantir o log no disco leve 2 ms. Uma transação de cada vez daria 500 confirmações por segundo, não importa quantos processadores você tenha. O banco então **espera um instante** e grava juntas todas as confirmações que chegaram. Com 40 por gravação, são 20 mil por segundo, e cada cliente esperou um pouco mais. É a **confirmação em grupo** (*group commit*): cede-se latência para ganhar vazão.

Pela mesma razão, importar 100 mil linhas com um `COMMIT` por linha é centenas de vezes mais lento que em lotes de mil.

## *Checkpoint*: não reler a história inteira

Se o log tem três meses, recuperar levaria horas. De tempos em tempos o banco grava as páginas sujas e anota no log um **ponto de verificação**. Na volta, basta partir dele.

Parar o banco para isso seria inaceitável. Ele então anota "comecei, com T7 e T9 em andamento", vai gravando as páginas enquanto o trabalho continua e, no fim, anota "terminei". Só um *checkpoint* **terminado** vale como ponto de partida.

O intervalo é um trade-off: *checkpoints* frequentes tornam a recuperação rápida e gastam disco o tempo todo; raros fazem o contrário. Se o seu banco tem soluços de lentidão a intervalos regulares, este é um bom suspeito.

## Situação-problema: "confirmado" que não estava

> **A cena.** Para acelerar o Festival, alguém desliga a espera pelo disco (`synchronous_commit = off`). As vendas voam. Falta energia, e as vendas dos últimos instantes somem, embora os clientes tenham visto "compra confirmada".

**A teoria.** A regra 2 foi relaxada: responde-se antes de o log chegar ao disco. Observe o que *não* se perdeu: a regra 1 continua valendo, então o banco volta **coerente**, só um pouco no passado. É perder durabilidade sem perder atomicidade.

Há uma versão pior. O programa pede ao sistema operacional que grave de verdade (`fsync`), e alguma camada responde "pronto" com o dado ainda em memória volátil: um disco doméstico, um ambiente virtual mal configurado. Aí **as duas regras** podem ser violadas, porque a página chega antes do log, e o banco volta *corrompido*.

**A solução.** Decidir **por operação**. No PostgreSQL esse ajuste pode ser feito por transação: desligado para o registro de páginas visitadas, ligado para vendas. Desativar o `fsync` por inteiro, só em ambiente de teste descartável. E usar discos com proteção contra queda de energia.

**O que custa.** Alguns milissegundos por venda. É exatamente o preço da palavra "confirmado".

## Situação-problema: a página gravada pela metade

> **A cena.** A energia cai no meio da gravação de *uma* página de 8 KB. O disco grava em pedaços de 4 KB. Ao religar, a página tem metade nova e metade velha.

**A teoria.** Refazer supõe uma página íntegra, velha ou nova, sobre a qual aplicar o registro. Esta não é nenhuma das duas.

**A solução.** Os bancos já cuidam disso: guardam uma cópia da página inteira em outro lugar antes de alterá-la (no log, na primeira mudança após cada *checkpoint*, ou em uma área à parte) e usam uma **soma de verificação** por página para detectar o estrago.

**O que custa.** Bastante log a mais logo depois de cada *checkpoint*. Agora você sabe por que não deve "economizar" desligando essa opção.

## Quando é o disco que morre

O log salva da falta de energia. Se o disco dos dados queimou, é preciso ter uma **cópia** em outro lugar. A receita é a mesma, em escala maior:

```text
 Queda de energia:   páginas no disco + log desde o último checkpoint
 Perda do disco:     cópia de segurança + log desde o início da cópia
```

### Copiar com o banco em uso

Copiar leva horas, e as vendas não param. A cópia sai incoerente: o começo é das 3h e o fim, das 5h. Exemplo com dois saldos, quando uma transferência de 30 ocorre no meio:

```text
03:00  cópia lê    Beto = 100
04:00  transferência confirmada: Beto 70, Carla 80
05:00  cópia lê    Carla = 80
Cópia: Beto 100 + Carla 80 = 180   <- um estado que nunca existiu
```

Não há problema, **desde que se guarde o log do período**. Reaplicando-o, Beto vira 70 e tudo se encaixa. Segue-se que *copiar os arquivos do banco sem o log não é backup*. Use a ferramenta do banco, que cuida das duas partes.

Cópias podem ser **completas** ou **incrementais** (só o que mudou desde a anterior). As incrementais economizam espaço e alongam a restauração: aplica-se a completa, depois cada incremental em ordem e, por fim, o log.

E por que não guardar *só* o log, desde o começo dos tempos? Porque as mudanças acumuladas de um ano podem superar muito o tamanho do próprio banco, e refazê-las levaria dias.

**Guarde o log em outro disco.** Se dados e log morrem juntos, resta só a cópia da madrugada.

### RAID: discos que se cobrem

Antes de recorrer à cópia, dá para tolerar a perda de *um* disco sem parar:

- **Espelhamento** (RAID 1): dois discos idênticos. Simples; metade da capacidade.
- **Paridade** (RAID 5): um bloco extra permite reconstruir qualquer um dos outros. Rende mais espaço; cada gravação custa leituras e gravações extras.

A paridade parece mágica e é só um "ou exclusivo":

```python
discos = [b"queijo", b"mel---", b"tomate"]


def paridade(blocos):
    resultado = bytes(len(blocos[0]))
    for bloco in blocos:
        resultado = bytes(a ^ b for a, b in zip(resultado, bloco))
    return resultado


extra = paridade(discos)
sobreviventes = [discos[0], discos[2], extra]  # o disco 1 queimou
print("Reconstruído:", paridade(sobreviventes))
```

Saída:

```text
Reconstruído: b'mel---'
```

> **RAID não é backup.** Ele cobre a morte de um disco. Um `DELETE` errado, uma invasão ou um incêndio atingem todos os discos por igual.

## Situação-problema: o disco encheu de log

> **A cena.** Domingo, 4h. O banco para de aceitar gravações: disco cheio. Os dados ocupam 40 GB; o log, 460 GB.

**O que acontece.** O log antigo só pode ser descartado quando ninguém mais precisa dele. Três clientes costumam segurá-lo: uma transação aberta há dias (em bancos que a usam para desfazer), o arquivamento de cópias que falha em silêncio e uma **réplica desligada** que ainda consta como "vai voltar e pedir o que perdeu".

**A teoria.** O log atende a muitos papéis: recuperação, cópia de segurança, réplicas (capítulo 32) e captura de mudanças (capítulo 46). O descarte segue o **mais atrasado** de todos.

**A solução.** Descobrir quem está atrasado e removê-lo *pelo comando do banco*. **Nunca apague os arquivos de log à mão**: sem eles o banco pode não subir mais. Para prevenir: alarme de espaço, alarme de atraso por consumidor e um limite máximo de retenção.

**O que custa.** Com o limite, uma réplica parada tempo demais precisa ser refeita do zero. É melhor que parar as vendas.

## Resumo

- Anote antes de fazer: log no disco antes da página, e "confirmado" só depois do registro de confirmação.
- Confirmada, refaz; não confirmada, desfaz. Repetir a recuperação não causa dano.
- O log é barato por ser sequencial, pequeno e compartilhado.
- *Checkpoint* limita quanto log se relê.
- Relaxar a espera pelo disco perde os últimos instantes; mentir no `fsync` corrompe.
- Cópia em uso só vale com o log do período. Guarde o log em outro disco.
- RAID cobre um disco, não um erro.

## Para praticar

1. Ao religar, o log termina assim: `<T1 começa> <T1, A, 5, 9> <T2 começa> <T2, B, 1, 2> <T2 confirma>`. O que o banco faz com A e com B?
2. Por que o registro guarda "novo valor 70" e não "subtraia 30"?
3. Um script insere 1 milhão de linhas, com um `COMMIT` cada, e leva 35 minutos. O que mudar, e qual é o trade-off?

<details>
<summary>Respostas comentadas</summary>

1. T2 confirmou: refaz, B = 2. T1 não: desfaz, A = 5, estivesse o 9 no disco ou não.
2. Porque não se sabe se a página já foi gravada. "Ponha 70" dá o mesmo resultado aplicado uma ou cinco vezes. (Quando os bancos registram ações, marcam em cada página o número do último registro aplicado, para não repetir.)
3. Lotes de mil a dez mil linhas por transação. Se falhar, perde-se o lote, e o script precisa saber de onde retomar. Um lote gigante também é ruim: segura travas e log por muito tempo.

</details>

## O problema que fica

Temos frontend, backend e um banco cujo interior já não é mistério, funcionando com segurança. O código, porém, cresceu: pedidos, produtores, pagamentos, cupons, entregas. Tudo no mesmo programa. Isso é um problema?

**Fontes:** *Database Systems: The Complete Book*, caps. 17 (log para desfazer, refazer e ambos, *checkpoints*, cópia com o banco em uso), 19 (confirmação em grupo) e 11 (falhas de disco, espelhamento e paridade). Páginas parciais, `fsync`, recuperação com MVCC e retenção do log são complemento.

---
[← 13. Plano de consulta](13-plano-de-consulta.md) · [Sumário](SUMARIO.md) · Próximo: [15. O monólito →](15-monolito.md)
