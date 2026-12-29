# 45. Evolução e migração: mudar um sistema que não pode parar

> **Vem do capítulo 44:** se, onde e de que tamanho cortar. **Do capítulo 25:** refatorar em passos pequenos e comparar o antigo com o novo. **Do capítulo 32:** a volta planejada. **Do capítulo 38:** canário e volta atrás.
> **Ao final você saberá:** escolher entre evoluir e reescrever, trocar uma peça por dentro ou por fora, mover dados com volta garantida, medir o progresso e terminar o que começou.

## Reescrever do zero?

"Este código é horrível. Em seis meses fazemos um novo, limpo." É a proposta mais sedutora da profissão, e uma das que mais falham. Por quê:

- O sistema antigo **continua mudando** enquanto o novo é feito. A linha de chegada anda.
- O código feio guarda **anos de casos estranhos** resolvidos. Boa parte da feiura *são* os casos.
- Nada é entregue até o fim, e o fim é **um grande dia** em que tudo pode falhar junto.

Às vezes vale: sistema pequeno, bem compreendido, ou tecnologia que deixará de funcionar. Fora disso, a pergunta útil é: *como chegar lá com o sistema no ar, entregando valor a cada passo, e podendo parar no meio?*

Vale para qualquer mudança grande, e não só para extrair serviços: trocar de banco, de fornecedor, de linguagem ou aposentar um sistema de vinte anos.

## Antes de mexer

1. **O motivo, com número.** "Modernizar" não é motivo. "Publicar leva três dias, e queremos um" é. Sem isso, não se sabe quando parar.
2. **O que existe.** Quem usa, quais integrações, que tarefas da madrugada, que planilhas? Os registros do capítulo 38 contam mais que a memória das pessoas. Sempre há um consumidor esquecido.
3. **O que pode morrer.** Uma parte considerável das funções antigas ninguém usa. É a migração mais barata que existe: *não migrar*.
4. **Uma rede de proteção.** Testes de caracterização (capítulo 25) em volta do que vai mudar.

## Trocar por fora: a figueira

A técnica mais conhecida se chama **figueira estranguladora** (*strangler fig*), planta que cresce ao redor da árvore até substituí-la:

```text
Etapa 1                 Etapa 2                     Etapa 3
Cliente                 Cliente                     Cliente
   |                       |                           |
[porteiro]              [porteiro]                  [porteiro]
   |                     /       \                   /   |   \
Monólito          Monólito    Notificações     Monólito Notif. Pagam.
```

1. Coloque um **porteiro** (*API gateway*) na frente. Tudo ainda vai para o monólito.
2. Escolha uma parte pequena, pouco arriscada e pouco acoplada. *Não comece pelos pagamentos.*
3. Construa o serviço e desvie primeiro 1% do tráfego, depois 10%, depois tudo. Se der errado, desfaça o desvio.
4. Apague o código antigo. Esta etapa é a mais esquecida, e sem ela você mantém dois sistemas.
5. Repita, ou pare.

Funciona quando dá para interceptar a chamada *na entrada*.

## Trocar por dentro: abstração temporária

E quando a peça está no meio do programa, chamada de quarenta lugares, como a biblioteca de cálculo de frete? Usa-se a **ramificação por abstração** (*branch by abstraction*):

```text
1.  40 lugares ──> frete antigo
2.  40 lugares ──> [interface Frete] ──> antigo
3.  40 lugares ──> [interface Frete] ──> antigo
                                    └──> novo (desligado por uma chave)
4.  40 lugares ──> [interface Frete] ──> novo      (o antigo ainda está lá)
5.  apaga-se o antigo; a interface fica só se ainda servir
```

Cada passo é publicável, e tudo acontece na linha principal do código, sem um ramo paralelo de três meses que ninguém consegue juntar depois. A chave de lançamento do capítulo 37 faz a troca, cliente a cliente.

Entre o novo e o antigo, mantenha uma **camada anticorrupção** (capítulo 16). Sem ela, os nomes e as manias do modelo velho entram no novo, e em um ano há dois sistemas velhos.

## Provar antes de trocar: execução em sombra

O novo recebe as mesmas requisições que o antigo, mas quem responde ao cliente é o antigo. As respostas são comparadas em silêncio:

