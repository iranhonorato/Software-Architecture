# 32. Resiliência do banco de dados

> **Vem do capítulo 31:** o banco é o ponto único de falha mais perigoso, porque guarda o que não pode ser recriado. **Do capítulo 14:** o log, que refaz o que foi confirmado.
> **Ao final você saberá:** definir quanto se pode perder, montar réplicas, trocar de principal sem desastre, agir quando o principal cai antes de replicar e juntar os dados quando o banco original e o substituto seguiram caminhos diferentes.

## Por que o banco é diferente

Servidores de aplicação são descartáveis: quebrou, sobe outro. O banco não, porque ele *é* a memória. Resiliência aqui envolve duas perguntas distintas:

- **Vamos continuar atendendo?** Disponibilidade.
- **Vamos continuar tendo os dados?** Durabilidade.

Dá para falhar em uma e não na outra. Ficar uma hora fora do ar é ruim; perder os pedidos do mês pode fechar a empresa.

## Comece pelo quanto dói

Duas siglas transformam medo em número:

- **RPO** (*recovery point objective*): quanto de dado aceito perder, medido em tempo. "Até 5 minutos de pedidos."
- **RTO** (*recovery time objective*): em quanto tempo preciso voltar. "Em até 30 minutos."

```text
     último dado salvo        desastre             sistema de volta
            |────── RPO ─────────|─────── RTO ────────────|
            (o que se perdeu)       (tempo parado)
```

Quem define isso é o negócio, não a equipe técnica. RPO e RTO próximos de zero existem, e são caros. A Ana decide: RPO de 1 minuto e RTO de 15 minutos para pedidos; 24 horas para os relatórios.

## Camada 1: backup

Backup é uma cópia separada, de um momento do passado.

- **Completo:** uma fotografia do banco inteiro, por exemplo toda madrugada. Sozinho, dá um RPO de até 24 horas.
- **Completo mais log:** além da fotografia, arquiva-se continuamente o log de transações. Para restaurar, parte-se da fotografia e reaplica-se o log *até o instante desejado*. É a **recuperação a um ponto no tempo** (PITR).
- **Incremental:** só o que mudou desde a cópia anterior. Economiza espaço e alonga a restauração.

A cópia é feita com as vendas acontecendo e, sozinha, sai incoerente. É o log do período que a conserta (capítulo 14). Por isso, use a ferramenta do banco e não uma cópia dos arquivos.

O log arquivado salva de um caso muito comum: às 14h32 alguém executa `DELETE FROM pedidos` e esquece o `WHERE`. Com PITR, restaura-se para 14h31.

Uma boa regra é a **3-2-1**: três cópias, em dois tipos de armazenamento, uma fora do local. E inclua ao menos uma que as credenciais do dia a dia **não consigam apagar**, por causa de invasões que destroem os backups primeiro.

> **Backup que nunca foi restaurado é só uma esperança.** Agende restaurações de teste e cronometre. O tempo medido é o seu RTO real. É comum descobrir assim que o arquivo está vazio há três meses ou que restaurar leva nove horas.

## Camada 2: replicação

Restaurar demora. Para voltar rápido, mantém-se outro banco já pronto, recebendo as mudanças o tempo todo:

```text
                escritas
Aplicação ─────────────────> PRINCIPAL
     |                        |      |
     |                   log  |      |  log
     |                        v      v
     └──── leituras ────> Réplica 1  Réplica 2
```

O **principal** (ou *líder*) recebe todas as escritas e envia seu log às **réplicas**, que o reaplicam. É a recuperação do capítulo 14 que nunca termina: a réplica está sempre "religando" a partir do log do principal. A literatura mais antiga usa os termos *master* e *slave*.

Dois benefícios de uma vez:

1. **Resiliência:** se o principal cai, uma réplica assume.
2. **Desempenho:** as réplicas atendem leituras, e na Feirinha quase tudo é leitura.

### Esperar ou não esperar?

Ao receber um pedido, o principal deve confirmar antes ou depois de a réplica ter recebido?

