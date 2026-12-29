# 42. Sobrevivendo às falhas de rede

> **Vem dos capítulos 30 a 41:** muitas peças conversando por rede, e como observá-las, protegê-las e testá-las. **Do capítulo 4:** idempotência e a resposta que não chega. **Do capítulo 28:** peças em série enfraquecem o sistema.
> **Ao final você saberá:** as falácias da computação distribuída e as defesas essenciais: prazo, repetição, idempotência, disjuntor e limite de taxa.

## Oito coisas que não são verdade

Nos anos 1990, engenheiros da Sun Microsystems, com L. Peter Deutsch à frente, listaram suposições falsas que todos fazem sobre redes:

| Falácia | O que acontece de fato |
|---|---|
| A rede é confiável | Mensagens se perdem |
| A latência é zero | Uma chamada remota custa milhares de vezes mais que uma local |
| A banda é infinita | 500 KB × 2.000 vezes por segundo = 1 GB/s |
| A rede é segura | Cada ponto de entrada é uma porta a proteger |
| A topologia não muda | Alguém "só" trocou um roteador às 2h da manhã |
| Há um só administrador | Há vários, e nem todos avisam |
| Transportar é de graça | Rede e equipamentos custam dinheiro |
| A rede é homogênea | Equipamentos distintos, comportamentos distintos |

A diferença fundamental é esta. Uma chamada local tem dois resultados: funcionou ou falhou. Uma chamada remota tem **três**: funcionou, falhou ou ***não sei***. O resto do capítulo trata do terceiro.

### Falha parcial

Um programa só costuma cair inteiro. Um sistema distribuído quebra **em pedaços**: a busca caiu, o pagamento está lento, o resto funciona. É a **falha parcial**, e ela passa a ser o estado *normal*. Com 30 peças, quase sempre há alguma com problema.

Daqui até o fim do livro, seis ideias sustentam todas as outras. Quando uma solução parecer complicada, procure qual delas está em jogo:

| Ideia | Em uma frase | Onde nasceu | Onde sustenta |
|---|---|---|---|
| **Latência** | Cada ida custa, e as idas se somam | 28 | Granularidade (44), junções entre serviços (46) |
| **Falha parcial** | Uma peça cai, e as outras precisam seguir | Aqui | Tudo |
| **Prazo** | Esperar tem limite | Aqui | Sagas (47), funções (49) |
| **Repetição** | Tentar de novo, com juízo | Aqui | Mensagens (43), caixa de saída (46) |
| **Idempotência** | Repetir não dobra o efeito | 4 | Mensagens (43), sagas (47), releitura de eventos (48) |
| **Observabilidade** | Seguir um caso por todas as peças | 28 e 38 | Qualquer investigação |

## Defesa 1: prazo

O serviço de pagamento trava e não responde. Sem prazo, nosso servidor espera. Outro cliente compra, e mais uma linha de execução fica esperando. Em minutos *todas* estão paradas e a Feirinha inteira cai, vitrine incluída, por causa de um pagamento lento.

**Lento é pior que morto.** Quem morreu recusa a conexão na hora; quem está lento prende você.

> Toda chamada pela rede precisa de um **prazo** (*timeout*). Sem exceção.

De quanto? Olhe o p99 da chamada (capítulo 28) e dê uma folga. Se o p99 é 800 ms, 2 segundos é razoável; 60, um padrão comum em bibliotecas, não é.

## Defesa 2: repetir com juízo

Muitas falhas são passageiras, e tentar de novo resolve. Mas repetir sem cuidado agrava o problema: um serviço sobrecarregado passa a receber o triplo de chamadas. Três cuidados:

1. **Recuo exponencial:** espere 1 s, depois 2 s, depois 4 s.
2. **Sorteio** (*jitter*): some um tempo aleatório. Sem isso, mil clientes que falharam juntos voltam juntos.
3. **Limite:** poucas tentativas, e só para erros que podem passar (prazo esgotado, `503`). Repetir um `400` é inútil.

E repita em *uma* camada só. Se três camadas repetem 3 vezes cada, uma falha vira 27 chamadas.

## Defesa 3: idempotência

Estourou o prazo da cobrança. O cartão foi cobrado? *Não sei.* Se repetir, posso cobrar em dobro. Se não repetir, posso não cobrar.

