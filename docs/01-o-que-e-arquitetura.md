# 1. O que é arquitetura de software

> **Pré-requisito:** saber o básico de programação. Nada além disso.
> **Ao final você saberá:** o que torna uma decisão "arquitetural", o que é um trade-off e por que não existe arquitetura certa sem contexto.

## Uma feira que quer virar site

Ana organiza uma feira de produtores locais: queijo, mel, hortaliças, pão. Ela quer vender pela internet. O pedido dela cabe em uma frase:

> "O cliente vê os produtos, monta uma cesta, paga, e o produtor separa o pedido."

E há um plano para mais tarde: uma vez por ano acontece o **Festival da Feirinha**, um show com lugares marcados, e ela quer vender os ingressos pelo mesmo site.

Vamos chamar o sistema de **Feirinha** e acompanhá-lo até o fim do livro. Ele começa com uma pessoa usando e termina com milhares. Cada capítulo parte de um problema que o capítulo anterior deixou aberto.

## Duas perguntas sobre todo sistema

A frase da Ana descreve **o que** o sistema faz: listar produtos, montar cesta, cobrar. São os *requisitos funcionais*.

Ela não disse nada sobre **como o sistema precisa se comportar**:

- Quantas pessoas vão comprar ao mesmo tempo?
- Se o site cair no sábado de manhã, qual é o prejuízo?
- Com que frequência as regras vão mudar?
- Quem pode ver os dados de pagamento?

Essas são as **características de arquitetura**. Dois sistemas com funções idênticas podem exigir construções muito diferentes por causa delas. Uma barraca e um supermercado vendem o mesmo tomate, mas ninguém projeta os dois prédios do mesmo jeito.

As que mais aparecem neste livro:

| Característica | Pergunta que ela responde | Na Feirinha |
|---|---|---|
| **Disponibilidade** | O sistema está no ar quando preciso? | O site abre no sábado de manhã? |
| **Escalabilidade** | Aguenta mais gente sem piorar? | 50 clientes ou 50 mil? |
| **Desempenho** | Responde rápido? | A lista de produtos abre em menos de 1 segundo? |
| **Tolerância a falhas** | Se uma parte quebra, o resto continua? | Se o e-mail falhar, a venda ainda acontece? |
| **Consistência** | Todos veem a mesma verdade? | Dois clientes podem comprar o último queijo? |
| **Manutenibilidade** | É fácil mudar? | Quanto custa criar o cupom de desconto? |
| **Segurança** | Só quem pode, acessa? | Um produtor vê os pedidos de outro? |

## Arquitetura e design

Todo sistema envolve muitas decisões. Quais delas são *de arquitetura*? Um teste prático: **quanto custa voltar atrás?**

- Renomear uma função: minutos. É *design* de código.
- Trocar a biblioteca que formata datas: horas. Ainda é design.
- Dividir um banco de dados em cinco: meses, com risco de perder dados. É **arquitetura**.

A fronteira não é nítida, e tudo bem. O valor do teste é dizer onde gastar atenção. Decisão barata de desfazer se toma rápido. Decisão cara merece análise.

## Tudo é trade-off

*Trade-off* é uma troca: para ganhar uma coisa, você cede outra. Richards e Ford transformam essa ideia na primeira lei da arquitetura de software: **tudo em arquitetura é um trade-off**. E completam: se você acha que encontrou algo sem trade-off, provavelmente ainda não o identificou.

Um exemplo. Ana pergunta: "podemos guardar uma cópia da lista de produtos na memória, para o site abrir mais rápido?"

- **Ganho:** a página abre mais rápido.
- **Custo:** se o produtor muda o preço, a cópia fica desatualizada por um tempo.

É bom ou ruim? Para a foto do queijo, tanto faz se ela demorar um minuto para atualizar. Para o preço na hora de cobrar, é inaceitável. **A mesma técnica é certa num ponto e errada em outro do mesmo sistema.** Por isso a resposta mais honesta em arquitetura costuma ser "depende", desde que venha acompanhada de *depende de quê*.

### O navio que queria ser tudo

*Fundamentals of Software Architecture* conta a história do **Vasa**, navio de guerra sueco construído entre 1626 e 1628. Na época, navios transportavam tropas ou carregavam canhões. O rei quis os dois, com dois conveses e canhões enormes. Pesado no topo, o navio tombou e afundou logo na viagem inaugural.

O equivalente em software é exigir que o sistema seja, ao mesmo tempo, o mais rápido, o mais seguro, o mais flexível e o mais barato. Cada característica extra complica o projeto. **Escolha poucas, as que realmente importam**, normalmente três.