| | Assíncrona | Síncrona |
|---|---|---|
| Quando confirma | Assim que grava localmente | Só depois que a réplica gravou |
| Velocidade da escrita | Rápida | Mais lenta (uma ida e volta a mais) |
| Principal queima agora | **Perde** o que não foi enviado | Não perde |
| Réplica fora do ar | Nem percebe | **Escritas param** |

A última linha surpreende: com réplica síncrona única, *duas* máquinas precisam funcionar para gravar, e a disponibilidade de escrita **piora** (peças em série, capítulo 28). O arranjo usual é ter duas ou mais réplicas e exigir a confirmação de *pelo menos uma*.

```python
class Banco:
    def __init__(self):
        self.log = []


class Cluster:
    def __init__(self, sincrona):
        self.principal, self.replica = Banco(), Banco()
        self.sincrona = sincrona

    def gravar(self, pedido):
        self.principal.log.append(pedido)
        if self.sincrona:
            self.enviar_log()
        return "confirmado"  # é aqui que o cliente recebe o "ok"

    def enviar_log(self):
        self.replica.log = list(self.principal.log)

    def principal_queima(self):
        self.principal = self.replica  # a réplica é promovida


for sincrona in (False, True):
    cluster = Cluster(sincrona)
    cluster.gravar("pedido 1")
    cluster.gravar("pedido 2")
    cluster.enviar_log()          # envio periódico
    cluster.gravar("pedido 3")    # o cliente viu "confirmado"
    cluster.principal_queima()    # antes do próximo envio
    print("síncrona  " if sincrona else "assíncrona", "->", cluster.principal.log)
```

Saída:

```text
assíncrona -> ['pedido 1', 'pedido 2']
síncrona   -> ['pedido 1', 'pedido 2', 'pedido 3']
```

O pedido 3 foi *confirmado ao cliente* e sumiu. É exatamente isso que o RPO mede.

## O pedido que "sumiu" (mas não sumiu)

Com leituras nas réplicas aparece uma queixa nova. Beto compra, é levado para "Meus pedidos" e a lista está vazia. Ele recarrega e o pedido aparece.

A escrita foi para o principal; a leitura, para uma réplica que ainda não a recebeu. A diferença é o **atraso de replicação** (*replication lag*), normalmente de milissegundos, mas de segundos ou minutos sob carga.

Remédios, do mais simples ao mais elaborado:

- ler do principal o que precisa estar fresco (a tela logo após a compra) e das réplicas o resto (a vitrine);
- depois de uma escrita, direcionar *aquele cliente* ao principal por alguns segundos;
- lembrar a posição do log da última escrita do cliente e só ler de réplicas que já chegaram lá.

A garantia obtida se chama **"leia o que você escreveu"**. É a porta de entrada do capítulo 34.

## Camada 3: *failover*

*Failover* é a troca do principal. Parece simples (perceber, promover, redirecionar), mas cada passo tem uma cilada.

**1. Perceber.** O principal não responde há 5 segundos. Morreu, ou a rede engasgou? *De fora, os dois casos são idênticos.* Impaciência demais causa trocas à toa; paciência demais prolonga a queda. Convém que vários observadores concordem.

**2. Promover.** Escolhe-se a réplica mais atualizada. Com replicação assíncrona, pode faltar o final.

**3. Redirecionar.** A aplicação precisa achar o novo principal, e conexões antigas precisam cair.

**4. Impedir dois principais.** O pior caso. O antigo *não* tinha morrido, só estava isolado. Volta e continua aceitando escritas. Agora há dois, cada um com pedidos que o outro não conhece:

```text
        rede partida
             ╳
 Principal A ╳ Principal B (promovido)
 pedido 101  ╳ pedido 101   <- mesmo número, clientes diferentes
```

Chama-se **cérebro dividido** (*split-brain*). A defesa é a **maioria**: só pode ser principal quem é reconhecido por mais da metade dos votantes. Com 3 votantes, uma partição deixa 2 de um lado e 1 do outro, e só um lado tem maioria. É por isso que se usa número ímpar: com 2 votantes, qualquer separação deixa ambos sem maioria. Complementa-se com o **isolamento** (*fencing*): garantir que o antigo não consiga mais gravar, nem que seja desligando-o.

É difícil de acertar. **Use o mecanismo pronto do seu banco ou de um serviço gerenciado**, e não um script próprio. E ensaie: provoque uma troca em horário calmo antes que ela aconteça sozinha no sábado.

