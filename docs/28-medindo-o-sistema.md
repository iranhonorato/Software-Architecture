# 28. Medindo: estimativas, latência e disponibilidade

> **Vem do capítulo 17:** um monólito modular em um servidor, prestes a receber muito mais gente. **Do capítulo 10:** transações e travas.
> **Ao final você saberá:** estimar carga com contas de guardanapo, entender percentis e traduzir "99,9%" em horas.

## Contas de guardanapo

O objetivo não é acertar o número; é acertar a **ordem de grandeza**. Saber se são 50 ou 50 mil pedidos por segundo muda o projeto. Saber se são 50 ou 60, não.

Três regras: arredonde sem dó, anote as suposições e escreva as unidades.

**Suposições da Feirinha após a reportagem:**

- 200 mil pessoas visitam por dia;
- cada uma gera 20 requisições;
- 2% compram;
- o pico é 5 vezes a média, porque todos compram no sábado de manhã.

**Contas** (um dia tem 86.400 segundos; arredonde para 100 mil):

| O quê | Conta | Resultado |
|---|---|---|
| Requisições por dia | 200 mil × 20 | 4 milhões |
| Média por segundo | 4 milhões ÷ 100 mil | ~40 req/s |
| **Pico por segundo** | 40 × 5 | **~200 req/s** |
| Pedidos por dia | 200 mil × 2% | 4 mil |
| Dados de pedidos por ano | 4 mil × 365 × 1 KB | ~1,5 GB |
| Fotos (50 mil fotos de 500 KB) | 50 mil × 500 KB | 25 GB |

O que o guardanapo já revela:

- **Lê-se muito mais do que se grava.** Há 1.000 requisições para cada pedido. Isso orientará os capítulos 31 e 32.
- **Os dados de pedidos são minúsculos.** Cabem num celular. Quem propuser um banco distribuído "por causa do volume" está errado *neste caso*.
- **Projete para o pico**, não para a média. O sistema não cai na média.

## Vazão e latência

- **Vazão** (*throughput*): quantos pedidos por segundo são atendidos.
- **Latência**: quanto tempo *um* pedido demora.

Num pedágio, vazão é quantos carros passam por minuto e latência é quanto tempo você fica lá. Abrir mais cabines aumenta a vazão. A latência de quem já está na cabine não muda, mas a fila diminui.

A fila é traiçoeira. Um servidor a 50% de uso responde bem; a 95%, qualquer oscilação forma uma fila que não se desfaz, e o tempo de resposta dispara. Por isso **não se planeja usar 100%** de uma máquina.

### Ordens de grandeza úteis

| Operação | Tempo aproximado |
|---|---|
| Ler da memória | 100 nanossegundos |
| Ler do disco SSD | 100 microssegundos (mil vezes mais) |
| Ir e voltar dentro do mesmo datacenter | 0,5 milissegundo |
| Ir e voltar entre continentes | 150 milissegundos |

São valores aproximados, que mudam com o hardware, mas a *proporção* é o que interessa: memória é muito mais rápida que disco, e distância custa caro. Os próximos capítulos exploram isso.

## Situação-problema: servidores folgados, compra travada

> **A cena.** No ensaio da venda do Festival, a CPU está em 15% e a memória sobra. Mesmo assim, comprar o ingresso mais procurado demora minutos. Falta máquina?

**O que acontece.** Todos disputam *a mesma linha*, e quem altera uma linha espera a anterior terminar (capítulo 10). A capacidade ali não depende de quantas máquinas existem, e sim de **quanto tempo cada um segura a trava**:

```python
def analisar(descricao, segundos_com_a_trava, pessoas=500):
    por_segundo = 1 / segundos_com_a_trava
    print(f"{descricao}: {por_segundo:g} por segundo; o último de {pessoas} espera "
          f"{pessoas * segundos_com_a_trava:g} s")


analisar("Trava durante o pagamento (2 s)", 2)
analisar("Trava só durante a reserva (5 ms)", 0.005)
```

Saída:

```text
Trava durante o pagamento (2 s): 0.5 por segundo; o último de 500 espera 1000 s
Trava só durante a reserva (5 ms): 200 por segundo; o último de 500 espera 2.5 s
```

São as mesmas máquinas e o mesmo banco. A diferença entre 16 minutos e 2,5 segundos está em tirar o pagamento de dentro da transação.

**A teoria.** O trabalho que só pode ser feito por um de cada vez é a parte **serial** do sistema, e nenhuma quantidade de máquinas acelera a parte serial. É a ideia da **lei de Amdahl**: se 10% do trabalho é serial, o ganho máximo é de 10 vezes, mesmo com infinitos servidores. Um ponto muito disputado se chama **contenção**; a linha, *linha quente*.

**A solução**, em ordem de preferência:

1. **Segurar por menos tempo:** reserva curta, nada de rede dentro da transação.
2. **Dividir o ponto quente:** um contador de "ingressos da pista" pode virar 10 linhas de 100 ingressos, com cada compra sorteando uma. O custo é ter de procurar nas outras quando uma se esgota.
3. **Não deixar a multidão chegar:** se o A12 já foi reservado, 499 pessoas podem ser recusadas antes do banco (capítulos 31 e 35).

**Como perceber.** O sintoma é latência alta com CPU baixa. Meça o *tempo de espera por trava* e a duração das transações, não só o uso de máquina.

## A média mente