```python
def frete_antigo(gramas, associado):
    valor = 1200 + gramas // 100 * 50
    if associado and gramas <= 2000:
        valor = 0
    return valor


def frete_novo(gramas, associado):
    if gramas > 30_000:
        raise ValueError("acima do limite")
    return 0 if associado else 1200 + gramas // 100 * 50


divergencias = {}


def cotar(gramas, associado):
    oficial = frete_antigo(gramas, associado)
    try:
        sombra = frete_novo(gramas, associado)
    except Exception as erro:  # a sombra nunca derruba o cliente
        sombra = f"erro: {erro}"
    if sombra != oficial:
        divergencias.setdefault((associado, str(sombra)), []).append((gramas, oficial))
    return oficial


pedidos = [(700, False), (700, True), (2500, True), (9000, True), (31_000, False), (1500, False)]
respostas = [cotar(*p) for p in pedidos]
print("clientes receberam:", respostas)
print(f"iguais: {len(pedidos) - sum(map(len, divergencias.values()))} de {len(pedidos)}")
for (associado, sombra), casos in divergencias.items():
    print(f"  associado={associado}, novo diz {sombra!r}; antigo dizia {casos}")
```

Saída:

```text
clientes receberam: [1550, 0, 2450, 5700, 16700, 1950]
iguais: 3 de 6
  associado=True, novo diz '0'; antigo dizia [(2500, 2450), (9000, 5700)]
  associado=False, novo diz 'erro: acima do limite'; antigo dizia [(31000, 16700)]
```

Duas regras que ninguém documentou apareceram: o frete grátis de associado só vale até 2 kg, e existem entregas acima de 30 kg. Quem decide se são regras ou defeitos é a Ana.

**Cuidado com os efeitos.** Só se executa em sombra o que *lê ou calcula*. Uma cobrança em sombra cobra duas vezes.

## Mover os dados

O código se troca com um desvio. Os dados são a parte difícil, porque continuam mudando durante a mudança. A sequência é sempre parecida com a do capítulo 33, *fotografia mais log*:

1. crie o destino;
2. copie o passado em lotes pequenos, retomáveis;
3. aplique as novidades continuamente, até a distância ser de segundos;
4. **compare**: contagens, somas e uma amostra linha a linha;
5. troque quem lê;
6. troque quem escreve;
7. mantenha a cópia no sentido inverso;
8. só então desligue a origem.

## Situação-problema: o serviço novo falhou, e agora?

> **A cena.** Pagamentos foi extraído e recebeu 100% do tráfego na segunda. Na quarta, um defeito grave. "Desfaçam o desvio!" Mas os pagamentos de dois dias estão só no banco *novo*, e o monólito não os conhece.

**O que acontece.** Desfazer o desvio volta o *código*, não os *dados*. É a mesma figura do capítulo 32, com o original e o substituto seguindo caminhos diferentes. Uma migração é um *failover* planejado, e merece um *failback* igualmente planejado.

**A teoria.** Uma mudança é reversível enquanto o lado antigo continuar **recebendo as novidades**. No instante em que ele para de receber, passou o ponto sem retorno, mesmo que ninguém tenha notado.

**A solução.** Avançar com um único dono das escritas em cada etapa e a cópia sempre indo para o outro lado:

| Etapa | Quem grava | Para onde se copia | Dá para voltar? |
|---|---|---|---|
| 1 | Monólito | → serviço novo | Sim, sem perda |
| 2 | Monólito; o novo responde *em sombra* e comparam-se as respostas | → serviço novo | Sim |
| 3 | **Serviço novo** | → **monólito** (cópia inversa) | Sim, porque o monólito está em dia |
| 4 | Serviço novo | – | **Não.** Só passe aqui com confiança |

A cópia inversa da etapa 3 é a que quase todos esquecem, e a que salvaria a quarta-feira.

**E gravar nos dois ao mesmo tempo?** Se a aplicação escreve nos dois bancos, um pode falhar e o outro não, e os dados divergem em silêncio. Prefira um dono e uma cópia derivada dele. O próximo capítulo mostra o mecanismo.

## Situação-problema: a migração que parou em 80%

> **A cena.** Dois anos atrás, a equipe começou a trocar o módulo de repasses. Oito das dez feiras grandes migraram. As duas restantes têm regras estranhas e "ficaram para depois". Hoje há dois módulos de repasse, toda mudança é feita duas vezes e quem conhecia o antigo saiu.

