# 34. Consistência: quando as cópias discordam

> **Vem dos capítulos 31, 32 e 33:** cache desatualizado, réplica atrasada, dois principais.
> **Ao final você saberá:** o que o teorema CAP realmente diz, os níveis de consistência, como funcionam os quóruns e como resolver conflitos.

## Uma pergunta só

Todos os sustos dos últimos capítulos são a mesma pergunta: **depois que alguém escreve, o que os outros leem?**

(Lembre do aviso no capítulo 10: *esta* consistência trata de cópias iguais, não das regras do C de ACID.)

## Um espectro

Consistência não é liga e desliga. Do mais rígido ao mais frouxo:

| Nível | Promessa | Exemplo |
|---|---|---|
| **Forte** | Toda leitura vê a última escrita, como se houvesse uma cópia só | Estoque na hora de vender |
| **Causal** | Efeito nunca aparece antes da causa | A resposta não surge antes da pergunta |
| **Leia o que escreveu** | *Você* vê suas próprias escritas; os outros, talvez depois | "Meus pedidos" após comprar |
| **Leitura monotônica** | Você não volta no tempo: viu o novo, não verá o velho | A lista não "desfaz" ao recarregar |
| **Eventual** | Se as escritas pararem, *em algum momento* todos ficam iguais | Número de curtidas |

"Eventual" é um falso amigo: vem do inglês *eventually*, "no fim das contas", e não "de vez em quando". E ela não diz *quando*. Pode ser em milissegundos ou, durante uma falha, em horas.

Quanto mais acima, mais as cópias precisam conversar antes de responder. **Consistência se paga com espera.**

## O teorema CAP

Duas agências compartilham as contas por telefone. A linha cai. Um cliente quer sacar. A agência pode:

- **recusar** até o telefone voltar: está certa, mas indisponível;
- **pagar** e acertar depois: está disponível, mas arrisca errar.

Não há terceira opção. Isso é o **CAP**:

- **C**onsistência: todos veem o mesmo dado;
- **A**vailability (disponibilidade): todo nó no ar responde;
- **P**artition tolerance: o sistema segue operando quando a rede entre os nós se parte.

Costuma-se dizer "escolha dois de três", e isso confunde. **Você não escolhe se a rede vai falhar.** Ela vai. A leitura útil é:

> **Quando** a rede se parte, cada operação escolhe entre estar *correta* (CP) ou estar *disponível* (AP).

Dois refinamentos importantes:

- **A escolha é por operação, não por sistema.** Na Feirinha, vender o último queijo é CP; mostrar avaliações é AP.
- **Sem partição também há escolha**, entre consistência e *latência*: esperar todas as cópias confirmarem ou responder logo. Como a rede funciona na maior parte do tempo, essa é a troca do dia a dia. (A extensão que inclui isso chama-se PACELC.)

## Quóruns: um botão de ajuste

Alguns bancos distribuídos dispensam o principal único. Cada dado tem **N** cópias; a escrita espera **W** confirmações; a leitura consulta **R** cópias e fica com a versão mais nova.

O truque é aritmético. Se **W + R > N**, o grupo que gravou e o grupo que leu têm *pelo menos uma cópia em comum*:

```text
N = 3, W = 2, R = 2
 escrita atinge:  [1] [2]  3
 leitura consulta: 1  [2] [3]
                       ^ a cópia 2 estava nos dois
```

Vamos testar todas as combinações possíveis:

```python
from itertools import combinations


def leitura_sempre_ve_a_escrita(n, w, r):
    copias = range(n)
    return all(
        set(gravadas) & set(lidas)
        for gravadas in combinations(copias, w)
        for lidas in combinations(copias, r)
    )


print("N W R | garante? | bom para")
for w, r, uso in [(1, 1, "velocidade, dado pode ser velho"),
                  (2, 2, "equilíbrio"),
                  (3, 1, "leituras rápidas"),
                  (1, 3, "escritas rápidas")]:
    garante = "sim" if leitura_sempre_ve_a_escrita(3, w, r) else "NÃO"
    print(f"3 {w} {r} | {garante:8} | {uso}")
```

Saída:

```text
N W R | garante? | bom para
3 1 1 | NÃO      | velocidade, dado pode ser velho
3 2 2 | sim      | equilíbrio
3 3 1 | sim      | leituras rápidas
3 1 3 | sim      | escritas rápidas
```

Olhe o custo de `W = 3`: basta *uma* cópia fora do ar e ninguém grava. Com `W = R = 2`, tolera-se a perda de uma. Por isso 3/2/2 é tão comum.

