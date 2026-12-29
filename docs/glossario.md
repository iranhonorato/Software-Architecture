# Glossário

Consulta rápida. O número indica o capítulo em que o termo é explicado.

| Termo | Em uma frase | Cap. |
|---|---|---|
| **Abstract Factory** | Cria famílias de objetos que combinam entre si | 20 |
| **ACID** | Atomicidade, consistência, isolamento e durabilidade: garantias de uma transação | 10 |
| **Acoplamento** | Grau em que mudar uma parte obriga a mudar outra | 15 |
| **Active Record / Data Mapper** | O objeto se grava sozinho / um tradutor separado o grava | 24 |
| **Adapter** | Converte uma interface na que esperamos | 21 |
| **ADR** | Registro curto de uma decisão de arquitetura e do seu porquê | 3, 51 |
| **Agregado** | Conjunto de dados lido e gravado como unidade | 16, 35 |
| **Anomalia** | Defeito ao alterar, incluir ou remover, causado por tabela com mais de um assunto | 8 |
| **Antipadrão** | Resposta recorrente, com nome, que piora o problema | 25 |
| **API** | Porta de um programa para outros; publicada, vira promessa | 40 |
| **Armazém de dados** | Banco separado e organizado para análise | 36 |
| **Arquitetura baseada em espaço** | Dados em memória replicados entre unidades; o banco é atualizado depois | 49 |
| **Arquitetura baseada em serviços** | Poucos serviços grandes, em geral com um banco comum | 44, 49 |
| **Arquitetura orientada a eventos** | As partes andam reagindo a fatos, não a pedidos | 48 |
| **Árvore B** | Índice em árvore, com centenas de chaves por página | 12 |
| **Atributo de qualidade** | Como o sistema se comporta, escrito de modo que se possa medir | 2 |
| **Azul e verde** | Dois ambientes completos, com troca de tráfego de uma vez | 38 |
| **Balanceador de carga** | Distribui requisições entre servidores e retira os doentes | 30 |
| **BASE** | Disponibilidade básica, estado transitório, consistência eventual | 47 |
| **BCNF** | Forma normal em que quem determina é sempre chave | 8 |
| **BFF** | Backend fino, feito para um tipo específico de cliente | 44 |
| **Big Ball of Mud** | Sistema sem estrutura, em que tudo conhece tudo | 15 |
| **Bloqueio em duas fases** (*2PL*) | Depois de soltar uma trava, não se pega outra | 11 |
| **Bridge** | Separa duas dimensões que variam sozinhas | 21 |
| **Broker** | Programa que recebe, guarda e entrega mensagens | 43 |
| ***Buffer pool*** | Área de memória onde o banco mantém as páginas em uso | 12 |
| **Builder** | Monta um objeto por etapas e confere no fim | 20 |
| **C4** | Níveis de aproximação para desenhar um sistema | 27 |
| **Cache** | Cópia em lugar mais rápido, possivelmente desatualizada | 31 |
| **Caixa de saída** (*outbox*) | Evento gravado na mesma transação do dado, publicado depois | 46 |
| **Camada anticorrupção** | Tradutor que impede o modelo alheio de entrar no nosso | 16, 45 |
| **Camada de serviço** | Uma função por operação oferecida; coordena sem decidir | 24 |
| **Canário** | Versão nova para uma fração do tráfego, comparada com a antiga | 38 |
| **CAP** | Durante uma partição de rede, escolhe-se entre consistência e disponibilidade | 34 |
| **Cardinalidade** | Quantos de um lado se ligam a quantos do outro (1:1, 1:N, N:N) | 8 |
| **CDC** | Captura de mudanças a partir do log do banco | 46 |
| **CDN** | Rede de servidores que entrega arquivos perto do cliente | 31 |
| **Cenário de qualidade** | Situação, estímulo e resposta medida, que tornam um atributo verificável | 2 |
| **Cérebro dividido** (*split-brain*) | Dois nós se julgam o principal ao mesmo tempo | 32 |
| **Chain of Responsibility** | Fila de tratadores; qualquer um pode encerrar o pedido | 22 |
| **Chave de lançamento** (*feature flag*) | Liga e desliga uma função sem publicar de novo | 37 |
| ***Checkpoint*** | Marco no log que limita quanto reler após uma queda | 14 |
| **Coesão** | Quanto os elementos de um módulo pertencem uns aos outros | 15 |
| **Colisão** | Duas cópias alteram o mesmo dado antes de se avisarem | 49 |
| **Colunar** | Armazenamento que guarda cada coluna separada | 36 |
| **Command** | Ação guardada como objeto | 22 |
| **Compensação** | Ação nova que neutraliza outra já confirmada | 47 |
| **Composição** | Um objeto *tem* outro, em vez de herdar dele | 18 |
| **Composite** | Item e grupo com a mesma interface | 21 |
| **Condição de corrida** | Resultado errado que depende da ordem de execuções simultâneas | 10 |
| **Confirmação em duas fases** (*2PC*) | Protocolo de tudo ou nada entre bancos, com coordenador | 47 |
| **Confirmação em grupo** | Uma gravação do log que confirma várias transações | 14 |
| **Consenso** | Acordo por maioria entre máquinas sobre uma ordem única (Raft, Paxos) | 34 |
| **Consistência eventual** | Sem novas escritas, as cópias acabam ficando iguais | 34 |
| **Contexto delimitado** | Fronteira em que um modelo e seus dados têm um só sentido e um só dono | 16, 44 |
| **Coreografia** | Serviços reagem a eventos, sem coordenador | 47 |
| **Corte consistente** | Conjunto de backups em que nenhum tem o efeito sem a causa | 46 |
| **CQRS** | Modelos separados para escrever e para ler | 46 |
| **Custo por unidade** | Gasto dividido pelo que se entrega, como centavos por pedido | 29 |
| **Deadlock** | Duas transações esperando uma pela outra | 10, 11 |
| **Decorator** | Embrulho que acrescenta comportamento e repassa | 21 |
| **Defesa em profundidade** | Várias barreiras independentes, porque cada uma falha | 39 |
| **Dependência funcional** | A → B: mesmo A obriga o mesmo B | 8 |
| **Design pattern** | Solução com nome para um problema de design recorrente | 19 |
| **Desnormalizar** | Repetir um dado de propósito para ler mais rápido | 8, 33 |
| **Disjuntor** (*circuit breaker*) | Para de chamar um serviço que está falhando | 42 |
| **Distorção de escrita** (*write skew*) | Transações corretas isoladamente que, juntas, violam uma regra | 10 |
| **DTO** | Objeto só de dados, com o formato que cruza uma fronteira | 24 |
| **Dublê** | Substituto de uma peça real em um teste | 41 |
| **ESB** | Barramento central que roteia, traduz e orquestra serviços | 49 |
| **Escala vertical / horizontal** | Máquina maior / mais máquinas | 30 |
| **Esquema estrela** | Fatos no centro, dimensões em volta | 36 |
| **Estilo de arquitetura** | Forma geral do sistema: blocos, conversa e implantação | 26 |
| **Event sourcing** | Guardar o que aconteceu e calcular o estado a partir disso | 48 |
| **Execução em sombra** | O novo calcula junto, sem responder, para comparar com o antigo | 45 |
| **Fábrica** | Lugar único que decide qual classe criar | 20 |
| **Facade** | Entrada simples para um conjunto complicado | 21 |
| **Failback** | Volta planejada ao banco original depois de uma troca | 32 |
| **Failover** | Troca do nó principal por outro | 32 |
| **Falha metaestável** | Queda mantida pelo próprio esforço de recuperação | 42 |
| **Falha parcial** | Uma peça cai e as outras continuam | 42 |
| **Fantasma** | Linha que surge no meio da transação e altera a resposta de uma consulta | 11 |
| **Ficha de cerca** (*fencing token*) | Número crescente que permite ao destino recusar um dono vencido | 30 |
| **Fila de mortas** (*dead letter*) | Destino das mensagens que falham repetidamente | 43 |
| **Flyweight** | Compartilha o que é igual em muitos objetos | 21 |
| **Folga** | Capacidade deixada livre de propósito | 29 |
| **Fronteira de confiança** | Ponto em que um dado passa de um lugar menos confiável para um mais confiável | 39 |
| **Função de aptidão** | Teste automático de uma característica de arquitetura | 51 |
| **GoF** | Os quatro autores do catálogo original de 23 padrões | 19 |
| **Grafo de precedência** | Quem precisa vir antes de quem; ciclo indica execução incorreta | 11 |
| **Grão** | O que cada linha de um resultado ou tabela de fatos representa | 9, 36 |
| **Hashing consistente** | Distribuição em anel que move poucas chaves ao crescer | 33 |
| **Idempotência** | Repetir não altera o resultado final | 4, 42 |
| **Identificador de correlação** | Código que acompanha uma requisição por todas as peças | 38 |
| **Índice** | Estrutura que acha linhas sem ler a tabela toda | 7, 12 |
| **Índice de cobertura** | Índice que contém tudo o que a consulta pede | 12 |
| **Injeção de dependência** | Receber por parâmetro aquilo de que se precisa | 18 |
| **Instabilidade** | Parte das ligações de um módulo que são de saída | 15 |
| **Interface** | O que se pode pedir a um objeto, sem dizer como ele faz | 18 |
| **Interpreter** | Avalia expressões de uma pequena linguagem de regras | 23 |
| **Invariante** | Regra que precisa ser verdadeira o tempo todo | 17 |
| **Inversão de dependência** | O detalhe depende da regra, não o contrário | 18 |
| **Iterator** | Entrega um item por vez, sem revelar a origem | 23 |
| **Junção externa** | Preserva as linhas sem par (`LEFT JOIN`) | 9 |
| **Lago de dados** | Dados brutos guardados para transformar na leitura | 36 |
| **Lápide** | Registro de que algo foi cancelado, mesmo que ainda não tenha chegado | 47 |
| **Latência / vazão** | Tempo de um pedido / pedidos por segundo | 28 |
| **Lei de Conway** | O sistema tende a copiar a estrutura de quem o constrói | 50 |
| **Lei de Hyrum** | Todo comportamento observável acaba sendo usado por alguém | 40 |
| **Leitor tolerante** | Consumidor que ignora o que não conhece | 40 |
| **Leitura suja** | Ler o que outra transação ainda não confirmou | 11 |
| **LGPD** | Lei brasileira de proteção de dados pessoais | 39 |
| **Linguagem ubíqua** | As mesmas palavras na conversa, no código e nas telas | 16 |
| **LSM** | Estrutura que grava em sequência e funde arquivos depois | 12 |
| **Malha de dados** (*data mesh*) | Cada domínio publica seus dados analíticos como produto | 46 |
| **Mapa de contextos** | Desenho de como os contextos se relacionam e quem se adapta a quem | 16 |
| **Máquina de estados** | Situações e passagens permitidas entre elas | 22, 47 |
| **Mediator** | Centro único de uma conversa de muitos com muitos | 23 |
| **Memento** | Fotografia do estado, para voltar a ela | 23 |
| **Menor privilégio** | Cada usuário recebe só o acesso de que precisa | 9 |
| **Microkernel** | Núcleo mínimo com extensões ligadas por contrato | 26 |
| **Microsserviços** | Serviços por domínio, com dados próprios, publicados sem combinar | 44, 49 |
| **Modelo de domínio** | Objetos do negócio que carregam as próprias regras | 24 |
| **Monólito** | Sistema implantado como unidade única | 15 |
| **Monólito distribuído** | Programas separados que só funcionam e se publicam juntos | 44 |
| **Monólito modular** | Uma unidade de implantação, dividida por domínio com fronteiras | 17 |
| **MVCC** | Várias versões da linha, para que leitura e escrita não se bloqueiem | 10 |
| **N+1** | Uma consulta por item dentro de um laço | 7 |
| **Normalização** | Dividir tabelas para que cada fato fique em um só lugar | 7, 8 |
| **NULL** | Ausência de valor; comparar com ele dá "desconhecido" | 9 |
| **Objeto de valor** | Tipo imutável definido pelo conteúdo, como dinheiro | 24 |
| **Objeto Nulo** | Objeto que cumpre a interface e não faz nada | 19 |
| **Observabilidade** | Capacidade de responder a perguntas novas sobre o sistema em produção | 28, 38 |
| **Observer** | Avisa inscritos sem conhecê-los | 23 |
| **OLTP / OLAP** | Trabalho de transações / trabalho de análise | 36 |
| **Orçamento de erros** | Quanta falha o SLO ainda autoriza no período | 38 |
| **ORM** | Biblioteca que liga objetos a tabelas | 24 |
| **Orquestração** | Um coordenador conduz o fluxo | 47 |
| **Otimizador** | Parte do banco que escolhe o plano de execução | 13 |
| **Página** | Bloco de tamanho fixo, a unidade de leitura do banco | 12 |
| **Papel** (de processo) | O mesmo pacote iniciado de modos diferentes | 37 |
| **Particionamento** (*sharding*) | Dividir as linhas entre vários bancos | 33 |
| **Percentil (p95)** | Valor abaixo do qual ficam 95% das medições | 28 |
| **Pipeline** | Filtros em sequência que transformam um fluxo de dados | 26 |
| **Pirâmide de testes** | Muitos testes rápidos e específicos, poucos lentos e amplos | 41 |
| **PITR** | Restaurar o banco a um instante escolhido | 32 |
| **Plano de consulta** | Sequência de passos escolhida para executar um SQL | 13 |
| **Polimorfismo** | Objetos diferentes atendem ao mesmo pedido, cada um a seu modo | 18 |
| **Ponto de montagem** | Lugar único onde os objetos reais são criados e ligados | 18 |
| **Portas e adaptadores** | O domínio define interfaces; a tecnologia se encaixa nelas | 24 |
| **Postmortem** | Revisão de um incidente, sem culpados e com ações | 38 |
| **Projeção** | Estado calculado a partir de eventos, que pode ser refeito | 48 |
| **Prototype** | Cria copiando um exemplar | 20 |
| **Proxy** | Substituto que controla o acesso ao verdadeiro | 21 |
| **Quantum de arquitetura** | Menor parte que funciona e se implanta sozinha, com seus dados | 44 |
| **Quórum** | Número mínimo de cópias que devem responder | 34 |
| **RAID** | Vários discos que toleram a perda de um | 14 |
| **Ramificação por abstração** | Trocar uma peça interna atrás de uma interface temporária | 45 |
| **Reconciliação** | Comparar registros independentes do mesmo fato para achar divergências | 32, 46 |
| **Refatorar** | Mudar a estrutura sem mudar o comportamento | 25 |
| **Réplica** | Cópia do banco atualizada continuamente | 32 |
| **Repository** | Coleção de objetos do negócio, que esconde o banco | 6, 24 |
| **Reserva com prazo** | Posse temporária guardada como dado, que se libera sozinha | 10 |
| **Restrição** | Limite que já vem decidido e não se negocia | 2 |
| **Resumo de senha** (*hash*) | Valor lento e com sal que permite conferir a senha sem guardá-la | 39 |
| **RPO / RTO** | Quanto se aceita perder / em quanto tempo voltar | 32 |
| **Runbook** | Roteiro do que verificar e fazer quando um alarme toca | 38 |
| **Saga** | Transações locais em sequência, com compensações | 47 |
| **Segredo** | Credencial de programa, guardada fora do código e trocável | 39 |
| **Serializável** | Execução com resultado igual ao de alguma fila | 11 |
| **Serverless** | Funções executadas e cobradas sob demanda | 49 |
| **SGBD** | O programa que gerencia o banco de dados | 7 |
| **Singleton** | Instância única com acesso global | 20 |
| **SLO / SLA** | Objetivo interno / promessa contratual | 28, 38 |
| **SOA** | Serviços reutilizáveis ligados por um barramento central | 49 |
| **SOLID** | Cinco princípios de design orientado a objetos | 18 |
| **SPOF** | Peça cuja falha derruba tudo | 30 |
| **State** | O comportamento muda com a situação do objeto | 22 |
| **Stateless** | Servidor que não guarda nada entre requisições | 30 |
| **Strangler fig** | Substituição gradual de um sistema por outro | 45 |
| **Strategy** | Algoritmos trocáveis com a mesma interface | 22 |
| **STRIDE** | Lista de seis tipos de ameaça para não esquecer nenhum | 39 |
| **Subdomínio** | Parte do negócio: central, de apoio ou genérica | 16 |
| **Template Method** | Roteiro fixo com passos variáveis | 22 |
| **Teste da queda** | Perguntar, entre cada dois passos, o que fica errado se o programa morrer ali | 6 |
| **Teste de caracterização** | Registra o que o código faz hoje, com os defeitos | 25 |
| **Teste de contrato** | Verifica o combinado entre dois programas sem subir os dois | 41 |
| **Teste de unidade / integração** | Uma regra isolada / o código com uma peça real | 6, 9, 41 |
| **Trade-off** | Ganhar uma coisa cedendo outra | 1 |
| **TTL** | Prazo de validade de uma cópia | 31 |
| **Unidade de trabalho** | Reúne as gravações de uma operação e confirma uma vez | 24 |
| **Visão** (*view*) | Consulta com nome, usada como tabela | 9 |
| **Visitor** | Acrescenta operações sem mexer nas classes | 23 |
| **WAL** | Log em que o banco anota mudanças antes de aplicá-las | 10, 14 |
| **Webhook** | Chamada que um sistema faz ao outro para avisar de um fato | 40 |

---
[Sumário](SUMARIO.md)