## Situação-problema: o principal cai antes de replicar

> **A cena.** Um banco recebe as escritas e outro, réplica assíncrona, atende as leituras. Entram os pedidos 101, 102 e 103. A réplica recebeu só o 101 quando o principal cai. O que acontece com os outros dois? Como a leitura continua correta?

Primeiro, a parte dura: **a réplica não tem como mostrar o que nunca recebeu**. Ela continua respondendo com o que tem, até o 101. A pergunta útil passa a ser: *os pedidos 102 e 103 ainda existem em algum lugar?*

### Onde o dado pode estar

Lembre-se do capítulo 14: antes de confirmar, o principal gravou a mudança no *log, em disco*. Portanto depende **do que** caiu:

| O que caiu | 102 e 103 existem? | O que fazer |
|---|---|---|
| Só o programa, ou a energia | **Sim**, no log em disco | Religar. O banco relê o log, e a réplica pede a partir de onde parou |
| A máquina, mas o disco está em outro lugar (comum na nuvem) | **Sim** | Conectar o disco a outra máquina e religar |
| Máquina e disco, com log arquivado fora | **Em parte**, até o último trecho arquivado | Aplicar o trecho que falta na réplica antes de promovê-la |
| Máquina e disco, sem mais nada | **Não no banco** | Reconstruir a partir de outros registros (abaixo) |

### Esperar ou promover?

No primeiro caso há um dilema. Religar pode levar 2 ou 40 minutos. Promover a réplica devolve as escritas agora, mas deixa 102 e 103 para trás:

- **Esperar** preserva os dados e alonga a parada: favorece o RPO.
- **Promover** encurta a parada e abandona o final do log: favorece o RTO.

Para decidir é preciso saber *quanto* ficaria para trás. Toda escrita tem uma posição no log. Monitore continuamente a posição do principal e a da réplica: a última diferença conhecida é a estimativa da perda. "Estamos 3 pedidos atrás" e "estamos 40 minutos atrás" pedem decisões distintas.

Enquanto isso, o site não precisa sair do ar. As leituras seguem na réplica e as compras mostram "voltamos em instantes". É o **modo somente leitura**.

### E se o principal voltar depois da promoção?

Ele volta com 102 e 103, que o novo principal não conhece. E o novo já recebeu outros pedidos. As histórias **divergiram**. O antigo não pode simplesmente reassumir nem se ligar como réplica. O procedimento:

1. mantenha-o isolado, para que ninguém grave nele;
2. extraia as escritas órfãs (102 e 103) e *guarde-as*;
3. descarte o ramo antigo e refaça a máquina como réplica do novo (há ferramentas que voltam só até o ponto de divergência, como o `pg_rewind` do PostgreSQL);
4. reaplique as órfãs como operações novas, conferindo uma a uma: o estoque ainda existe? O cliente já refez o pedido?

O passo 2 é o mais esquecido. As ferramentas do passo 3 *apagam* as órfãs.

### Reconstruir o que se perdeu

Se nenhum banco tem o dado, procure outros registros do mesmo fato: a operadora do cartão sabe quem pagou; o e-mail de confirmação tem o número do pedido; os logs dos servidores têm a requisição. Cruzá-los chama-se **reconciliação**. "Pagamentos sem pedido correspondente" é a primeira lista a fazer.

### Evitar na próxima vez

Só existe uma forma de garantir perda zero ao perder a máquina inteira: **não confirmar ao cliente antes de o dado estar em dois lugares**. É a replicação síncrona, que custa latência. Mas não precisa valer para tudo. Vários bancos permitem escolher *por transação*:

```sql
-- PostgreSQL, com réplica síncrona configurada
BEGIN;
SET LOCAL synchronous_commit = on;    -- pedido pago: espera a réplica
...
COMMIT;

BEGIN;
SET LOCAL synchronous_commit = local; -- registro de visita: não espera
...
COMMIT;
```

Assim, pagar 1 ms a mais por pedido protege o que importa, e o contador de visitas continua rápido.

## Situação-problema: o backup virou principal, e o original voltou

