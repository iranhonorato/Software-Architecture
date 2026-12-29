# Glossário

Consulta rápida. O número indica o capítulo em que o termo é explicado.

| Termo | Em uma frase | Cap. |
|---|---|---|
| **Abstract Factory** | Cria famílias de objetos que combinam entre si | 17 |
| **ACID** | Atomicidade, consistência, isolamento e durabilidade: garantias de uma transação | 8 |
| **Acoplamento** | Grau em que mudar uma parte obriga a mudar outra | 13 |
| **Active Record / Data Mapper** | O objeto se grava sozinho / um tradutor separado o grava | 21 |
| **Adapter** | Converte uma interface na que esperamos | 18 |
| **ADR** | Registro curto de uma decisão de arquitetura e do seu porquê | 41 |
| **Agregado** | Conjunto de dados lido e gravado como unidade | 30 |
| **Anomalia** | Defeito ao alterar, incluir ou remover, causado por tabela com mais de um assunto | 6 |
| **Antipadrão** | Resposta recorrente, com nome, que piora o problema | 22 |
| **Armazém de dados** | Banco separado e organizado para análise | 31 |
| **Arquitetura baseada em espaço** | Dados em memória replicados entre unidades; o banco é atualizado depois | 39 |
| **Arquitetura baseada em serviços** | Poucos serviços grandes, em geral com um banco comum | 35, 39 |
| **Arquitetura orientada a eventos** | As partes andam reagindo a fatos, não a pedidos | 38 |
| **Árvore B** | Índice em árvore, com centenas de chaves por página | 10 |
| **Balanceador de carga** | Distribui requisições entre servidores e retira os doentes | 25 |
| **BASE** | Disponibilidade básica, estado transitório, consistência eventual | 37 |
| **BCNF** | Forma normal em que quem determina é sempre chave | 6 |
| **BFF** | Backend fino, feito para um tipo específico de cliente | 35 |
| **Big Ball of Mud** | Sistema sem estrutura, em que tudo conhece tudo | 13 |
| **Bloqueio em duas fases** (*2PL*) | Depois de soltar uma trava, não se pega outra | 9 |
| **Bridge** | Separa duas dimensões que variam sozinhas | 18 |
| **Broker** | Programa que recebe, guarda e entrega mensagens | 34 |
| ***Buffer pool*** | Área de memória onde o banco mantém as páginas em uso | 10 |
| **Builder** | Monta um objeto por etapas e confere no fim | 17 |
| **Cache** | Cópia em lugar mais rápido, possivelmente desatualizada | 26 |
| **Caixa de saída** (*outbox*) | Evento gravado na mesma transação do dado, publicado depois | 36 |
| **Camada de serviço** | Uma função por operação oferecida; coordena sem decidir | 21 |
| **CAP** | Durante uma partição de rede, escolhe-se entre consistência e disponibilidade | 29 |
| **Cardinalidade** | Quantos de um lado se ligam a quantos do outro (1:1, 1:N, N:N) | 6 |
| **CDC** | Captura de mudanças a partir do log do banco | 36 |
| **CDN** | Rede de servidores que entrega arquivos perto do cliente | 26 |
| **Cérebro dividido** (*split-brain*) | Dois nós se julgam o principal ao mesmo tempo | 27 |
| **Chain of Responsibility** | Fila de tratadores; qualquer um pode encerrar o pedido | 19 |
| **Chave de lançamento** (*feature flag*) | Liga e desliga uma função sem publicar de novo | 32 |
| ***Checkpoint*** | Marco no log que limita quanto reler após uma queda | 12 |
| **Coesão** | Quanto os elementos de um módulo pertencem uns aos outros | 13 |
| **Colisão** | Duas cópias alteram o mesmo dado antes de se avisarem | 39 |
| **Colunar** | Armazenamento que guarda cada coluna separada | 31 |
| **Command** | Ação guardada como objeto | 19 |
| **Compensação** | Ação nova que neutraliza outra já confirmada | 37 |
| **Composição** | Um objeto *tem* outro, em vez de herdar dele | 15 |
| **Composite** | Item e grupo com a mesma interface | 18 |
| **Condição de corrida** | Resultado errado que depende da ordem de execuções simultâneas | 8 |
| **Confirmação em duas fases** (*2PC*) | Protocolo de tudo ou nada entre bancos, com coordenador | 37 |
| **Confirmação em grupo** | Uma gravação do log que confirma várias transações | 12 |
| **Consenso** | Acordo por maioria entre máquinas sobre uma ordem única (Raft, Paxos) | 29 |
| **Consistência eventual** | Sem novas escritas, as cópias acabam ficando iguais | 29 |
| **Contexto delimitado** | Fronteira em que um modelo e seus dados têm um só sentido e um só dono | 35 |
| **Coreografia** | Serviços reagem a eventos, sem coordenador | 37 |
| **Corte consistente** | Conjunto de backups em que nenhum tem o efeito sem a causa | 36 |
| **CQRS** | Modelos separados para escrever e para ler | 36 |
| **Deadlock** | Duas transações esperando uma pela outra | 8, 9 |
| **Decorator** | Embrulho que acrescenta comportamento e repassa | 18 |
| **Dependência funcional** | A → B: mesmo A obriga o mesmo B | 6 |
| **Design pattern** | Solução com nome para um problema de design recorrente | 16 |
| **Desnormalizar** | Repetir um dado de propósito para ler mais rápido | 6, 28 |
| **Disjuntor** (*circuit breaker*) | Para de chamar um serviço que está falhando | 33 |
| **Distorção de escrita** (*write skew*) | Transações corretas isoladamente que, juntas, violam uma regra | 8 |
| **DTO** | Objeto só de dados, com o formato que cruza uma fronteira | 21 |
| **ESB** | Barramento central que roteia, traduz e orquestra serviços | 39 |
| **Escala vertical / horizontal** | Máquina maior / mais máquinas | 25 |
| **Esquema estrela** | Fatos no centro, dimensões em volta | 31 |
| **Estilo de arquitetura** | Forma geral do sistema: blocos, conversa e implantação | 23 |
| **Event sourcing** | Guardar o que aconteceu e calcular o estado a partir disso | 38 |
| **Fábrica** | Lugar único que decide qual classe criar | 17 |
| **Facade** | Entrada simples para um conjunto complicado | 18 |
| **Failback** | Volta planejada ao banco original depois de uma troca | 27 |
| **Failover** | Troca do nó principal por outro | 27 |
| **Falha metaestável** | Queda mantida pelo próprio esforço de recuperação | 33 |
| **Fantasma** | Linha que surge no meio da transação e altera a resposta de uma consulta | 9 |
| **Ficha de cerca** (*fencing token*) | Número crescente que permite ao destino recusar um dono vencido | 25 |
| **Fila de mortas** (*dead letter*) | Destino das mensagens que falham repetidamente | 34 |
| **Flyweight** | Compartilha o que é igual em muitos objetos | 18 |
| **Função de aptidão** | Teste automático de uma característica de arquitetura | 41 |
| **GoF** | Os quatro autores do catálogo original de 23 padrões | 16 |
| **Grafo de precedência** | Quem precisa vir antes de quem; ciclo indica execução incorreta | 9 |
| **Grão** | O que cada linha de um resultado ou tabela de fatos representa | 7, 31 |
| **Hashing consistente** | Distribuição em anel que move poucas chaves ao crescer | 28 |
| **Idempotência** | Repetir não altera o resultado final | 2, 33 |
| **Índice** | Estrutura que acha linhas sem ler a tabela toda | 5, 10 |
| **Índice de cobertura** | Índice que contém tudo o que a consulta pede | 10 |
| **Injeção de dependência** | Receber por parâmetro aquilo de que se precisa | 15 |
| **Instabilidade** | Parte das ligações de um módulo que são de saída | 13 |
| **Interface** | O que se pode pedir a um objeto, sem dizer como ele faz | 15 |
| **Interpreter** | Avalia expressões de uma pequena linguagem de regras | 20 |
| **Invariante** | Regra que precisa ser verdadeira o tempo todo | 14 |
| **Inversão de dependência** | O detalhe depende da regra, não o contrário | 15 |
| **Iterator** | Entrega um item por vez, sem revelar a origem | 20 |
| **Junção externa** | Preserva as linhas sem par (`LEFT JOIN`) | 7 |
| **Lago de dados** | Dados brutos guardados para transformar na leitura | 31 |
| **Lápide** | Registro de que algo foi cancelado, mesmo que ainda não tenha chegado | 37 |
| **Latência / vazão** | Tempo de um pedido / pedidos por segundo | 24 |
| **Lei de Conway** | O sistema tende a copiar a estrutura de quem o constrói | 40 |
| **Leitura suja** | Ler o que outra transação ainda não confirmou | 9 |
| **LSM** | Estrutura que grava em sequência e funde arquivos depois | 10 |
| **Malha de dados** (*data mesh*) | Cada domínio publica seus dados analíticos como produto | 36 |
| **Máquina de estados** | Situações e passagens permitidas entre elas | 19, 37 |
| **Mediator** | Centro único de uma conversa de muitos com muitos | 20 |
| **Memento** | Fotografia do estado, para voltar a ela | 20 |
| **Menor privilégio** | Cada usuário recebe só o acesso de que precisa | 7 |
| **Microkernel** | Núcleo mínimo com extensões ligadas por contrato | 23 |
| **Microsserviços** | Serviços por domínio, com dados próprios, publicados sem combinar | 35, 39 |
| **Modelo de domínio** | Objetos do negócio que carregam as próprias regras | 21 |
| **Monólito** | Sistema implantado como unidade única | 13 |
| **Monólito distribuído** | Programas separados que só funcionam e se publicam juntos | 35 |
| **Monólito modular** | Uma unidade de implantação, dividida por domínio com fronteiras | 14 |
| **MVCC** | Várias versões da linha, para que leitura e escrita não se bloqueiem | 8 |
| **N+1** | Uma consulta por item dentro de um laço | 5 |
| **Normalização** | Dividir tabelas para que cada fato fique em um só lugar | 5, 6 |
| **NULL** | Ausência de valor; comparar com ele dá "desconhecido" | 7 |
| **Objeto de valor** | Tipo imutável definido pelo conteúdo, como dinheiro | 21 |
| **Objeto Nulo** | Objeto que cumpre a interface e não faz nada | 16 |
| **Observer** | Avisa inscritos sem conhecê-los | 20 |
| **OLTP / OLAP** | Trabalho de transações / trabalho de análise | 31 |
| **ORM** | Biblioteca que liga objetos a tabelas | 21 |
| **Orquestração** | Um coordenador conduz o fluxo | 37 |
| **Otimizador** | Parte do banco que escolhe o plano de execução | 11 |
| **Página** | Bloco de tamanho fixo, a unidade de leitura do banco | 10 |
| **Papel** (de processo) | O mesmo pacote iniciado de modos diferentes | 32 |
| **Particionamento** (*sharding*) | Dividir as linhas entre vários bancos | 28 |
| **Percentil (p95)** | Valor abaixo do qual ficam 95% das medições | 24 |
| **Pipeline** | Filtros em sequência que transformam um fluxo de dados | 23 |
| **PITR** | Restaurar o banco a um instante escolhido | 27 |
| **Plano de consulta** | Sequência de passos escolhida para executar um SQL | 11 |
| **Polimorfismo** | Objetos diferentes atendem ao mesmo pedido, cada um a seu modo | 15 |
| **Ponto de montagem** | Lugar único onde os objetos reais são criados e ligados | 15 |
| **Portas e adaptadores** | O domínio define interfaces; a tecnologia se encaixa nelas | 21 |
| **Projeção** | Estado calculado a partir de eventos, que pode ser refeito | 38 |
| **Prototype** | Cria copiando um exemplar | 17 |
| **Proxy** | Substituto que controla o acesso ao verdadeiro | 18 |
| **Quantum de arquitetura** | Menor parte que funciona e se implanta sozinha, com seus dados | 35 |
| **Quórum** | Número mínimo de cópias que devem responder | 29 |
| **RAID** | Vários discos que toleram a perda de um | 12 |
| **Reconciliação** | Comparar registros independentes do mesmo fato para achar divergências | 27, 36 |
| **Refatorar** | Mudar a estrutura sem mudar o comportamento | 22 |
| **Réplica** | Cópia do banco atualizada continuamente | 27 |
| **Repository** | Coleção de objetos do negócio, que esconde o banco | 4, 21 |
| **Reserva com prazo** | Posse temporária guardada como dado, que se libera sozinha | 8 |
| **RPO / RTO** | Quanto se aceita perder / em quanto tempo voltar | 27 |
| **Saga** | Transações locais em sequência, com compensações | 37 |
| **Serializável** | Execução com resultado igual ao de alguma fila | 9 |
| **Serverless** | Funções executadas e cobradas sob demanda | 39 |
| **SGBD** | O programa que gerencia o banco de dados | 5 |
| **Singleton** | Instância única com acesso global | 17 |
| **SLO / SLA** | Objetivo interno / promessa contratual | 24 |
| **SOA** | Serviços reutilizáveis ligados por um barramento central | 39 |
| **SOLID** | Cinco princípios de design orientado a objetos | 15 |
| **SPOF** | Peça cuja falha derruba tudo | 25 |
| **State** | O comportamento muda com a situação do objeto | 19 |
| **Stateless** | Servidor que não guarda nada entre requisições | 25 |
| **Strangler fig** | Substituição gradual de um sistema por outro | 35 |
| **Strategy** | Algoritmos trocáveis com a mesma interface | 19 |
| **Template Method** | Roteiro fixo com passos variáveis | 19 |
| **Teste da queda** | Perguntar, entre cada dois passos, o que fica errado se o programa morrer ali | 4 |
| **Teste de caracterização** | Registra o que o código faz hoje, com os defeitos | 22 |
| **Trade-off** | Ganhar uma coisa cedendo outra | 1 |
| **TTL** | Prazo de validade de uma cópia | 26 |
| **Unidade de trabalho** | Reúne as gravações de uma operação e confirma uma vez | 21 |
| **Visão** (*view*) | Consulta com nome, usada como tabela | 7 |
| **Visitor** | Acrescenta operações sem mexer nas classes | 20 |
| **WAL** | Log em que o banco anota mudanças antes de aplicá-las | 8, 12 |

---
[Sumário](SUMARIO.md)