A saída é tornar a repetição inofensiva. O cliente gera uma **chave de idempotência**, única por *intenção de compra*, e a envia em todas as tentativas. O servidor lembra as chaves que já processou:

```python
class ServicoDePagamento:
    def __init__(self):
        self.processadas = {}
        self.total_cobrado = 0

    def cobrar(self, chave, valor):
        if chave in self.processadas:
            return self.processadas[chave]  # mesma resposta, sem cobrar de novo
        self.total_cobrado += valor
        self.processadas[chave] = {"status": "aprovado", "valor": valor}
        return self.processadas[chave]


class RedeRuim:
    """Entrega o pedido, mas perde as duas primeiras respostas."""

    def __init__(self, servico):
        self.servico = servico
        self.respostas_a_perder = 2

    def cobrar(self, chave, valor):
        resposta = self.servico.cobrar(chave, valor)
        if self.respostas_a_perder > 0:
            self.respostas_a_perder -= 1
            raise TimeoutError
        return resposta


def cobrar_com_repeticao(rede, chave, valor, tentativas=4):
    for n in range(tentativas):
        try:
            return rede.cobrar(chave, valor)
        except TimeoutError:
            espera = 2**n  # na vida real: time.sleep(espera + sorteio)
            print(f"  tentativa {n + 1}: sem resposta, esperar ~{espera}s")
    raise RuntimeError("desisto: deixar para conferência posterior")


servico = ServicoDePagamento()
print(cobrar_com_repeticao(RedeRuim(servico), chave="compra-beto-001", valor=4500))
print("Total cobrado:", servico.total_cobrado)
```

Saída:

```text
  tentativa 1: sem resposta, esperar ~1s
  tentativa 2: sem resposta, esperar ~2s
{'status': 'aprovado', 'valor': 4500}
Total cobrado: 4500
```

O serviço recebeu três pedidos e cobrou uma vez. Isso também resolve o duplo clique do capítulo 5.

Um cuidado ao fazer de verdade: verificar a chave e registrar a cobrança têm de ser atômicos, ou duas tentativas simultâneas passam juntas. Uma restrição de unicidade no banco resolve; é o remédio 1 do capítulo 10.

> Repetição sem idempotência é perigosa. Com idempotência, "não sei" deixa de assustar: basta perguntar de novo.

## Defesa 4: disjuntor

O pagamento está fora há 10 minutos. Cada cliente ainda espera 2 segundos de prazo, vezes três tentativas, para receber um erro previsível. Melhor fazer como o disjuntor de casa, que desarma antes de o fio queimar:

```text
              muitas falhas
   FECHADO ───────────────────> ABERTO  (recusa na hora, sem chamar)
      ^                           |
      | teste deu certo           | passou um tempo
      |                           v
      └────────────────────── MEIO-ABERTO  (deixa passar uma, para testar)
                                  |
                                  └── teste falhou: volta para ABERTO
```

```python
class Disjuntor:
    def __init__(self, limite, espera, relogio):
        self.limite, self.espera, self.relogio = limite, espera, relogio
        self.falhas, self.aberto_desde = 0, None

    def chamar(self, funcao):
        if self.aberto_desde is not None:
            if self.relogio() - self.aberto_desde < self.espera:
                return "recusado na hora"
        try:
            resultado = funcao()
        except TimeoutError:
            self.falhas += 1
            if self.falhas >= self.limite:
                self.aberto_desde = self.relogio()
            return "falhou após esperar"
        self.falhas, self.aberto_desde = 0, None
        return resultado


agora = 0
no_ar = False


def pagamento():
    if not no_ar:
        raise TimeoutError
    return "aprovado"


disjuntor = Disjuntor(limite=3, espera=30, relogio=lambda: agora)
for agora in (0, 1, 2, 3, 4):
    print(f"t={agora:>2}s {disjuntor.chamar(pagamento)}")
no_ar = True
for agora in (20, 35, 36):
    print(f"t={agora:>2}s {disjuntor.chamar(pagamento)}")
```

Saída:

```text
t= 0s falhou após esperar
t= 1s falhou após esperar
t= 2s falhou após esperar
t= 3s recusado na hora
t= 4s recusado na hora
t=20s recusado na hora
t=35s aprovado
t=36s aprovado
```

Reconheceu o desenho? É um Proxy (capítulo 21), que decide se repassa a chamada, com um State (capítulo 22) por dentro.