Cem requisições: 94 levam 50 ms e 6 levam 3 segundos.

```python
def percentil(valores, p):
    ordenados = sorted(valores)
    posicao = -(-len(ordenados) * p // 100) - 1  # divisão arredondada para cima
    return ordenados[posicao]


tempos_ms = [50] * 94 + [3000] * 6

print("média:", sum(tempos_ms) / len(tempos_ms), "ms")
for p in (50, 95, 99):
    print(f"p{p}: {percentil(tempos_ms, p)} ms")

chance = 1 - 0.94**20
print(f"Quem faz 20 requisições pega ao menos uma lenta em {chance:.0%} das visitas")
```

Saída:

```text
média: 227.0 ms
p50: 50 ms
p95: 3000 ms
p99: 3000 ms
Quem faz 20 requisições pega ao menos uma lenta em 71% das visitas
```

A média de 227 ms descreve um cliente que **não existe**: ninguém esperou 227 ms. O **percentil** é mais honesto. p95 = 3000 ms significa que 95% das requisições levaram *até* 3000 ms.

E olhe a última linha: só 6% das requisições são lentas, mas a maioria das *visitas* encontra pelo menos uma. É a **cauda longa**, e ela piora quando uma tela depende de várias chamadas. Acompanhe p95 e p99, não só a média.

## Disponibilidade em noves

| Disponibilidade | Fora do ar por ano | Por mês |
|---|---|---|
| 99% | 3,65 dias | 7,3 horas |
| 99,9% | 8,8 horas | 44 minutos |
| 99,99% | 53 minutos | 4,4 minutos |
| 99,999% | 5,3 minutos | 26 segundos |

Cada nove a mais custa muito mais que o anterior. Com 4 minutos por mês não dá tempo de alguém acordar, ligar o computador e consertar: a recuperação precisa ser *automática*. "Queremos 100%" não é requisito, é desejo. Pergunte quanto custa uma hora parada e compare com o preço de evitá-la.

### Dependências multiplicam

Se um pedido só funciona quando *todas* as peças funcionam, as disponibilidades se multiplicam:

- 1 peça com 99,9% → 99,9%
- 10 peças em série com 99,9% cada → 0,999¹⁰ ≈ **99,0%**

De 8,8 horas para mais de 3 dias por ano, sem que nenhuma peça tenha piorado. Já com **redundância**, quando basta *uma* de duas funcionar, as *falhas* se multiplicam: duas máquinas de 99% dão 1 − 0,01² = 99,99%, **desde que falhem de forma independente**. Se as duas estão na mesma tomada, não são independentes.

Esta seção resume o resto do livro: *acrescentar peças em série enfraquece; acrescentar peças redundantes fortalece*.

## Observar é parte do sistema

Para medir é preciso instrumentar:

- **Métricas:** números ao longo do tempo. Requisições por segundo, p95, taxa de erros, uso de CPU.
- **Logs:** o registro do que ocorreu. "Pedido 512 recusado: sem estoque."
- **Rastros** (*traces*): o caminho de *uma* requisição por todas as partes. Serão indispensáveis quando houver várias.

E não esqueça as métricas de negócio. "Pedidos por minuto" caindo a zero é um alarme melhor que qualquer gráfico de CPU.

Defina também o alvo: um **SLO** é o objetivo interno ("p95 abaixo de 500 ms"); um **SLA** é a promessa em contrato, com penalidade se for quebrada.

> **Crescer não é dividir.** Olhe os três problemas deste capítulo: pico, linha disputada e cauda longa. **Nenhum se resolve dividindo o programa em serviços.** A linha do A12 continua sendo uma só. Meça antes de concluir que a forma do sistema é a culpada.

## Resumo

- Estime ordens de grandeza; anote suposições; projete para o pico.
- Vazão é quantidade, latência é demora.
- Latência alta com CPU baixa sugere disputa: reduza o tempo com a trava, não compre máquinas.
- Use percentis. A média esconde quem está sofrendo.
- Cada nove custa mais caro que o anterior.
- Em série, disponibilidades se multiplicam; em redundância, as falhas é que se multiplicam.

## Para praticar

1. Um site recebe 10 milhões de requisições por dia, com pico de 3 vezes a média. Quantas por segundo no pico?
2. O fornecedor de pagamento promete 99,9% e o de e-mail, 99%. Se a compra exige os dois na hora, qual é a disponibilidade máxima? Como melhorar sem trocar de fornecedor?

<details>
<summary>Respostas comentadas</summary>

1. 10 milhões ÷ 100 mil = 100 por segundo; vezes 3, cerca de 300.
2. 0,999 × 0,99 ≈ 98,9%. Melhora-se *não exigindo* o e-mail na hora: conclui-se a venda e o e-mail sai depois. O capítulo 43 mostra como.

</details>

## O problema que fica

O teste de carga mostrou que nosso servidor aguenta 100 requisições por segundo antes de o p95 disparar. O pico estimado é 200. Precisamos do dobro, ou de mais? Por quanto tempo isso dura, e a que preço?

**Fontes:** *System Design Interview*, cap. 2; *Fundamentals*, caps. 6 e 9 (cauda longa). Os números da Feirinha são fictícios.

---
[← 27. Documentando a arquitetura](27-documentando-a-arquitetura.md) · [Sumário](SUMARIO.md) · Próximo: [29. Capacidade e custos →](29-capacidade-e-custos.md)