> **Letra miúda.** Os livros costumam dizer que W + R > N garante consistência forte. A sobreposição é real, mas ela sozinha não cobre tudo: escritas simultâneas, uma escrita que falhou no meio ou o uso de nós substitutos durante uma falha ainda podem produzir leituras estranhas. Trate como um ótimo ponto de partida e leia o que o seu banco promete de fato.

## Conflitos

No modo AP, os dois lados de uma partição aceitam escritas. Quando a rede volta, há duas versões. Quem ganha?

**A última escrita.** Fica a de horário maior. É simples, e *descarta dados em silêncio*. Pior: relógios de máquinas diferentes nunca são idênticos, então "última" pode não ser a última. Aceitável para "última vez online", péssimo para uma cesta.

**Detectar e juntar.** Primeiro é preciso saber se há conflito mesmo, ou se uma versão apenas sucede a outra. O **relógio vetorial** faz isso: cada versão carrega um contador por servidor.

```python
def comparar(a, b):
    servidores = a.keys() | b.keys()
    a_cobre_b = all(a.get(s, 0) >= b.get(s, 0) for s in servidores)
    b_cobre_a = all(b.get(s, 0) >= a.get(s, 0) for s in servidores)
    if a_cobre_b and b_cobre_a:
        return "iguais"
    if a_cobre_b:
        return "a primeira é mais nova"
    if b_cobre_a:
        return "a segunda é mais nova"
    return "CONFLITO: nenhuma conhecia a outra"


original = {"X": 2}
no_celular = {"X": 2, "Y": 1}   # partiu da original, gravada no servidor Y
no_notebook = {"X": 2, "Z": 1}  # partiu da original, gravada no servidor Z

print("original x celular: ", comparar(original, no_celular))
print("celular x notebook: ", comparar(no_celular, no_notebook))

# A aplicação junta as cestas e registra que viu as duas versões
juntada = {"X": 3, "Y": 1, "Z": 1}
print("juntada x notebook: ", comparar(juntada, no_notebook))
print("cesta final:", sorted({"queijo", "mel"} | {"queijo", "pão"}))
```

Saída:

```text
original x celular:  a segunda é mais nova
celular x notebook:  CONFLITO: nenhuma conhecia a outra
juntada x notebook:  a primeira é mais nova
cesta final: ['mel', 'pão', 'queijo']
```

A *detecção* é genérica. A *junção* depende do negócio: para cestas, unir os itens funciona, com o efeito curioso de um item removido poder reaparecer. Para duas pessoas que compraram o último queijo, não há junção possível: alguém receberá um pedido de desculpas.

**Projetar para não conflitar.** Em vez de gravar "estoque = 7", grave "saíram 2" e "saiu 1": somas podem chegar em qualquer ordem. Existem estruturas inteiras com essa propriedade, chamadas **CRDTs**.

## Situação-problema: dois datacenters, um assento

> **A cena.** O Festival é vendido por dois datacenters, São Paulo e Recife, cada um com sua cópia. A ligação entre eles cai às 10h03. Beto pede o A12 em São Paulo; Carla, em Recife.

O capítulo 10 resolvia com uma trava. Mas a trava vive em *um* banco, e agora são dois, sem comunicação. É o CAP com nome e sobrenome. As opções reais:

**1. Um lado manda.** Cada assento tem **um dono**: os do setor A são decididos em São Paulo. Se a ligação cai, Carla não consegue comprar o A12 em Recife, mas compra os do setor B. Perde-se um pouco de disponibilidade, não a regra.

**2. Maioria.** Uma reserva só vale se mais da metade dos nós aceitar. Com dois locais não há maioria após a partição; é preciso um **terceiro**, mesmo que pequeno. O lado que ficar com 2 de 3 continua, o outro para. É o que fazem os algoritmos de **consenso**, como Raft e Paxos: eleger um líder por maioria, que põe as escritas em uma ordem única.

**3. Dividir antes.** Para ingressos *sem lugar marcado*, reparta a cota: 600 para São Paulo, 400 para Recife. Cada um vende a sua sem perguntar nada, mesmo isolado. Ajustam-se as cotas quando a ligação volta. É a melhor opção quando o recurso é divisível, e o A12 não é.

**4. Vender nos dois e pedir desculpas.** Legítimo para queijo, péssimo para assento.

O que *não* existe é uma quinta opção que venda o A12 nos dois lados, sem conversar, com garantia de não repetir.

### "Mas o de Beto foi às 10h03min01s e o da Carla, às 10h03min02s"

Comparar horários parece resolver, mas os relógios de duas máquinas diferem, às vezes por mais que esse segundo. E o resultado só seria conhecido *depois* de a ligação voltar, com os dois já de ingresso na mão.