> **A cena.** Às 14h32 alguém apaga o banco principal. Para a loja não parar, sobe-se o backup das 3h, que passa a receber pedidos às 14h50. Às 17h, a equipe consegue recuperar o original até 14h31. Agora há dois bancos, cada um com pedidos que o outro não tem. Como juntar?

(Uma nota de vocabulário. Isto não é o `ROLLBACK` do capítulo 10, que só desfaz transação *ainda não confirmada*. Depois do `COMMIT`, o caminho é **restaurar**.)

### O retrato do problema

```text
                    14h31
              ┌──────● A: original recuperado (tem 3h -> 14h31)
 3h ──●───────┘
  tronco comum └ ─ ─ ─ ─ ─ ●────────────● B: backup em uso (tem 14h50 -> agora)
                         14h50         17h
```

A e B têm um **tronco comum** e dois ramos. *Nenhum está completo*, e daí saem duas proibições: restaurar A por cima de B apaga a tarde; ficar só com B apaga a manhã.

### Caso fácil: um contém o outro

Se o substituto tivesse sido restaurado **até 14h31** (com PITR, ou a partir de uma réplica que o apagamento não atingiu), ele conteria tudo o que A tem *e mais* os pedidos novos. Não haveria o que juntar, só o que devolver:

1. B continua sendo o único principal;
2. A é refeito do zero **como réplica de B** e recebe tudo, inclusive a tarde;
3. quando o atraso chega a zero, faz-se uma **troca planejada**: pausam-se as escritas por segundos, confere-se que A alcançou B, promove-se A, redireciona-se a aplicação;
4. B vira réplica.

Esse retorno se chama ***failback***. A resposta curta para "como passo os dados do backup para o original?" é esta: **por replicação no sentido inverso, com um único banco recebendo escritas em cada momento**. E pergunte se é preciso voltar. Se as máquinas são equivalentes, deixe B como principal e A como réplica: uma troca a menos, um risco a menos.

### Caso difícil: as histórias divergiram

É o da cena. O roteiro:

1. **Não pare B.** Ele é a verdade em uso. A fica ligado, isolado e somente leitura.
2. **Ache o ponto de divergência** (3h) e extraia de A tudo o que mudou depois.
3. **Leve de A para B**, e não o contrário: B está vivo, e A está parado, portanto não muda enquanto você trabalha.
4. **Ensaie em uma cópia de B** antes de tocar no verdadeiro.
5. **Valide:** quantidades, somas, conferência com a operadora do cartão.
6. Com B completo, caímos no caso fácil: refaça A como réplica de B.

O passo 3 esconde a dificuldade real: *cada tipo de dado se junta de um jeito*.

| Tipo de dado | Exemplo | Como juntar |
|---|---|---|
| Fato novo | Pedido, pagamento | Copiar, se os identificadores não colidirem |
| Quantidade | Estoque, saldo | Somar os *movimentos*, nunca escolher um valor |
| Valor editado | Endereço | Regra explícita: o mais recente, ou perguntar |
| Recurso único | Assento A12 vendido nos dois | **Não há junção.** É decisão humana, com pedido de desculpas |

```python
# Estado no tronco comum (backup das 3h) e nos dois ramos
estoque_no_tronco = 100
A = {"pedidos": {101: ("Beto", 20), 102: ("Carla", 10)}, "estoque": 70, "assentos": {"A12": "Beto"}}
B = {"pedidos": {1_000_101: ("Davi", 5)}, "estoque": 95, "assentos": {"A12": "Davi", "B7": "Eva"}}


def juntar(a, b):
    """Leva para B, que está em uso, o que só A conhece."""
    conflitos = []
    for numero, pedido in a["pedidos"].items():
        if numero not in b["pedidos"]:              # já importado? não repete
            b["pedidos"][numero] = pedido
            b["estoque"] -= pedido[1]               # aplica o movimento, não o valor
    for assento, dono in a["assentos"].items():
        atual = b["assentos"].setdefault(assento, dono)
        if atual != dono:
            conflitos.append(f"{assento}: {dono} (original) x {atual} (backup)")
    return conflitos


print("Escolher um dos estoques daria", A["estoque"], "ou", B["estoque"])
conflitos = juntar(A, B)
juntar(A, B)  # rodar de novo não estraga nada
vendidos = sum(quantidade for _, quantidade in B["pedidos"].values())
print("Estoque juntado:", B["estoque"], "| conferência:", estoque_no_tronco - vendidos)
print("Pedidos:", sorted(B["pedidos"]))
print("Para uma pessoa decidir:", conflitos)
```

