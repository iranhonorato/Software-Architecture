# Glossário

Consulta rápida. O número indica o capítulo em que o termo é explicado.

| Termo | Em uma frase | Cap. |
|---|---|---|
| **Abstract Factory** | Cria famílias de objetos que combinam entre si | 16 |
| **ACID** | Atomicidade, consistência, isolamento e durabilidade: garantias de uma transação | 8 |
| **Acoplamento** | Grau em que mudar uma parte obriga a mudar outra | 13 |
| **Active Record / Data Mapper** | O objeto se grava sozinho / um tradutor separado o grava | 20 |
| **Adapter** | Converte uma interface na que esperamos | 17 |
| **ADR** | Registro curto de uma decisão de arquitetura e do seu porquê | 35 |
| **Agregado** | Conjunto de dados lido e gravado como unidade | 28 |
| **Anomalia** | Defeito ao alterar, incluir ou remover, causado por tabela com mais de um assunto | 6 |
| **Antipadrão** | Resposta recorrente, com nome, que piora o problema | 21 |
| **Armazém de dados** | Banco separado e organizado para análise | 29 |
| **Árvore B** | Índice em árvore, com centenas de chaves por página | 10 |
| **Balanceador de carga** | Distribui requisições entre servidores e retira os doentes | 23 |
| **BASE** | Disponibilidade básica, estado transitório, consistência eventual | 34 |
| **BCNF** | Forma normal em que quem determina é sempre chave | 6 |
| **BFF** | Backend fino, feito para um tipo específico de cliente | 32 |
| **Bloqueio em duas fases** (*2PL*) | Depois de soltar uma trava, não se pega outra | 9 |
| **Bridge** | Separa duas dimensões que variam sozinhas | 17 |
| **Broker** | Programa que recebe, guarda e entrega mensagens | 31 |
| ***Buffer pool*** | Área de memória onde o banco mantém as páginas em uso | 10 |
| **Builder** | Monta um objeto por etapas e confere no fim | 16 |
| **Cache** | Cópia em lugar mais rápido, possivelmente desatualizada | 24 |
| **Caixa de saída** (*outbox*) | Evento gravado na mesma transação do dado, publicado depois | 33 |
| **Camada de serviço** | Uma função por operação oferecida; coordena sem decidir | 20 |
| **CAP** | Durante uma partição de rede, escolhe-se entre consistência e disponibilidade | 27 |
| **Cardinalidade** | Quantos de um lado se ligam a quantos do outro (1:1, 1:N, N:N) | 6 |
| **CDC** | Captura de mudanças a partir do log do banco | 33 |
| **CDN** | Rede de servidores que entrega arquivos perto do cliente | 24 |
| **Cérebro dividido** (*split-brain*) | Dois nós se julgam o principal ao mesmo tempo | 25 |
| **Chain of Responsibility** | Fila de tratadores; qualquer um pode encerrar o pedido | 18 |
| ***Checkpoint*** | Marco no log que limita quanto reler após uma queda | 12 |
| **Coesão** | Quanto os elementos de um módulo pertencem uns aos outros | 13 |
| **Colunar** | Armazenamento que guarda cada coluna separada | 29 |
| **Command** | Ação guardada como objeto | 18 |
| **Compensação** | Ação nova que neutraliza outra já confirmada | 34 |
| **Composição** | Um objeto *tem* outro, em vez de herdar dele | 14 |
| **Composite** | Item e grupo com a mesma interface | 17 |
| **Condição de corrida** | Resultado errado que depende da ordem de execuções simultâneas | 8 |
| **Confirmação em duas fases** (*2PC*) | Protocolo de tudo ou nada entre bancos, com coordenador | 34 |
| **Confirmação em grupo** | Uma gravação do log que confirma várias transações | 12 |
| **Consenso** | Acordo por maioria entre máquinas sobre uma ordem única (Raft, Paxos) | 27 |
| **Consistência eventual** | Sem novas escritas, as cópias acabam ficando iguais | 27 |
| **Contexto delimitado** | Fronteira em que um modelo e seus dados têm um só sentido e um só dono | 32 |
| **Coreografia** | Serviços reagem a eventos, sem coordenador | 34 |
| **Corte consistente** | Conjunto de backups em que nenhum tem o efeito sem a causa | 33 |
| **CQRS** | Modelos separados para escrever e para ler | 33 |
| **Deadlock** | Duas transações esperando uma pela outra | 8, 9 |
| **Decorator** | Embrulho que acrescenta comportamento e repassa | 17 |
| **Dependência funcional** | A → B: mesmo A obriga o mesmo B | 6 |
| **Design pattern** | Solução com nome para um problema de design recorrente | 15 |
| **Desnormalizar** | Repetir um dado de propósito para ler mais rápido | 6, 26 |
| **Disjuntor** (*circuit breaker*) | Para de chamar um serviço que está falhando | 30 |
| **Distorção de escrita** (*write skew*) | Transações corretas isoladamente que, juntas, violam uma regra | 8 |
| **DTO** | Objeto só de dados, com o formato que cruza uma fronteira | 20 |
| **Escala vertical / horizontal** | Máquina maior / mais máquinas | 23 |
| **Esquema estrela** | Fatos no centro, dimensões em volta | 29 |
| **Fábrica** | Lugar único que decide qual classe criar | 16 |
| **Facade** | Entrada simples para um conjunto complicado | 17 |
| **Failback** | Volta planejada ao banco original depois de uma troca | 25 |
| **Failover** | Troca do nó principal por outro | 25 |
| **Falha metaestável** | Queda mantida pelo próprio esforço de recuperação | 30 |
| **Fantasma** | Linha que surge no meio da transação e altera a resposta de uma consulta | 9 |
| **Ficha de cerca** (*fencing token*) | Número crescente que permite ao destino recusar um dono vencido | 23 |
| **Fila de mortas** (*dead letter*) | Destino das mensagens que falham repetidamente | 31 |
| **Flyweight** | Compartilha o que é igual em muitos objetos | 17 |
| **Função de aptidão** | Teste automático de uma característica de arquitetura | 35 |
| **GoF** | Os quatro autores do catálogo original de 23 padrões | 15 |
| **Grafo de precedência** | Quem precisa vir antes de quem; ciclo indica execução incorreta | 9 |
| **Grão** | O que cada linha de um resultado ou tabela de fatos representa | 7, 29 |
| **Hashing consistente** | Distribuição em anel que move poucas chaves ao crescer | 26 |
| **Idempotência** | Repetir não altera o resultado final | 2, 30 |
| **Índice** | Estrutura que acha linhas sem ler a tabela toda | 5, 10 |
| **Índice de cobertura** | Índice que contém tudo o que a consulta pede | 10 |
| **Injeção de dependência** | Receber por parâmetro aquilo de que se precisa | 14 |
| **Interface** | O que se pode pedir a um objeto, sem dizer como ele faz | 14 |
| **Interpreter** | Avalia expressões de uma pequena linguagem de regras | 19 |
| **Invariante** | Regra que precisa ser verdadeira o tempo todo | 13 |
| **Inversão de dependência** | O detalhe depende da regra, não o contrário | 14 |
| **Iterator** | Entrega um item por vez, sem revelar a origem | 19 |
| **Junção externa** | Preserva as linhas sem par (`LEFT JOIN`) | 7 |
| **Lago de dados** | Dados brutos guardados para transformar na leitura | 29 |
| **Lápide** | Registro de que algo foi cancelado, mesmo que ainda não tenha chegado | 34 |
| **Latência / vazão** | Tempo de um pedido / pedidos por segundo | 22 |
| **Leitura suja** | Ler o que outra transação ainda não confirmou | 9 |
| **LSM** | Estrutura que grava em sequência e funde arquivos depois | 10 |
| **Malha de dados** (*data mesh*) | Cada domínio publica seus dados analíticos como produto | 33 |
| **Máquina de estados** | Situações e passagens permitidas entre elas | 18, 34 |
| **Mediator** | Centro único de uma conversa de muitos com muitos | 19 |
| **Memento** | Fotografia do estado, para voltar a ela | 19 |
| **Menor privilégio** | Cada usuário recebe só o acesso de que precisa | 7 |
| **Modelo de domínio** | Objetos do negócio que carregam as próprias regras | 20 |
| **Monólito** | Sistema implantado como unidade única | 13 |
| **MVCC** | Várias versões da linha, para que leitura e escrita não se bloqueiem | 8 |
| **N+1** | Uma consulta por item dentro de um laço | 5 |
| **Normalização** | Dividir tabelas para que cada fato fique em um só lugar | 5, 6 |
| **NULL** | Ausência de valor; comparar com ele dá "desconhecido" | 7 |
| **Objeto de valor** | Tipo imutável definido pelo conteúdo, como dinheiro | 20 |
| **Objeto Nulo** | Objeto que cumpre a interface e não faz nada | 15 |
| **Observer** | Avisa inscritos sem conhecê-los | 19 |
| **OLTP / OLAP** | Trabalho de transações / trabalho de análise | 29 |
| **ORM** | Biblioteca que liga objetos a tabelas | 20 |
| **Orquestração** | Um coordenador conduz o fluxo | 34 |
| **Otimizador** | Parte do banco que escolhe o plano de execução | 11 |
| **Página** | Bloco de tamanho fixo, a unidade de leitura do banco | 10 |
| **Particionamento** (*sharding*) | Dividir as linhas entre vários bancos | 26 |
| **Percentil (p95)** | Valor abaixo do qual ficam 95% das medições | 22 |
| **PITR** | Restaurar o banco a um instante escolhido | 25 |
| **Plano de consulta** | Sequência de passos escolhida para executar um SQL | 11 |
| **Polimorfismo** | Objetos diferentes atendem ao mesmo pedido, cada um a seu modo | 14 |
| **Ponto de montagem** | Lugar único onde os objetos reais são criados e ligados | 14 |
| **Portas e adaptadores** | O domínio define interfaces; a tecnologia se encaixa nelas | 20 |
| **Prototype** | Cria copiando um exemplar | 16 |
| **Proxy** | Substituto que controla o acesso ao verdadeiro | 17 |
| **Quantum de arquitetura** | Menor parte que funciona e se implanta sozinha, com seus dados | 32 |
| **Quórum** | Número mínimo de cópias que devem responder | 27 |
| **RAID** | Vários discos que toleram a perda de um | 12 |
| **Reconciliação** | Comparar registros independentes do mesmo fato para achar divergências | 25, 33 |
| **Refatorar** | Mudar a estrutura sem mudar o comportamento | 21 |
| **Réplica** | Cópia do banco atualizada continuamente | 25 |
| **Repository** | Coleção de objetos do negócio, que esconde o banco | 4, 20 |
| **Reserva com prazo** | Posse temporária guardada como dado, que se libera sozinha | 8 |
| **RPO / RTO** | Quanto se aceita perder / em quanto tempo voltar | 25 |
| **Saga** | Transações locais em sequência, com compensações | 34 |
| **Serializável** | Execução com resultado igual ao de alguma fila | 9 |
| **SGBD** | O programa que gerencia o banco de dados | 5 |
| **Singleton** | Instância única com acesso global | 16 |
| **SLO / SLA** | Objetivo interno / promessa contratual | 22 |
| **SOLID** | Cinco princípios de design orientado a objetos | 14 |
| **SPOF** | Peça cuja falha derruba tudo | 23 |
| **State** | O comportamento muda com a situação do objeto | 18 |
| **Stateless** | Servidor que não guarda nada entre requisições | 23 |
| **Strangler fig** | Substituição gradual de um sistema por outro | 32 |
| **Strategy** | Algoritmos trocáveis com a mesma interface | 18 |
| **Template Method** | Roteiro fixo com passos variáveis | 18 |
| **Teste da queda** | Perguntar, entre cada dois passos, o que fica errado se o programa morrer ali | 4 |
| **Teste de caracterização** | Registra o que o código faz hoje, com os defeitos | 21 |
| **Trade-off** | Ganhar uma coisa cedendo outra | 1 |
| **TTL** | Prazo de validade de uma cópia | 24 |
| **Unidade de trabalho** | Reúne as gravações de uma operação e confirma uma vez | 20 |
| **Visão** (*view*) | Consulta com nome, usada como tabela | 7 |
| **Visitor** | Acrescenta operações sem mexer nas classes | 19 |
| **WAL** | Log em que o banco anota mudanças antes de aplicá-las | 8, 12 |

---
[Sumário](SUMARIO.md)