Para a Feirinha, no primeiro dia, Ana escolhe:

1. **Simplicidade e baixo custo**: há uma pessoa programando.
2. **Manutenibilidade**: as regras vão mudar toda semana.
3. **Consistência no pagamento e no estoque**: não se vende o mesmo queijo duas vezes.

Repare no que ficou de fora: escala para milhões. Se um dia for preciso, mudaremos, e boa parte deste livro é sobre como mudar.

## Situação-problema: dois pedidos que se contradizem

Ao longo do livro, seções como esta apresentam uma cena concreta, mostram por que ela é difícil, explicam a teoria e só então a solução. A primeira não tem código.

> **A cena.** Ana define duas regras para o Festival: "o site **nunca** pode parar de vender" e "o mesmo assento **nunca** pode ser vendido duas vezes". No dia da venda, o computador que guarda a lista de assentos fica inacessível por 10 minutos.

**Por que é difícil.** Durante esses 10 minutos, as duas regras não cabem juntas. Se continuar vendendo sem consultar a lista, pode vender o A12 duas vezes. Se parar, quebrou a primeira regra. Nenhuma tecnologia elimina a escolha; o máximo que ela faz é encurtar os 10 minutos.

**A teoria.** Toda regra do tipo "nunca aconteça X" é uma regra de **segurança** (*safety*). Toda regra do tipo "sempre acabe acontecendo Y" é uma regra de **progresso** (*liveness*). Quando algo quebra, costuma ser preciso suspender uma para manter a outra. Decidir *qual* é papel do negócio, e tem de ser antes do incidente.

**A solução.** Perguntar quanto custa violar cada uma. Dez minutos sem vender: alguns clientes voltam depois. Dois donos do mesmo assento: briga na porta, reembolso, reportagem ruim. Ana escolhe *parar de vender o assento marcado*, mas manter no ar a página do show. A disponibilidade é sacrificada só onde a regra exige.

Guarde o método, porque ele se repete até o fim:

1. O que pode dar errado, passo a passo?
2. Qual regra não pode ser violada de jeito nenhum?
3. Quem é a autoridade que decide?
4. O que sacrificamos para isso?

## O porquê importa mais que o como

A segunda lei dos mesmos autores: **o porquê é mais importante que o como**. Olhando um sistema pronto, você descobre *como* ele funciona. Dificilmente descobre *por que* foi feito assim. Sem o porquê, a próxima pessoa repete erros já cometidos ou desfaz algo que era necessário.

Um bom hábito é anotar, a cada decisão importante, três linhas:

```text
Decisão:  usar um único banco de dados.
Porquê:   há uma pessoa na equipe; estoque e pagamento precisam bater sempre.
Custo:    se o banco cair, tudo cai.
```

Vamos usar esse formato em vários capítulos. No capítulo 3 ele vira um documento de verdade.

## Resumo

- Requisitos funcionais dizem o que o sistema faz; características de arquitetura dizem como ele se comporta.
- Decisão de arquitetura é a que custa caro para desfazer.
- Todo ganho tem um custo. Procure o custo antes de comemorar o ganho.
- Escolha poucas características prioritárias.
- Quando duas regras "nunca" e "sempre" colidem, o negócio decide antes qual cede.
- Registre o porquê.

## Para praticar

1. Um aplicativo de banco e um de memes permitem "postar algo e ver depois". Que características você priorizaria em cada um?
2. Alguém propõe: "vamos usar a tecnologia X, ela só tem vantagens". O que você responde?

<details>
<summary>Respostas comentadas</summary>

1. Banco: consistência e segurança. É melhor ficar fora do ar por um minuto que mostrar saldo errado. Memes: disponibilidade e desempenho. Se uma curtida demora a aparecer, ninguém se machuca.
2. "Então ainda não encontramos a desvantagem." Pergunte por custo, curva de aprendizado, o que acontece quando falha e como se sai dela depois.

</details>

## O problema que fica

A Ana resumiu o pedido em uma frase e escolheu três prioridades quase por instinto. Foi sorte? Antes de desenhar qualquer coisa, precisamos saber descobrir o problema: o que perguntar, a quem e como saber que deu certo.

**Fontes:** *Fundamentals of Software Architecture*, caps. 1, 2, 4 e 5; *The Hard Parts*, cap. 1.

---
[Sumário](SUMARIO.md) · Próximo: [2. Requisitos e atributos de qualidade →](02-requisitos-e-atributos-de-qualidade.md)
