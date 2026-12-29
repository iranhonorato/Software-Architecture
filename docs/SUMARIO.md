# Sumário e guia de leitura

**Da feira à nuvem** acompanha um só sistema, a **Feirinha**, de um servidor até um sistema distribuído. Cada capítulo resolve um problema deixado pelo anterior e termina com o seguinte.

**Primeira leitura? Siga de 1 a 41**, usando o link "Próximo" no fim de cada capítulo. Tem um objetivo específico ou pouco tempo? Veja as [rotas](#rotas-de-leitura).

## A ordem

### Parte I – As peças
*Ao terminar: você explica o que acontece entre o clique e a resposta.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 1 | [O que é arquitetura de software](01-o-que-e-arquitetura.md) | O que decidir primeiro? | – |
| 2 | [A viagem de uma requisição](02-a-viagem-de-uma-requisicao.md) | O que acontece depois do Enter? | 1 |
| 3 | [Frontend](03-frontend.md) | Como lidar com o que o cliente vê e não controlamos? | 2 |
| 4 | [Backend](04-backend.md) | Quem decide, e em que ordem? | 3 |
| 5 | [Banco de dados](05-banco-de-dados.md) | Onde guardar o que não pode sumir? | 4 |

### Parte II – O banco de dados por dentro
*Ao terminar: você modela, consulta, protege disputas e sabe por que uma consulta está lenta.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 6 | [Modelagem](06-modelagem.md) | Que tabelas criar, e como saber que estão certas? | 5 |
| 7 | [SQL na prática](07-sql-na-pratica.md) | Como perguntar sem receber uma resposta errada? | 5, 6 |
| 8 | [Transações e concorrência](08-transacoes-e-concorrencia.md) | Como vender o último queijo uma vez só? | 5, 7 |
| 9 | [Concorrência por dentro](09-concorrencia-por-dentro.md) | Como o banco sabe que a mistura deu certo? | 8 |
| 10 | [Armazenamento e índices](10-armazenamento-e-indices.md) | Como achar uma linha entre milhões? | 5, 9 |
| 11 | [Plano de consulta](11-plano-de-consulta.md) | Quem escolhe o caminho, e por que erra? | 7, 10 |
| 12 | [Log e recuperação](12-log-e-recuperacao.md) | Como sobreviver à queda de energia? | 8, 10 |

### Parte III – O código por dentro
*Ao terminar: você organiza um monólito em módulos, conhece os principais design patterns e os estilos de uma unidade só, e sabe quando não usá-los.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 13 | [O monólito](13-monolito.md) | O que é, e como o código vira lama? | 4, 5, 8 |
| 14 | [O monólito modular](14-monolito-modular.md) | Por onde fatiar, e quem manda em quê? | 4 a 8, 13 |
| 15 | [Princípios de design](15-principios-de-design.md) | Como mudar uma regra sem mexer em dez lugares? | 4, 13, 14 |
| 16 | [O que são design patterns](16-o-que-sao-design-patterns.md) | Alguém já resolveu isto antes? | 15 |
| 17 | [Padrões criacionais](17-padroes-criacionais.md) | Quem decide qual objeto criar? | 8, 15, 16 |
| 18 | [Padrões estruturais](18-padroes-estruturais.md) | Como encaixar peças que não combinam? | 15, 17 |
| 19 | [Padrões comportamentais I: decidir](19-padroes-comportamentais-decidir.md) | Como escolher o que fazer sem escadas de `if`? | 8, 15, 17, 18 |
| 20 | [Padrões comportamentais II: conversar](20-padroes-comportamentais-conversar.md) | Como avisar sem conhecer? | 8, 9, 14, 18, 19 |
| 21 | [Padrões de aplicação](21-padroes-de-aplicacao.md) | Onde mora a regra, e quem dá o `COMMIT`? | 4, 5, 8, 15, 18 |
| 22 | [Usando padrões com critério](22-usando-padroes.md) | Qual padrão, quando, e quando nenhum? | 15 a 21 |
| 23 | [Estilos de uma unidade só](23-estilos-de-uma-unidade.md) | Camadas, pipeline ou microkernel? | 4, 13, 14, 15, 19, 21 |

### Parte IV – Crescer sem cair
*Ao terminar: você dimensiona, replica, particiona e escolhe bancos com critério.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 24 | [Medindo o sistema](24-medindo-o-sistema.md) | Vai aguentar sábado? | 8, 14 |
| 25 | [Escalando a aplicação](25-escalando-a-aplicacao.md) | Um servidor não basta | 4, 8, 24 |
| 26 | [Cache e CDN](26-cache-e-cdn.md) | A mesma pergunta, mil vezes | 8, 25 |
| 27 | [Resiliência do banco de dados](27-resiliencia-do-banco.md) | E se o banco sumir? | 12, 24, 26 |
| 28 | [Particionamento](28-particionamento.md) | Não cabe em uma máquina | 10, 11, 27 |
| 29 | [Consistência](29-consistencia.md) | As cópias discordam | 26, 27, 28 |
| 30 | [Tipos de banco](30-tipos-de-banco.md) | O relacional é sempre a resposta? | 5, 10, 28, 29 |
| 31 | [Dados analíticos](31-dados-analiticos.md) | Perguntas que atravessam tudo | 7, 10, 11, 30 |
| 32 | [O monólito no limite](32-monolito-no-limite.md) | Até onde ir sem dividir? | 8, 13, 14, 24 a 27 |

### Parte V – Dividir para continuar
*Ao terminar: você decide se, onde e como dividir um sistema, e convive com as consequências.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 33 | [Falhas de rede](33-falhas-de-rede.md) | A resposta não veio. E agora? | 2, 24, 32 |
| 34 | [Mensagens e eventos](34-mensagens-e-eventos.md) | Por que o cliente espera o e-mail sair? | 33 |
| 35 | [Do monólito aos serviços](35-do-monolito-aos-servicos.md) | As equipes se atropelam | 13, 14, 32, 33, 34 |
| 36 | [Dados distribuídos](36-dados-distribuidos.md) | Cada serviço com seu banco | 29, 31, 34, 35 |
| 37 | [Sagas](37-sagas.md) | Não há `ROLLBACK` que alcance todos | 9, 12, 33, 34, 36 |
| 38 | [Arquitetura orientada a eventos](38-arquitetura-orientada-a-eventos.md) | E se os eventos fossem o centro? | 12, 34, 36, 37 |
| 39 | [Outros estilos distribuídos](39-outros-estilos-distribuidos.md) | Microsserviços, SOA, espaço e funções: o que cada um cobra? | 26 a 29, 33 a 38 |
| 40 | [Escolhendo um estilo](40-escolhendo-um-estilo.md) | E o nosso, qual é? | 1, 13, 14, 23, 32, 35, 38, 39 |
| 41 | [Decidindo](41-decidindo.md) | Como decidir bem e lembrar o porquê | Todos |

**Consulta:** [Glossário](glossario.md), com o capítulo em que cada termo é explicado.

## Rotas de leitura

As rotas pulam capítulos, mas mantêm a ordem. Se um termo faltar, o glossário indica onde ele aparece.

| Se você quer... | Leia |
|---|---|
| **O essencial** para construir um sistema sólido | 1 → 2 → 4 → 5 → 6 → 8 → 13 → 14 → 25 → 26 → 27 |
| **Só bancos de dados**, do zero ao avançado | 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 27 → 28 → 29 → 30 → 31 |
| **Design patterns** e código fácil de mudar | 4 → 13 → 14 → 15 → 16 → 17 → 18 → 19 → 20 → 21 → 22 |
| **Monólito**, do básico ao limite | 4 → 5 → 8 → 13 → 14 → 23 → 24 → 25 → 27 → 32 |
| **Comparar arquiteturas** | 1 → 4 → 13 → 14 → 23 → 32 → 33 → 34 → 35 → 38 → 39 → 40 → 41 |
| **Resolver lentidão** | 7 → 10 → 11 → 24 → 26 → 31 |
| **Não perder dados** | 8 → 12 → 27 → 29 → 36 |
| **Entender microsserviços** (já conhecendo bancos) | 13 → 14 → 24 → 29 → 33 → 34 → 35 → 36 → 37 → 38 → 39 → 40 → 41 |
| **Preparar-se para entrevistas de projeto** | 24 → 25 → 26 → 27 → 28 → 29 → 30 → 33 → 34 → 41 |

Na primeira passagem, os capítulos **9, 11 e 12** podem ser lidos só até o primeiro exemplo e retomados depois: explicam *por que* funciona o que o 8 e o 10 ensinam a usar. Os capítulos **17 a 20** são um catálogo: leia os problemas e as tabelas, e volte aos detalhes quando a dor aparecer. O 21 e as situações-problema do 19 e do 20 usam transações (capítulo 8).

## Índice de situações-problema

Para voltar a um caso concreto. Em negrito, as três centrais do livro.

### Disputas: todos ao mesmo tempo

| A pergunta | Cap. |
|---|---|
| 500 cliques juntos: quem chegou primeiro? | [2](02-a-viagem-de-uma-requisicao.md) |
| A tela mostra livre um assento já vendido | [3](03-frontend.md) |
| Dois cadastros com o mesmo e-mail | [5](05-banco-de-dados.md) |
| **500 pessoas disputam um assento: como vender uma vez só?** | [8](08-transacoes-e-concorrencia.md) |
| A cota estourou, embora todas as linhas lidas estivessem travadas | [9](09-concorrencia-por-dentro.md) |
| *Deadlocks* que só aparecem na hora do pico | [9](09-concorrencia-por-dentro.md) |
| A repetição automática mandou três e-mails | [9](09-concorrencia-por-dentro.md) |
| Cupom de 100 usos usado 108 vezes | [14](14-monolito-modular.md) |
| O cliente que viu os pedidos de outro | [17](17-padroes-criacionais.md) |
| O pedido cancelado que foi entregue | [19](19-padroes-comportamentais-decidir.md) |
| A trava que falha com dois servidores | [25](25-escalando-a-aplicacao.md) |
| Dois datacenters isolados vendendo o mesmo assento | [29](29-consistencia.md) |
| Reservar assentos em um banco em memória | [30](30-tipos-de-banco.md) |

### Quedas e recuperação

| A pergunta | Cap. |
|---|---|
| O servidor morre no meio do pedido | [4](04-backend.md) |
| "Confirmado" que sumiu na falta de energia | [12](12-log-e-recuperacao.md) |
| Uma página gravada pela metade | [12](12-log-e-recuperacao.md) |
| O disco encheu de log | [12](12-log-e-recuperacao.md) |
| O e-mail fora do ar que cancelou as vendas | [20](20-padroes-comportamentais-conversar.md) |
| **O principal cai antes de replicar: o que acontece com os dados?** | [27](27-resiliencia-do-banco.md) |
| **O backup virou principal e o original voltou: como juntar?** | [27](27-resiliencia-do-banco.md) |
| A escrita que "falhou" e apareceu | [29](29-consistencia.md) |
| As funções elásticas que derrubaram o banco | [39](39-outros-estilos-distribuidos.md) |
| O banco volta e cai de novo | [33](33-falhas-de-rede.md) |
| Restaurar só um dos bancos | [36](36-dados-distribuidos.md) |

### Lentidão

| A pergunta | Cap. |
|---|---|
| O índice existe e não é usado | [10](10-armazenamento-e-indices.md) |
| Criar um índice parou as vendas | [10](10-armazenamento-e-indices.md) |
| A tabela que incha sem crescer | [10](10-armazenamento-e-indices.md) |
| Ontem voava, hoje se arrasta | [11](11-plano-de-consulta.md) |
| Rápida para todas as feiras, menos uma | [11](11-plano-de-consulta.md) |
| O relatório que derrubou a loja | [11](11-plano-de-consulta.md) |
| Compra lenta com máquinas folgadas | [24](24-medindo-o-sistema.md) |
| A busca que pergunta a todos os shards | [28](28-particionamento.md) |

### Dados errados sem nenhum erro na tela

| A pergunta | Cap. |
|---|---|
| A divisão de tabela que inventou vendas | [6](06-modelagem.md) |
| O e-mail que era chave; a nota fiscal com endereço errado | [6](06-modelagem.md) |
| A lista que voltou vazia por causa de um `NULL` | [7](07-sql-na-pratica.md) |
| O faturamento que dobrou | [7](07-sql-na-pratica.md) |
| O pedido que aparece em duas páginas | [7](07-sql-na-pratica.md) |
| Autorização correta, montada na ordem errada | [18](18-padroes-estruturais.md) |
| O estoque baixado sem pedido | [21](21-padroes-de-aplicacao.md) |
| O preço velho que não sai do cache | [26](26-cache-e-cdn.md) |
| A venda que mudou de região; a carga que rodou duas vezes | [31](31-dados-analiticos.md) |
| Dois relatórios, dois faturamentos | [31](31-dados-analiticos.md) |

### Mudanças, mensagens e negócio

| A pergunta | Cap. |
|---|---|
| Duas regras "nunca" se contradizem: qual cede? | [1](01-o-que-e-arquitetura.md) |
| O site que podia apagar tudo | [7](07-sql-na-pratica.md) |
| O ingresso que era um produto | [15](15-principios-de-design.md) |
| Treze arquivos para dar 10% de desconto | [16](16-o-que-sao-design-patterns.md) |
| A função de 400 linhas, com a loja aberta | [22](22-usando-padroes.md) |
| Mexi no cupom e quebrou a entrega | [13](13-monolito.md) |
| Transformar a lama em módulos, sem parar | [14](14-monolito-modular.md) |
| Cada feira quer a sua regra | [23](23-estilos-de-uma-unidade.md) |
| Quarenta mudanças na sexta-feira | [32](32-monolito-no-limite.md) |
| Atualizar o site no meio das compras | [25](25-escalando-a-aplicacao.md) |
| Mover dados de lugar com o site no ar; e-mail único em vários bancos | [28](28-particionamento.md) |
| Pagamento aprovado depois do prazo | [33](33-falhas-de-rede.md) |
| Eventos adiantados, atrasados ou trocados | [34](34-mensagens-e-eventos.md) |
| Desfazer uma migração sem perder dados | [35](35-do-monolito-aos-servicos.md) |
| Cancelamento antes da cobrança; estorno que apaga o trabalho dos outros | [37](37-sagas.md) |
| Reler o passado mandou 30 mil e-mails | [38](38-arquitetura-orientada-a-eventos.md) |
| Catorze serviços, cinco pessoas | [40](40-escolhendo-um-estilo.md) |
| Roteiro para situações que não estão no livro | [41](41-decidindo.md) |

## Como cada capítulo funciona

- **Abertura:** o que ele aproveita dos anteriores e o que você saberá ao final.
- **Exemplos:** blocos seguidos de "Saída" são programas completos. Copie para um arquivo e execute com Python 3.12 ou mais novo (ou Node, no capítulo 3), sem instalar mais nada. Blocos sem saída são ilustrativos.
- **Situação-problema:** a cena, a teoria, a solução e o que ela custa.
- **Para praticar:** perguntas com respostas comentadas. Tente antes de abrir.
- **O problema que fica:** a ponte para o próximo.

---
[Começar: 1. O que é arquitetura →](01-o-que-e-arquitetura.md)