Saída:

```text
Escolher um dos estoques daria 70 ou 95
Estoque juntado: 65 | conferência: 65
Pedidos: [101, 102, 1000101]
Para uma pessoa decidir: ['A12: Beto (original) x Davi (backup)']
```

Escolher "o valor mais recente" do estoque erraria por 30 unidades, em silêncio. *Fundamentals* mostra o mesmo engano entre caches replicados: de 500 unidades, um lado vende 10 e grava 490, o outro vende 5 e grava 495, e o certo seria 485. Por isso convém registrar **movimentos** ("saíram 5"), e não apenas saldos.

### O que fazer *antes* de abrir o substituto

Quase todo o trabalho acima se evita nos minutos anteriores às 14h50:

- **Salte os contadores.** O backup das 3h acha que o próximo pedido é o 101, número que A já usou. Avance o contador com folga (no exemplo, para 1.000.101). Sem isso, dois clientes têm o "pedido 101", e desfazer essa confusão é um pesadelo.
- **Restaure o mais perto possível do desastre.** Cada minuto que falta no tronco vira junção manual.
- **Desligue o que não pode conflitar.** B não sabe que o A12 foi vendido de manhã. Venda queijo e *suspenda os assentos* até recuperar a lista. É a escolha da Ana no capítulo 1.
- **Marque a origem.** Uma coluna ou um horário de corte permite achar depois tudo o que nasceu no período de emergência.
- **Corte o acesso ao original**, para que nenhum servidor esquecido continue gravando nele.

### Uma réplica que atrasa de propósito

Para o apagamento acidental há um recurso elegante: uma réplica configurada para aplicar o log com, digamos, **1 hora de atraso**. Ao notar o desastre, pausa-se a réplica antes que o `DELETE` chegue nela, avança-se até um instante antes e promove-se. É muito mais rápido que restaurar um backup. Se o erro só for notado depois de 1 hora, resta o backup.

## Situação-problema: a réplica que ficou para trás demais

> **A cena.** Uma réplica ficou desligada no fim de semana. Na segunda, ao religar, avisa que não consegue continuar. Ou pior: foi o *principal* que parou, com o disco cheio.

O principal não guarda o log para sempre. Se apagou o trecho de que a réplica precisa, ela não tem como continuar e deve ser **recriada** a partir de uma cópia nova. Se, ao contrário, foi configurado para guardar tudo até a réplica buscar, o log cresce até lotar o disco, e uma réplica esquecida derruba o principal.

É um trade-off sem resposta mágica: guarde até um **limite**, arquive o log em outro lugar e tenha alarme para réplica atrasada *e* para disco.

## Réplica não é backup

É o equívoco mais caro deste capítulo. A réplica copia *tudo* em instantes, **inclusive o `DELETE` sem `WHERE`**.

| Desastre | Réplica salva? | Backup salva? |
|---|---|---|
| Máquina do principal queima | Sim, em segundos | Sim, em horas |
| Alguém apaga a tabela errada | **Não** | Sim |
| Defeito no código corrompe valores | **Não** | Sim |
| Datacenter inteiro fora | Só se houver réplica em outro | Sim, se houver cópia fora |
| Invasão apaga tudo | **Não** | Só se estiver protegido |

Você precisa dos dois. Eles resolvem problemas diferentes.

## Onde colocar as cópias

Uma réplica no mesmo rack cai junto com o principal. A independência das falhas (capítulo 28) vem da distância: outra **zona** (prédio próximo, 1 a 2 ms, permite replicação síncrona) ou outra **região** (centenas de quilômetros, dezenas de ms, quase sempre assíncrona). Um arranjo comum:

```text
 Zona 1: principal ──síncrona──> Zona 2: réplica (assume em caso de falha)
     └───────assíncrona────────> Outra região: réplica (desastre) + backups
```

## Proteger o banco de nós mesmos

