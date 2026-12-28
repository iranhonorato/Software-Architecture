# Sumário e guia de leitura

**Da feira à nuvem** acompanha um só sistema, a **Feirinha**, de um servidor até um sistema distribuído. Cada capítulo resolve um problema deixado pelo anterior e termina com o seguinte.

**Primeira leitura? Siga de 1 a 27**, usando o link "Próximo" no fim de cada capítulo. Tem um objetivo específico ou pouco tempo? Veja as [rotas](#rotas-de-leitura).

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

### Parte III – Crescer sem cair
*Ao terminar: você dimensiona, replica, particiona e escolhe bancos com critério.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 13 | [O monólito](13-monolito.md) | Como o código cresce sem virar lama? | 4, 5, 8 |
| 14 | [Medindo o sistema](14-medindo-o-sistema.md) | Vai aguentar sábado? | 8, 13 |
| 15 | [Escalando a aplicação](15-escalando-a-aplicacao.md) | Um servidor não basta | 4, 8, 14 |
| 16 | [Cache e CDN](16-cache-e-cdn.md) | A mesma pergunta, mil vezes | 8, 15 |
| 17 | [Resiliência do banco de dados](17-resiliencia-do-banco.md) | E se o banco sumir? | 12, 14, 16 |
| 18 | [Particionamento](18-particionamento.md) | Não cabe em uma máquina | 10, 11, 17 |
| 19 | [Consistência](19-consistencia.md) | As cópias discordam | 16, 17, 18 |
| 20 | [Tipos de banco](20-tipos-de-banco.md) | O relacional é sempre a resposta? | 5, 10, 18, 19 |
| 21 | [Dados analíticos](21-dados-analiticos.md) | Perguntas que atravessam tudo | 7, 10, 11, 20 |

### Parte IV – Dividir para continuar
*Ao terminar: você decide se, onde e como dividir um sistema, e convive com as consequências.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 22 | [Falhas de rede](22-falhas-de-rede.md) | A resposta não veio. E agora? | 2, 14 |
| 23 | [Mensagens e eventos](23-mensagens-e-eventos.md) | Por que o cliente espera o e-mail sair? | 22 |
| 24 | [Do monólito aos serviços](24-do-monolito-aos-servicos.md) | As equipes se atropelam | 13, 22, 23 |
| 25 | [Dados distribuídos](25-dados-distribuidos.md) | Cada serviço com seu banco | 19, 21, 23, 24 |
| 26 | [Sagas](26-sagas.md) | Não há `ROLLBACK` que alcance todos | 9, 12, 22, 23, 25 |
| 27 | [Decidindo](27-decidindo.md) | Como decidir bem e lembrar o porquê | Todos |

**Consulta:** [Glossário](glossario.md), com o capítulo em que cada termo é explicado.

## Rotas de leitura

As rotas pulam capítulos, mas mantêm a ordem. Se um termo faltar, o glossário indica onde ele aparece.

| Se você quer... | Leia |
|---|---|
| **O essencial** para construir um sistema sólido | 1 → 2 → 4 → 5 → 6 → 8 → 13 → 15 → 16 → 17 |
| **Só bancos de dados**, do zero ao avançado | 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12 → 17 → 18 → 19 → 20 → 21 |
| **Resolver lentidão** | 7 → 10 → 11 → 14 → 16 → 21 |
| **Não perder dados** | 8 → 12 → 17 → 19 → 25 |
| **Entender microsserviços** (já conhecendo bancos) | 13 → 14 → 19 → 22 → 23 → 24 → 25 → 26 → 27 |
| **Preparar-se para entrevistas de projeto** | 14 → 15 → 16 → 17 → 18 → 19 → 20 → 22 → 23 → 27 |

Na primeira passagem, os capítulos **9, 11 e 12** podem ser lidos só até o primeiro exemplo e retomados depois: explicam *por que* funciona o que o 8 e o 10 ensinam a usar.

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
| Cupom de 100 usos usado 108 vezes | [13](13-monolito.md) |
| A trava que falha com dois servidores | [15](15-escalando-a-aplicacao.md) |
| Dois datacenters isolados vendendo o mesmo assento | [19](19-consistencia.md) |
| Reservar assentos em um banco em memória | [20](20-tipos-de-banco.md) |

### Quedas e recuperação

| A pergunta | Cap. |
|---|---|
| O servidor morre no meio do pedido | [4](04-backend.md) |
| "Confirmado" que sumiu na falta de energia | [12](12-log-e-recuperacao.md) |
| Uma página gravada pela metade | [12](12-log-e-recuperacao.md) |
| O disco encheu de log | [12](12-log-e-recuperacao.md) |
| **O principal cai antes de replicar: o que acontece com os dados?** | [17](17-resiliencia-do-banco.md) |
| **O backup virou principal e o original voltou: como juntar?** | [17](17-resiliencia-do-banco.md) |
| A escrita que "falhou" e apareceu | [19](19-consistencia.md) |
| O banco volta e cai de novo | [22](22-falhas-de-rede.md) |
| Restaurar só um dos bancos | [25](25-dados-distribuidos.md) |

### Lentidão

| A pergunta | Cap. |
|---|---|
| O índice existe e não é usado | [10](10-armazenamento-e-indices.md) |
| Criar um índice parou as vendas | [10](10-armazenamento-e-indices.md) |
| A tabela que incha sem crescer | [10](10-armazenamento-e-indices.md) |
| Ontem voava, hoje se arrasta | [11](11-plano-de-consulta.md) |
| Rápida para todas as feiras, menos uma | [11](11-plano-de-consulta.md) |
| O relatório que derrubou a loja | [11](11-plano-de-consulta.md) |
| Compra lenta com máquinas folgadas | [14](14-medindo-o-sistema.md) |
| A busca que pergunta a todos os shards | [18](18-particionamento.md) |

### Dados errados sem nenhum erro na tela

| A pergunta | Cap. |
|---|---|
| A divisão de tabela que inventou vendas | [6](06-modelagem.md) |
| O e-mail que era chave; a nota fiscal com endereço errado | [6](06-modelagem.md) |
| A lista que voltou vazia por causa de um `NULL` | [7](07-sql-na-pratica.md) |
| O faturamento que dobrou | [7](07-sql-na-pratica.md) |
| O pedido que aparece em duas páginas | [7](07-sql-na-pratica.md) |
| O preço velho que não sai do cache | [16](16-cache-e-cdn.md) |
| A venda que mudou de região; a carga que rodou duas vezes | [21](21-dados-analiticos.md) |
| Dois relatórios, dois faturamentos | [21](21-dados-analiticos.md) |

### Mudanças, mensagens e negócio

| A pergunta | Cap. |
|---|---|
| Duas regras "nunca" se contradizem: qual cede? | [1](01-o-que-e-arquitetura.md) |
| O site que podia apagar tudo | [7](07-sql-na-pratica.md) |
| Atualizar o site no meio das compras | [15](15-escalando-a-aplicacao.md) |
| Mover dados de lugar com o site no ar; e-mail único em vários bancos | [18](18-particionamento.md) |
| Pagamento aprovado depois do prazo | [22](22-falhas-de-rede.md) |
| Eventos adiantados, atrasados ou trocados | [23](23-mensagens-e-eventos.md) |
| Desfazer uma migração sem perder dados | [24](24-do-monolito-aos-servicos.md) |
| Cancelamento antes da cobrança; estorno que apaga o trabalho dos outros | [26](26-sagas.md) |
| Roteiro para situações que não estão no livro | [27](27-decidindo.md) |

## Como cada capítulo funciona

- **Abertura:** o que ele aproveita dos anteriores e o que você saberá ao final.
- **Exemplos:** blocos seguidos de "Saída" são programas completos. Copie para um arquivo e execute com Python 3.12 ou mais novo (ou Node, no capítulo 3), sem instalar mais nada. Blocos sem saída são ilustrativos.
- **Situação-problema:** a cena, a teoria, a solução e o que ela custa.
- **Para praticar:** perguntas com respostas comentadas. Tente antes de abrir.
- **O problema que fica:** a ponte para o próximo.

---
[Começar: 1. O que é arquitetura →](01-o-que-e-arquitetura.md)