Dois ganhos: não prendemos nossos recursos e damos *sossego* ao serviço que tenta se recuperar. O custo está em t=20: o serviço já havia voltado e ainda recusamos.

## Defesa 5: degradar com elegância

Com o disjuntor aberto, o que mostrar? Depende do quanto a peça importa:

| Peça fora do ar | Resposta |
|---|---|
| Recomendações | Mostrar os mais vendidos, ou nada |
| Avaliações | Esconder a seção |
| Busca | Navegar por categorias |
| Pagamento | "Pedido reservado por 30 min; avisaremos quando puder pagar" |

Complementa a ideia o **anteparo** (*bulkhead*), nome dos compartimentos estanques de um navio: reserve recursos separados para cada dependência. Se o pagamento só pode ocupar 20 conexões, seu travamento não afoga a vitrine.

## Defesa 6: limitar a entrada

As defesas anteriores nos protegem de *quem chamamos*. Falta nos proteger de *quem nos chama*: um robô, um parceiro com defeito, um ataque. O **limitador de taxa** recusa o excesso com `429 Too Many Requests`.

O algoritmo mais popular é o **balde de fichas**: o balde comporta X fichas e recebe Y por segundo; cada pedido gasta uma; sem ficha, recusa.

```python
class BaldeDeFichas:
    def __init__(self, capacidade, por_segundo):
        self.capacidade, self.por_segundo = capacidade, por_segundo
        self.fichas, self.ultimo = capacidade, 0

    def permitir(self, agora):
        novas = (agora - self.ultimo) * self.por_segundo
        self.fichas = min(self.capacidade, self.fichas + novas)
        self.ultimo = agora
        if self.fichas >= 1:
            self.fichas -= 1
            return True
        return False


balde = BaldeDeFichas(capacidade=4, por_segundo=2)
for segundo, chegadas in [(0, 6), (1, 3), (5, 6)]:
    respostas = ["200" if balde.permitir(segundo) else "429" for _ in range(chegadas)]
    print(f"t={segundo}s:", " ".join(respostas))
```

Saída:

```text
t=0s: 200 200 200 200 429 429
t=1s: 200 200 429
t=5s: 200 200 200 200 429 429
```

A capacidade permite *rajadas* curtas, normais em gente navegando; a reposição limita a *média*. Com vários servidores, o contador precisa ficar num armazenamento compartilhado, pelo motivo do capítulo 30.

## Situação-problema: o pagamento aprovado depois que a reserva venceu

> **A cena.** Beto reserva o A12 às 10h00, com 10 minutos de prazo. Paga às 10h09. A operadora demora, e a aprovação chega às 10h11. Nesse intervalo, Carla reservou o A12.

**O que acontece.** Dois relógios correm sem se conhecer: o da reserva e o do pagamento. A operadora não sabe do nosso prazo, e uma cobrança enviada não pode ser "desenviada".

**A solução** combina várias defesas:

- **Prazos coerentes.** O prazo mostrado ao cliente deve ser *menor* que o da reserva: 10 minutos na tela, 12 no banco. A folga absorve a demora.
- **Estender ao iniciar o pagamento.** Quando Beto clica em "Pagar", o backend renova a reserva por mais alguns minutos, com `WHERE reservado_por = 'beto'`.
- **Conferir ao confirmar.** Se mesmo assim o assento mudou de dono, o `UPDATE` altera 0 linhas. Então: devolver o dinheiro e avisar.
- **Autorizar em vez de cobrar.** Bloquear o valor e só capturar depois de confirmar o assento torna a devolução quase invisível (capítulo 47).

As duas primeiras tornam o caso *raro*; as duas últimas o tornam *correto*. Reduzir a frequência não dispensa tratar.

## Situação-problema: a mesma chave, duas histórias

> **A cena.** A chave de idempotência funciona. Aí surgem três casos estranhos: (1) duas tentativas com a mesma chave chegam *juntas*; (2) a mesma chave chega com um *valor diferente*; (3) o servidor caiu *entre* cobrar na operadora e gravar o resultado.

**A solução** é dar estados à chave, em vez de só "existe" ou "não existe":

| Caso | Tratamento |
|---|---|
| (1) Juntas | A primeira grava a chave como `em andamento` (com `UNIQUE`). A segunda não processa: responde "ainda em andamento" |
| (2) Conteúdo diferente | Guardar um resumo do pedido junto da chave. Se diferir, recusar: é um defeito de quem chama |
| (3) Queda no meio | A chave fica presa em `em andamento`. Na retomada, *perguntar à operadora* pelo identificador que enviamos antes de cobrar de novo |

