# 44. Do monólito aos serviços

> **Vem dos capítulos 15 e 17:** acoplamento, coesão e módulos por domínio. **Dos capítulos 42 e 43:** o preço da rede e como conversar por mensagens.
> **Ao final você saberá:** se vale a pena dividir, onde cortar, de que tamanho e o que precisa existir antes.

## O motivo certo

"Microsserviços são modernos" não é motivo. Dividir troca chamadas de função por chamadas de rede e transações por consistência eventual. É preciso que algo pague essa conta.

A Feirinha de 40 pessoas tem dores concretas:

- cinco equipes esperam na mesma fila de implantação, e um defeito em cupons segura a correção de pagamentos;
- a busca precisa de 20 servidores no sábado e o cadastro, de 2, mas tudo escala junto;
- um vazamento de memória nos relatórios derrubou as vendas.

São as fraquezas do capítulo 15: implantação, escala e falha *em bloco*. Papéis e chaves de lançamento (capítulo 37) aliviaram as três por um bom tempo. Só que todos ainda publicam o mesmo pacote, e cada servidor da busca carrega o sistema inteiro. Quando o que resta custa mais que a rede, dividir faz sentido.

Um critério de *Fundamentals* ajuda: **um único conjunto de características de arquitetura serve ao sistema inteiro?** Se sim, o monólito atende. Se partes diferentes precisam de características diferentes, há argumento para distribuir.

## O espectro

Não é uma escolha entre dois extremos:

| Estilo | Unidades | Banco | Bom quando |
|---|---|---|---|
| Monólito modular | 1 | 1 | Uma ou poucas equipes |
| **Baseado em serviços** | 4 a 12, grandes | Geralmente compartilhado | Quer implantar separado *mantendo transações* |
| Microsserviços | Dezenas ou mais | Um por serviço | Muitas equipes, necessidades muito distintas |

A linha do meio é a mais esquecida e resolve boa parte dos casos. Como o banco segue compartilhado, as junções e o ACID dentro de cada serviço continuam funcionando.

Há ainda estilos que organizam o sistema por eventos, por memória compartilhada ou por funções avulsas. Os capítulos 48 a 50 tratam deles, depois que soubermos o que a rede faz com os dados.

E é possível parar em qualquer ponto. Extrair *dois* serviços e deixar o resto no monólito é um destino legítimo, não uma migração inacabada.

## Onde cortar

Corte por **domínio**, nunca por camada. Um "serviço de banco de dados" e um "serviço de regras" obrigariam a mexer nos dois a cada mudança.

A fronteira é o **contexto delimitado** do capítulo 16: uma região em que as palavras têm um só sentido e que, agora, passa também a ser dona dos próprios dados. "Produto" no catálogo tem foto e descrição; na entrega, tem peso e fragilidade. Lá era um limite de assunto dentro do mesmo programa. Aqui ele pode virar um limite de programa, e *só alguns* precisam virar.

Se você fez o monólito modular, já tem os cortes.

### De que tamanho?

*The Hard Parts* propõe pesar dois grupos de forças.

**Razões para separar:**

| Força | Pergunta |
|---|---|
| Escopo | Faz coisas sem relação entre si? |
| Volatilidade | Uma parte muda toda semana e o resto, nunca? |
| Escala | Uma parte recebe mil vezes mais carga? |
| Falhas | Uma parte instável derruba as outras? |
| Segurança | Uma parte lida com dados mais sensíveis? |
| Extensão | Vai ganhar variações constantemente? |

**Razões para manter junto:**

| Força | Pergunta |
|---|---|
| Transação | Precisam gravar tudo ou nada? |
| Conversa | Uma vive chamando a outra? |
| Código comum | Compartilham muita regra de negócio? |
| Dados | As tabelas são muito ligadas? |

O erro comum é olhar só o primeiro grupo. Exemplo: separar *Pedidos* de *Estoque*?

- A favor: equipes diferentes, ritmos diferentes.
- Contra: toda venda grava nos dois, com transação, e um chama o outro sempre.

A Ana decide mantê-los **juntos**. Já *Notificações* não participa de transação alguma e pode atrasar: **separa**. *Pagamentos* lida com cartões: **separa**, pela segurança, aceitando o preço que veremos no capítulo 47.