**O que acontece.** O ganho visível veio nos primeiros 80%. Os últimos 20% são difíceis, sem brilho, e a próxima prioridade já chegou. O estado provisório virou permanente, e ele é o **pior** dos três: custa mais que o antigo sozinho e mais que o novo sozinho.

**A teoria.** O custo de uma migração não está nas pontas, está no **meio**: dois modelos, duas rotinas, duas fontes de defeito. O valor só se realiza quando o antigo é *desligado*. Portanto, "quanto já foi para o novo" é a medida errada. A certa é **quanto falta para desligar**.

**A solução:**

1. **Comece por um caso difícil**, logo depois do primeiro fácil. Se o desenho novo não comporta a Feira do Lago, é melhor saber no primeiro mês.
2. **Meça o que falta** e mostre: consumidores do antigo, tabelas ainda lidas. A lista só encolhe, como no capítulo 17.
3. **Proíba uso novo do antigo**, com teste automático.
4. **Reserve o fim no plano.** Desligar é uma tarefa com dono e data, e não um "quando der".
5. **Negocie as exceções.** Às vezes, mudar a regra estranha das duas feiras custa um telefonema. Reproduzi-la custa dois meses.
6. **Se for mesmo desistir, desista por escrito:** volte os 80%, ou declare em um ADR que serão dois, com o motivo e o custo.

**O que custa.** Migrar é adiar outras coisas. Por isso, não mantenha duas grandes migrações ao mesmo tempo. Terminar uma vale mais que começar três.

## Desligar com cuidado

1. Bloqueie as escritas e observe por um tempo.
2. Bloqueie as leituras, de forma **reversível**. Alguém vai gritar. É o consumidor esquecido.
3. Espere um ciclo completo do negócio: há rotinas que só rodam no fechamento do mês, ou uma vez por ano.
4. Guarde uma cópia dos dados pelo prazo legal, e *só* por ele (capítulo 39).
5. Apague código, tabelas, credenciais, alarmes e desenhos.

```text
Decisão:  extrair Notificações, depois Pagamentos, com porteiro, sombra e
          cópia inversa. Uma migração por vez.
Porquê:   Notificações é pouco acoplada e ensina o caminho; Pagamentos tem
          o maior ganho de segurança.
Custo:    meses com dois caminhos; comparações a manter.
Pronto quando: a tabela antiga de pagamentos for apagada.
```

## Resumo

- Reescrever tudo de uma vez é a opção mais arriscada. Evolua com o sistema no ar.
- Motivo com número, inventário, e apague o que ninguém usa.
- Por fora, figueira com porteiro; por dentro, abstração temporária com chave.
- Sombra compara sem arriscar, e só para o que não tem efeito.
- Voltar o código não volta os dados: mantenha a cópia inversa até ter confiança.
- O meio do caminho é o estado mais caro. Meça o que falta para desligar.

## Para praticar

1. A equipe quer trocar de banco de dados e, "já que vamos mexer", mudar também o modelo das tabelas e a linguagem. O que você diz?
2. A comparação em sombra mostra 99,97% de respostas iguais em um milhão. Pode trocar?

<details>
<summary>Respostas comentadas</summary>

1. Uma mudança por vez. Se o resultado divergir, com três mudanças juntas não se sabe qual é a causa, e a volta atrás é das três. Banco primeiro, com o modelo igual. O modelo depois, se ainda valer a pena.
2. Depende de quais são os 300 diferentes. Se forem arredondamentos conhecidos e aceitos, sim. Se incluírem os três maiores repasses do mês, não. Agrupe as divergências por causa, e não olhe só a porcentagem.

</details>

## O problema que fica

Pagamentos virou um serviço, com banco próprio. Logo na primeira semana: "como faço o `JOIN` de pedidos com pagamentos?" e "o pedido foi salvo, mas o evento não saiu". Os dados foram separados. Agora precisamos aprender a viver com isso.

**Fontes:** a *strangler fig*, nome dado por Martin Fowler, é citada de passagem em *Fundamentals* e foi detalhada aqui. Padrões de decomposição: *The Hard Parts*, caps. 4 a 6. Ramificação por abstração, execução em sombra, os passos para desligar e as situações-problema são complemento.

---
[← 44. Do monólito aos serviços](44-do-monolito-aos-servicos.md) · [Sumário](SUMARIO.md) · Próximo: [46. Dados distribuídos →](46-dados-distribuidos.md)