O caso 3 só tem solução se gravamos a intenção **antes** de chamar a operadora e se ela aceita um identificador nosso. É o teste da queda (capítulo 6) aplicado a uma chamada externa: *anote, chame, registre o resultado*.

## Situação-problema: o banco volta e cai de novo

> **A cena.** O banco ficou 5 minutos fora. Ao voltar, morre em 10 segundos. Religam, e ele morre outra vez.

**O que acontece.** Durante a parada, a demanda se acumulou: clientes recarregando, servidores repetindo, tarefas atrasadas. O banco volta com a memória fria, sem nada em cache, e recebe tudo ao mesmo tempo. Fica lento, os prazos estouram, *todos repetem*, e a carga cresce. A causa original já passou, mas o sistema não consegue sair do buraco. É uma **falha metaestável**, em que o próprio esforço de recuperação mantém a queda.

**A solução.** Reduzir a carga *abaixo* do normal para depois subir aos poucos: abra a entrada em 10%, 30%, 100% (o balde de fichas serve bem), mantenha os disjuntores deixando passar poucos testes, pause tarefas adiáveis e descarte pedidos velhos, cujo cliente já foi embora.

## Como testar

Falha de rede não se espera acontecer: provoca-se. Troque a dependência por um dublê que **demora**, que **falha**, que **responde duas vezes** e, o mais importante, que **executa e perde a resposta**. Para cada um, confira uma invariante, como "no máximo uma cobrança por pedido". Em ambiente de teste, desligue peças de verdade e veja se a vitrine continua no ar.

## Antes de dividir: a lista mínima

Dividir o sistema multiplica as chamadas pela rede. Só siga para os próximos capítulos, na vida real, com isto pronto *no monólito*:

- [ ] toda chamada externa tem prazo, e a repetição está em uma camada só;
- [ ] toda operação que grava aceita ser repetida;
- [ ] um identificador de correlação atravessa todas as peças (capítulo 38);
- [ ] há alarme por sintoma e volta atrás testada (capítulo 38);
- [ ] os contratos têm verificação automática (capítulo 41);
- [ ] cada chamada diz quem a faz (capítulo 39);
- [ ] sabe-se o que o cliente vê quando cada dependência some.

Tudo isso já melhora o sistema de hoje. Se a lista parecer cara demais, essa é a resposta sobre dividir.

## Resumo

- Uma chamada remota tem três resultados: sim, não e não sei.
- Prazo em toda chamada. Lento é pior que morto.
- Repita com recuo, sorteio e limite, e em uma só camada.
- Idempotência torna a repetição segura.
- Disjuntor evita insistir em quem caiu; anteparo contém o estrago.
- Decida de antemão o que mostrar quando cada peça faltar.
- Para chamadas externas: anote a intenção, chame, registre o resultado; na dúvida, pergunte.
- Depois de uma queda, reabra aos poucos.

## Para praticar

1. Quais operações podem ser repetidas sem chave de idempotência: (a) `GET /produtos`; (b) "definir quantidade = 3"; (c) "somar 1 à quantidade"?
2. Um serviço chama outro com prazo de 5 s, e este chama um terceiro com prazo de 10 s. O que há de errado?

<details>
<summary>Respostas comentadas</summary>

1. (a) e (b). A (c) soma de novo a cada repetição.
2. O primeiro desiste em 5 s, mas o segundo continua trabalhando até 10 s para ninguém. Os prazos devem *diminuir* à medida que se desce na cadeia.

</details>

## O problema que fica

Todas essas defesas supõem que alguém está *esperando a resposta*. Mas o cliente precisa mesmo esperar o e-mail de confirmação sair? E se, em vez de telefonar, deixássemos um bilhete?

**Fontes:** *Fundamentals*, cap. 9 (falácias); *System Design Interview*, cap. 4 (limitador) e cap. 10. Disjuntor, anteparo, recuo e chave de idempotência são detalhados aqui como complemento.

---
[← 41. Estratégia de testes](41-estrategia-de-testes.md) · [Sumário](SUMARIO.md) · Próximo: [43. Mensagens e eventos →](43-mensagens-e-eventos.md)