Muitas quedas não vêm do hardware, e sim da aplicação:

- **Esgotamento de conexões.** Cada conexão custa memória, e o banco tem um máximo. Trinta servidores com 20 conexões cada são 600. Use um **pool**, um conjunto limitado e reaproveitado, e faça a conta do total.
- **Consulta descontrolada.** Um relatório lê a tabela inteira e trava o resto. Defina um tempo limite por consulta e mande relatórios para uma réplica só deles (o capítulo 36 leva a ideia adiante).
- **Banco frio.** A réplica recém-promovida pode não ter na memória as páginas quentes (capítulo 12) e ficar lenta nos primeiros minutos. Atender leituras no dia a dia a mantém aquecida.
- **Migração que trava a tabela.** Teste com volume real antes.

```text
Decisão:  principal + réplica síncrona em outra zona + réplica assíncrona
          em outra região + PITR com restauração testada todo mês.
Porquê:   RPO de 1 minuto e RTO de 15 minutos definidos pelo negócio.
Custo:    três máquinas em vez de uma; escrita mais lenta; leituras em
          réplicas podem estar atrasadas.
```

> **Crescer não é dividir.** Réplicas e trocas automáticas protegem *um* banco, usado por *um* programa. Com dez serviços e dez bancos, este capítulo inteiro se repetiria dez vezes.

## Resumo

- RPO é quanto se pode perder; RTO, quanto se pode demorar.
- Backup protege de erros; réplica, de máquinas quebradas. Tenha ambos.
- Backup só existe depois de restaurado.
- Assíncrona é rápida e pode perder; síncrona não perde, mas espera.
- *Failover* exige maioria para evitar dois principais.
- Ler de réplica é aceitar atraso.
- Principal caiu antes de replicar? O dado pode estar no log em disco: decida entre esperar e promover.
- Um único banco recebe escritas por vez. A volta ao original é replicação inversa e troca planejada.
- Histórias divergentes se juntam por tipo de dado: copie fatos, some movimentos, leve conflitos a uma pessoa.
- Antes de abrir um substituto, salte os contadores e suspenda o que não pode conflitar.

## Para praticar

1. A empresa tem três réplicas e nenhum backup. O que pode dar errado?
2. Por que 4 votantes não são melhores que 3?
3. O backup é diário, às 3h, sem arquivamento de log. O banco se perde às 22h. Qual foi o RPO real?
4. Durante a emergência, o backup recebeu 200 pedidos. O original foi recuperado *por completo*, até o instante da queda. Um colega propõe: "voltamos para o original e redigitamos os 200". Que alternativa você oferece?

<details>
<summary>Respostas comentadas</summary>

1. Um apagamento acidental ou um defeito se propaga às três em instantes, sem versão anterior para onde voltar.
2. A maioria de 4 é 3, então só se tolera a perda de 1, o mesmo que com 3 votantes. Paga-se mais uma máquina sem ganhar tolerância. Com 5, toleram-se 2.
3. 19 horas de dados perdidos.
4. Manter o backup como principal, importar nele o que só o original tem (com cuidado para não repetir), refazer o original como réplica e, se for mesmo preciso, trocar de forma planejada. Voltar direto exige parar as vendas, e a redigitação cria números novos para pedidos que os clientes já receberam por e-mail.

</details>

## O problema que fica

As réplicas multiplicam a capacidade de *leitura*. Mas toda *escrita* ainda passa por um único principal, e cada réplica guarda o banco *inteiro*. A Feirinha virou plataforma nacional, com milhares de feiras. O que fazer quando as escritas, ou os dados, não cabem em uma máquina?

**Fontes:** *System Design Interview*, cap. 1 (replicação e promoção). Colisão de dados: *Fundamentals*, cap. 15. RPO/RTO, PITR, replicação síncrona, *split-brain*, *fencing*, *failback* e a junção de históricos são complemento, pois as obras de base tratam desses temas só de passagem. Cópias completas e incrementais: *Database Systems: The Complete Book*, cap. 17. Conexões: *The Hard Parts*, cap. 6.

---
[← 31. Cache e CDN](31-cache-e-cdn.md) · [Sumário](SUMARIO.md) · Próximo: [33. Particionamento →](33-particionamento.md)