**A teoria.** Em um sistema distribuído não há um "agora" comum. Só é possível afirmar que um evento veio antes de outro se houve comunicação entre eles: o segundo *soube* do primeiro. Foi o que o relógio vetorial mostrou acima. Quando nenhum soube do outro, são **concorrentes**, e perguntar quem foi primeiro não tem resposta. Precisa-se de alguém que *decrete* a ordem. O log do líder faz isso: a ordem oficial é a ordem do log.

## Situação-problema: a escrita que falhou, mas apareceu

> **A cena.** Com N = 3 e W = 2, Beto muda o endereço. Só uma cópia grava antes do prazo, e ele recebe "erro, tente de novo". Ele desiste. No dia seguinte, o endereço novo está lá.

**O que acontece.** "Não atingiu W" não significa "foi desfeita". A cópia que gravou *mantém* o valor. Uma leitura futura que a consulte verá a versão mais nova e, pelo reparo, vai espalhá-la.

**A teoria.** É o terceiro resultado de uma chamada, o "não sei": o erro informa que o sistema *não garante* a escrita, não que ela não ocorreu.

**A solução.** Trate o erro como dúvida. Repetir o mesmo valor é seguro, porque "definir endereço = X" é idempotente. Já "somar 10 ao saldo" não é, e é por isso que contadores e saldos não combinam com esse modelo sem um identificador por operação.

## Voltando a concordar

Quando um nó retorna após uma queda, precisa recuperar o que perdeu. Três mecanismos usuais:

- **Entrega guardada** (*hinted handoff*): um vizinho anota as escritas no lugar do ausente e as entrega na volta.
- **Reparo na leitura:** ao ler e notar uma cópia atrasada, atualiza-se.
- **Comparação em segundo plano:** para não comparar bilhões de linhas, usa-se uma **árvore de Merkle**, um resumo de resumos. Topos iguais, tudo igual. Se diferem, desce-se só pelo ramo diferente.

E como um nó descobre que outro caiu? Pelo **protocolo de fofoca** (*gossip*): cada um conta periodicamente a alguns vizinhos quem viu vivo, e a notícia se espalha sem depender de um central.

## Decidir na prática

Não pergunte "precisamos de consistência forte?", porque todos respondem que sim. Pergunte: **o que acontece se este dado estiver 5 segundos atrasado?**

| Dado da Feirinha | Se atrasar 5 s | Escolha |
|---|---|---|
| Estoque ao fechar a compra | Vende o que não tem | Forte, no principal |
| "Meus pedidos" | Cliente se assusta e compra de novo | Leia o que escreveu |
| Vitrine | Nada | Eventual (réplica, cache) |
| Contador de visitas | Nada | Eventual |

E às vezes o negócio já convive com a inconsistência. Companhias aéreas vendem mais assentos do que têm e compensam quem sobra. *Pedir desculpas* também é uma estratégia de consistência, desde que escolhida de propósito.

> **Crescer não é dividir.** A divergência entre cópias já apareceu *dentro* do monólito, por causa do cache e das réplicas. Dividir em serviços não a evita: cria mais cópias e tira a transação que resolvia o resto.

## Resumo

- A pergunta central: depois de uma escrita, o que os outros leem?
- CAP só obriga a escolher *durante* uma partição; no dia a dia a troca é com a latência.
- A escolha é por operação.
- W + R > N garante sobreposição entre escrita e leitura.
- Recurso único em dois lugares: um dono, uma maioria ou cotas. Não há como garantir sem conversar.
- Sem comunicação não existe "antes"; alguém precisa decretar a ordem.
- "Última escrita ganha" perde dados; prefira detectar, juntar ou evitar conflitos.

## Para praticar

1. Com N = 5, W = 3 e R = 3, quantos nós podem cair sem interromper leituras e escritas?
2. "Curtir" uma publicação deve ser CP ou AP?
3. Um banco se anuncia como "CA". O que isso significaria?

<details>
<summary>Respostas comentadas</summary>

1. Dois. Restam 3, suficientes para W e para R.
2. AP. Ninguém deixa de curtir porque uma réplica está isolada. O total se acerta depois.
3. Que ele não tolera partição de rede, o que só faz sentido se não houver rede entre as partes, ou seja, uma máquina só. Em um sistema distribuído, a partição acontece quer você queira ou não.

</details>

## O problema que fica

Falamos em "alguns bancos distribuídos" que dispensam o principal ou deixam ajustar W e R. Até aqui só usamos o relacional. Que outros tipos existem, e quando valem a pena?

**Fontes:** *System Design Interview*, cap. 6; *The Hard Parts*, caps. 6 e 9. Consistência causal e monotônica, PACELC, CRDTs, consenso, cotas e as ressalvas sobre quórum são complemento.

---
[← 33. Particionamento](33-particionamento.md) · [Sumário](SUMARIO.md) · Próximo: [35. Tipos de banco →](35-tipos-de-banco.md)