### Sinais de que cortou errado

- Dois serviços são sempre implantados juntos.
- Uma tela provoca dez chamadas em cadeia. A 100 ms cada, é 1 segundo só de espera.
- Se um cai, todos param.

Isso é um **monólito distribuído**: o acoplamento de um com os custos do outro. (Era o caso do primeiro exercício do capítulo 15.) O remédio é juntar de volta, sem vergonha.

## O quantum

*The Hard Parts* chama de **quantum de arquitetura** a menor parte implantável de forma independente que funciona sozinha, *incluindo seus dados*. É um bom detector de ilusões: cinco serviços sobre um banco só formam **um** quantum. Se o banco cai, caem os cinco. Independência de verdade exige separar os dados, o assunto do capítulo 46.

## O que passa a ser necessário

- **Porteiro:** ponto único de entrada (a Facade do capítulo 21, em escala de sistema), que cuida de autenticação, limite de taxa e roteamento.
- **Descoberta de serviços:** com instâncias surgindo e sumindo, alguém precisa saber onde está cada uma.
- **Observação centralizada:** logs em um só lugar e rastros por requisição (capítulos 28 e 38). Sem isso, investigar um erro é arqueologia.
- **Implantação automatizada:** o que era um processo manual tolerável, vezes 15, deixa de ser.
- **Tratamento uniforme de prazo, repetição e segurança.** Pode ser uma biblioteca comum ou um ***sidecar***: um programa auxiliar ao lado de cada serviço que cuida da comunicação. O conjunto deles forma uma *service mesh*.

A Parte VI preparou esse terreno: operação, segurança, APIs, testes de contrato e defesas contra a rede. Se a equipe ainda não tem implantação automática nem monitoramento, comece por aí. Essas práticas melhoram também o monólito.

## E o frontend?

Há três arranjos comuns:

- **Frontend único** que fala com o porteiro. O mais simples, mas a tela vira o ponto onde todas as equipes se encontram.
- **Backend para o frontend (BFF):** um backend fino por tipo de cliente. O celular recebe uma resposta enxuta; o painel web, uma completa. O BFF junta várias chamadas em uma.
- **Microfrontends:** cada equipe entrega também seu pedaço da tela. Dá autonomia máxima, ao custo de páginas mais pesadas e do risco de cada pedaço ter uma aparência.

O raciocínio é o mesmo dos serviços: microfrontends resolvem um problema de *muitas equipes*. Com uma ou duas, são só custo.

## Resumo

- Divida por dores medidas: implantação, escala, falha, segurança.
- Há um meio-termo entre monólito e microsserviços, e parar nele é legítimo.
- Corte por domínio; pese razões para separar *e* para juntar.
- Vários serviços com um banco só ainda falham juntos.
- Crescer não é motivo suficiente. Ter operação, contratos e testes prontos é condição.

## Para praticar

1. Uma equipe de 4 pessoas quer 12 microsserviços para um produto que ainda vai ser lançado. O que você diria?
2. Um serviço de notificações envia SMS, e-mail e carta. Um ou três serviços?

<details>
<summary>Respostas comentadas</summary>

1. Que as fronteiras ainda vão mudar, e mover uma fronteira entre serviços é muito mais caro que entre módulos. E são 12 implantações para 4 pessoas. Monólito modular primeiro.
2. Só pela função, um, pois é coeso. Mas olhe as outras forças. *The Hard Parts* usa este exemplo: se o código das cartas muda toda semana e o resto quase nunca, ou se o SMS recebe 220 mil envios por minuto e a carta 1, há motivo para separar.

</details>

## O problema que fica

Decidimos extrair Notificações e Pagamentos. Mas a Feirinha vende todo dia, e não há um domingo livre para trocar o motor. Como sair de um desenho e chegar ao outro com o sistema no ar, e com um caminho de volta?

**Fontes:** *The Hard Parts*, caps. 2 a 8; *Fundamentals*, caps. 7, 13, 17 e 18. Monólito distribuído é complemento.

---
[← 43. Mensagens e eventos](43-mensagens-e-eventos.md) · [Sumário](SUMARIO.md) · Próximo: [45. Evolução e migração →](45-evolucao-e-migracao.md)
