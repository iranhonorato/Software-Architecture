# Sumário e guia de leitura

**Da feira à nuvem** acompanha um só sistema, a **Feirinha**, de um servidor até um sistema distribuído. Cada capítulo resolve um problema deixado pelo anterior e termina com o seguinte.

**Primeira leitura? Siga de 1 a 51**, usando o link "Próximo" no fim de cada capítulo. Tem um objetivo específico ou pouco tempo? Veja as [rotas](#rotas-de-leitura).

## A ordem

### Parte I – Antes de construir
*Ao terminar: você descobre o que importa, compara alternativas e registra o porquê.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 1 | [O que é arquitetura de software](01-o-que-e-arquitetura.md) | O que decidir primeiro? | – |
| 2 | [Requisitos e atributos de qualidade](02-requisitos-e-atributos-de-qualidade.md) | Que problema estamos resolvendo, e como saber se deu certo? | 1 |
| 3 | [Decidir e registrar](03-decidir-e-registrar.md) | Como comparar opções e não esquecer o motivo? | 1, 2 |

### Parte II – As peças
*Ao terminar: você explica o que acontece entre o clique e a resposta.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 4 | [A viagem de uma requisição](04-a-viagem-de-uma-requisicao.md) | O que acontece depois do Enter? | 1 a 3 |
| 5 | [Frontend](05-frontend.md) | Como lidar com o que o cliente vê e não controlamos? | 4 |
| 6 | [Backend](06-backend.md) | Quem decide, e em que ordem? | 5 |
| 7 | [Banco de dados](07-banco-de-dados.md) | Onde guardar o que não pode sumir? | 6 |

### Parte III – O banco de dados por dentro
*Ao terminar: você modela, consulta, protege disputas e sabe por que uma consulta está lenta.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 8 | [Modelagem](08-modelagem.md) | Que tabelas criar, e como saber que estão certas? | 7 |
| 9 | [SQL na prática](09-sql-na-pratica.md) | Como perguntar sem receber uma resposta errada? | 7, 8 |
| 10 | [Transações e concorrência](10-transacoes-e-concorrencia.md) | Como vender o último queijo uma vez só? | 7, 9 |
| 11 | [Concorrência por dentro](11-concorrencia-por-dentro.md) | Como o banco sabe que a mistura deu certo? | 10 |
| 12 | [Armazenamento e índices](12-armazenamento-e-indices.md) | Como achar uma linha entre milhões? | 7, 11 |
| 13 | [Plano de consulta](13-plano-de-consulta.md) | Quem escolhe o caminho, e por que erra? | 9, 12 |
| 14 | [Log e recuperação](14-log-e-recuperacao.md) | Como sobreviver à queda de energia? | 10, 12 |

### Parte IV – O código por dentro
*Ao terminar: você acha os limites do negócio, organiza um monólito em módulos, documenta o todo, conhece os principais design patterns e os estilos de uma unidade só, e sabe quando não usá-los.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 15 | [O monólito](15-monolito.md) | O que é, e como o código vira lama? | 6, 7, 10 |
| 16 | [Modelagem de domínio](16-modelagem-de-dominio.md) | Onde ficam os limites do negócio? | 2, 8, 15 |
| 17 | [O monólito modular](17-monolito-modular.md) | Por onde fatiar, e quem manda em quê? | 6 a 10, 15, 16 |
| 18 | [Princípios de design](18-principios-de-design.md) | Como mudar uma regra sem mexer em dez lugares? | 6, 15, 17 |
| 19 | [O que são design patterns](19-o-que-sao-design-patterns.md) | Alguém já resolveu isto antes? | 18 |
| 20 | [Padrões criacionais](20-padroes-criacionais.md) | Quem decide qual objeto criar? | 10, 18, 19 |
| 21 | [Padrões estruturais](21-padroes-estruturais.md) | Como encaixar peças que não combinam? | 18, 20 |
| 22 | [Padrões comportamentais I: decidir](22-padroes-comportamentais-decidir.md) | Como escolher o que fazer sem escadas de `if`? | 10, 18, 20, 21 |
| 23 | [Padrões comportamentais II: conversar](23-padroes-comportamentais-conversar.md) | Como avisar sem conhecer? | 10, 11, 17, 21, 22 |
| 24 | [Padrões de aplicação](24-padroes-de-aplicacao.md) | Onde mora a regra, e quem dá o `COMMIT`? | 6, 7, 10, 18, 21 |
| 25 | [Usando padrões com critério](25-usando-padroes.md) | Qual padrão, quando, e quando nenhum? | 18 a 24 |
| 26 | [Estilos de uma unidade só](26-estilos-de-uma-unidade.md) | Camadas, pipeline ou microkernel? | 6, 15, 17, 18, 22, 24 |
| 27 | [Documentando a arquitetura](27-documentando-a-arquitetura.md) | Como mostrar o todo a quem chega? | 3, 16, 17, 26 |

### Parte V – Crescer sem cair
*Ao terminar: você dimensiona, calcula o custo, replica, particiona e escolhe bancos com critério, tudo ainda sem dividir o programa.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 28 | [Medindo o sistema](28-medindo-o-sistema.md) | Vai aguentar sábado? | 10, 17 |
| 29 | [Capacidade e custos](29-capacidade-e-custos.md) | Quanto é preciso, quando e a que preço? | 3, 28 |
| 30 | [Escalando a aplicação](30-escalando-a-aplicacao.md) | Um servidor não basta | 6, 10, 28, 29 |
| 31 | [Cache e CDN](31-cache-e-cdn.md) | A mesma pergunta, mil vezes | 10, 30 |
| 32 | [Resiliência do banco de dados](32-resiliencia-do-banco.md) | E se o banco sumir? | 14, 28, 31 |
| 33 | [Particionamento](33-particionamento.md) | Não cabe em uma máquina | 12, 13, 32 |
| 34 | [Consistência](34-consistencia.md) | As cópias discordam | 31, 32, 33 |
| 35 | [Tipos de banco](35-tipos-de-banco.md) | O relacional é sempre a resposta? | 7, 12, 33, 34 |
| 36 | [Dados analíticos](36-dados-analiticos.md) | Perguntas que atravessam tudo | 9, 12, 13, 35 |
| 37 | [O monólito no limite](37-monolito-no-limite.md) | Até onde ir sem dividir? | 10, 15, 17, 28 a 32 |

### Parte VI – Preparar a distribuição
*Ao terminar: você opera, protege, integra e testa um sistema, e sabe o que fazer quando a rede falha. Vale a pena mesmo que nunca o divida.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 38 | [Operação em produção](38-operacao-em-producao.md) | Está funcionando? E se não estiver? | 28, 30, 32, 37 |
| 39 | [Segurança e privacidade](39-seguranca-e-privacidade.md) | Quem mais está olhando? | 5, 6, 7, 9, 21, 27, 38 |
| 40 | [APIs e integração](40-apis-e-integracao.md) | Como prometer algo a quem não controlamos? | 4, 5, 16, 17, 21, 37, 39 |
| 41 | [Estratégia de testes](41-estrategia-de-testes.md) | Posso mudar isto sem medo? | 6, 9, 10, 17, 18, 24, 31, 38, 40 |
| 42 | [Falhas de rede](42-falhas-de-rede.md) | A resposta não veio. E agora? | 4, 28, 37 a 41 |

### Parte VII – Dividir para continuar
*Ao terminar: você decide se, onde e como dividir um sistema, e convive com as consequências.*

| # | Capítulo | Problema que resolve | Apoia-se em |
|---|---|---|---|
| 43 | [Mensagens e eventos](43-mensagens-e-eventos.md) | Por que o cliente espera o e-mail sair? | 42 |
| 44 | [Do monólito aos serviços](44-do-monolito-aos-servicos.md) | As equipes se atropelam | 15 a 17, 37 a 43 |
| 45 | [Evolução e migração](45-evolucao-e-migracao.md) | Como trocar o motor em movimento? | 25, 32, 33, 37, 38, 44 |
| 46 | [Dados distribuídos](46-dados-distribuidos.md) | Cada serviço com seu banco | 34, 36, 43 a 45 |
| 47 | [Sagas](47-sagas.md) | Não há `ROLLBACK` que alcance todos | 11, 14, 42, 43, 46 |
| 48 | [Arquitetura orientada a eventos](48-arquitetura-orientada-a-eventos.md) | E se os eventos fossem o centro? | 14, 43, 46, 47 |
| 49 | [Outros estilos distribuídos](49-outros-estilos-distribuidos.md) | Microsserviços, SOA, espaço e funções: o que cada um cobra? | 31 a 34, 42 a 48 |
| 50 | [Escolhendo um estilo](50-escolhendo-um-estilo.md) | E o nosso, qual é? | 1, 15, 17, 26, 37, 44, 48, 49 |
| 51 | [Decidindo](51-decidindo.md) | Como decidir bem e lembrar o porquê | Todos |

**Consulta:** [Glossário](glossario.md), com o capítulo em que cada termo é explicado.

## Rotas de leitura

As rotas pulam capítulos, mas mantêm a ordem. Se um termo faltar, o glossário indica onde ele aparece.

| Se você quer... | Leia |
|---|---|
| **O essencial** para construir um sistema sólido | 1 → 2 → 3 → 4 → 6 → 7 → 8 → 10 → 15 → 16 → 17 → 30 → 31 → 32 → 38 → 39 |
| **Decidir melhor** e convencer com argumentos | 1 → 2 → 3 → 27 → 29 → 50 → 51 |
| **Só bancos de dados**, do zero ao avançado | 7 → 8 → 9 → 10 → 11 → 12 → 13 → 14 → 32 → 33 → 34 → 35 → 36 |
| **Design patterns** e código fácil de mudar | 6 → 15 → 16 → 17 → 18 → 19 → 20 → 21 → 22 → 23 → 24 → 25 |
| **Monólito**, do básico ao limite | 6 → 7 → 10 → 15 → 16 → 17 → 26 → 28 → 29 → 30 → 32 → 37 → 38 |
| **Comparar arquiteturas** | 1 → 2 → 3 → 6 → 15 → 17 → 26 → 37 → 42 → 43 → 44 → 48 → 49 → 50 → 51 |
| **Resolver lentidão** | 9 → 12 → 13 → 28 → 29 → 31 → 36 |
| **Não perder dados** | 10 → 14 → 32 → 34 → 45 → 46 |
| **Cuidar do que já está no ar** | 28 → 29 → 30 → 32 → 37 → 38 → 39 → 41 → 42 → 45 |
| **Testar** com critério | 6 → 9 → 10 → 17 → 18 → 24 → 31 → 41 → 42 → 43 → 47 |
| **Entender microsserviços** (já conhecendo bancos) | 15 → 16 → 17 → 28 → 34 → 38 → 40 → 41 → 42 → 43 → 44 → 45 → 46 → 47 → 48 → 49 → 50 → 51 |
| **Preparar-se para entrevistas de projeto** | 2 → 28 → 29 → 30 → 31 → 32 → 33 → 34 → 35 → 40 → 42 → 43 → 51 |

Na primeira passagem, os capítulos **11, 13 e 14** podem ser lidos só até o primeiro exemplo e retomados depois: explicam *por que* funciona o que o 10 e o 12 ensinam a usar. Os capítulos **20 a 23** são um catálogo: leia os problemas e as tabelas, e volte aos detalhes quando a dor aparecer. O 24 e as situações-problema do 22 e do 23 usam transações (capítulo 10).

## Índice de situações-problema

Para voltar a um caso concreto. Em negrito, as três centrais do livro.

### Disputas: todos ao mesmo tempo

| A pergunta | Cap. |
|---|---|
| 500 cliques juntos: quem chegou primeiro? | [4](04-a-viagem-de-uma-requisicao.md) |
| A tela mostra livre um assento já vendido | [5](05-frontend.md) |
| Dois cadastros com o mesmo e-mail | [7](07-banco-de-dados.md) |
| **500 pessoas disputam um assento: como vender uma vez só?** | [10](10-transacoes-e-concorrencia.md) |
| A cota estourou, embora todas as linhas lidas estivessem travadas | [11](11-concorrencia-por-dentro.md) |
| *Deadlocks* que só aparecem na hora do pico | [11](11-concorrencia-por-dentro.md) |
| A repetição automática mandou três e-mails | [11](11-concorrencia-por-dentro.md) |
| Cupom de 100 usos usado 108 vezes | [17](17-monolito-modular.md) |
| O cliente que viu os pedidos de outro | [20](20-padroes-criacionais.md) |
| O pedido cancelado que foi entregue | [22](22-padroes-comportamentais-decidir.md) |
| A trava que falha com dois servidores | [30](30-escalando-a-aplicacao.md) |
| Dois datacenters isolados vendendo o mesmo assento | [34](34-consistencia.md) |
| Reservar assentos em um banco em memória | [35](35-tipos-de-banco.md) |

### Quedas e recuperação

| A pergunta | Cap. |
|---|---|
| O servidor morre no meio do pedido | [6](06-backend.md) |
| "Confirmado" que sumiu na falta de energia | [14](14-log-e-recuperacao.md) |
| Uma página gravada pela metade | [14](14-log-e-recuperacao.md) |
| O disco encheu de log | [14](14-log-e-recuperacao.md) |
| O e-mail fora do ar que cancelou as vendas | [23](23-padroes-comportamentais-conversar.md) |
| **O principal cai antes de replicar: o que acontece com os dados?** | [32](32-resiliencia-do-banco.md) |
| **O backup virou principal e o original voltou: como juntar?** | [32](32-resiliencia-do-banco.md) |
| A escrita que "falhou" e apareceu | [34](34-consistencia.md) |
| As funções elásticas que derrubaram o banco | [49](49-outros-estilos-distribuidos.md) |
| 10h07, o site parou: quem faz o quê? | [38](38-operacao-em-producao.md) |
| A senha do banco no histórico do código | [39](39-seguranca-e-privacidade.md) |
| O banco volta e cai de novo | [42](42-falhas-de-rede.md) |
| Restaurar só um dos bancos | [46](46-dados-distribuidos.md) |

### Lentidão

| A pergunta | Cap. |
|---|---|
| O índice existe e não é usado | [12](12-armazenamento-e-indices.md) |
| Criar um índice parou as vendas | [12](12-armazenamento-e-indices.md) |
| A tabela que incha sem crescer | [12](12-armazenamento-e-indices.md) |
| Ontem voava, hoje se arrasta | [13](13-plano-de-consulta.md) |
| Rápida para todas as feiras, menos uma | [13](13-plano-de-consulta.md) |
| O relatório que derrubou a loja | [13](13-plano-de-consulta.md) |
| Compra lenta com máquinas folgadas | [28](28-medindo-o-sistema.md) |
| A busca que pergunta a todos os shards | [33](33-particionamento.md) |

### Dados errados sem nenhum erro na tela

| A pergunta | Cap. |
|---|---|
| A divisão de tabela que inventou vendas | [8](08-modelagem.md) |
| O e-mail que era chave; a nota fiscal com endereço errado | [8](08-modelagem.md) |
| A lista que voltou vazia por causa de um `NULL` | [9](09-sql-na-pratica.md) |
| O faturamento que dobrou | [9](09-sql-na-pratica.md) |
| O pedido que aparece em duas páginas | [9](09-sql-na-pratica.md) |
| Autorização correta, montada na ordem errada | [21](21-padroes-estruturais.md) |
| O estoque baixado sem pedido | [24](24-padroes-de-aplicacao.md) |
| O preço velho que não sai do cache | [31](31-cache-e-cdn.md) |
| A venda que mudou de região; a carga que rodou duas vezes | [36](36-dados-analiticos.md) |
| Dois relatórios, dois faturamentos | [36](36-dados-analiticos.md) |

### Mudanças, mensagens e negócio

| A pergunta | Cap. |
|---|---|
| O requisito que ninguém disse | [2](02-requisitos-e-atributos-de-qualidade.md) |
| O limite de 20 itens que ninguém entendia | [3](03-decidir-e-registrar.md) |
| Uma classe `Produto` para todos | [16](16-modelagem-de-dominio.md) |
| O diagrama que mentia | [27](27-documentando-a-arquitetura.md) |
| A fatura triplicou e as vendas, não | [29](29-capacidade-e-custos.md) |
| A mudança "inofensiva" que quebrou 12 parceiros | [40](40-apis-e-integracao.md) |
| Todos os testes verdes, produção quebrada | [41](41-estrategia-de-testes.md) |
| Duas regras "nunca" se contradizem: qual cede? | [1](01-o-que-e-arquitetura.md) |
| O site que podia apagar tudo | [9](09-sql-na-pratica.md) |
| O ingresso que era um produto | [18](18-principios-de-design.md) |
| Treze arquivos para dar 10% de desconto | [19](19-o-que-sao-design-patterns.md) |
| A função de 400 linhas, com a loja aberta | [25](25-usando-padroes.md) |
| Mexi no cupom e quebrou a entrega | [15](15-monolito.md) |
| Transformar a lama em módulos, sem parar | [17](17-monolito-modular.md) |
| Cada feira quer a sua regra | [26](26-estilos-de-uma-unidade.md) |
| Quarenta mudanças na sexta-feira | [37](37-monolito-no-limite.md) |
| Atualizar o site no meio das compras | [30](30-escalando-a-aplicacao.md) |
| Mover dados de lugar com o site no ar; e-mail único em vários bancos | [33](33-particionamento.md) |
| Pagamento aprovado depois do prazo | [42](42-falhas-de-rede.md) |
| Eventos adiantados, atrasados ou trocados | [43](43-mensagens-e-eventos.md) |
| Desfazer uma migração sem perder dados; a migração que parou em 80% | [45](45-evolucao-e-migracao.md) |
| Cancelamento antes da cobrança; estorno que apaga o trabalho dos outros | [47](47-sagas.md) |
| Reler o passado mandou 30 mil e-mails | [48](48-arquitetura-orientada-a-eventos.md) |
| Catorze serviços, cinco pessoas | [50](50-escolhendo-um-estilo.md) |
| Roteiro para situações que não estão no livro | [51](51-decidindo.md) |

## Como cada capítulo funciona

- **Abertura:** o que ele aproveita dos anteriores e o que você saberá ao final.
- **Exemplos:** blocos seguidos de "Saída" são programas completos. Copie para um arquivo e execute com Python 3.12 ou mais novo (ou Node, no capítulo 5), sem instalar mais nada. Blocos sem saída são ilustrativos.
- **Como testar:** em alguns capítulos, o tipo de teste que aquela parte pede. O 41 reúne todos.
- **Situação-problema:** a cena, a teoria, a solução e o que ela custa.
- **Para praticar:** perguntas com respostas comentadas. Tente antes de abrir.
- **O problema que fica:** a ponte para o próximo.

---
[Começar: 1. O que é arquitetura →](01-o-que-e-arquitetura.md)
