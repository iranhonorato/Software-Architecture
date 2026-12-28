# 25. Dados distribuídos: cada um com o seu

> **Vem do capítulo 24:** serviços por domínio, idealmente donos dos próprios dados. **Dos capítulos 19 e 23:** consistência eventual e entrega "pelo menos uma vez".
> **Ao final você saberá:** separar um banco em etapas, definir o dono de cada tabela, ler dados alheios e publicar eventos sem perdê-los.

## Vale a pena separar o banco?

Separar dados é mais difícil que separar código. Pese outra vez.

**A favor de separar:**

- **Mudança:** alterar uma coluna quebra quantos serviços? Com banco compartilhado, talvez você nem saiba.
- **Conexões:** 50 serviços × 2 instâncias × 10 conexões = 1.000 conexões, antes mesmo de escalar.
- **Falhas:** o banco comum derruba todos.
- **Tipo:** cada parte pode usar o banco que lhe convém (capítulo 20).

**A favor de manter junto:**

- **Relações:** chaves estrangeiras e junções entre as tabelas.
- **Transações:** gravações que precisam ser atômicas.

Se as duas últimas são fortes entre dois conjuntos de tabelas, eles provavelmente pertencem ao *mesmo* serviço.

## Separando em cinco etapas

*The Hard Parts* propõe um caminho gradual, em que cada etapa é útil e reversível:

1. **Identificar domínios de dados:** agrupar tabelas relacionadas.
2. **Dar um esquema a cada domínio**, ainda no mesmo servidor.
3. **Separar as conexões:** cada serviço acessa *só* o seu esquema. Precisa de dado alheio? Pergunta ao dono. É a etapa mais trabalhosa, pois aqui morrem as junções entre domínios.
4. **Mover os esquemas** para servidores próprios, por replicação ou por cópia.
5. **Virar a chave** e desligar o antigo.

Você pode parar na etapa 3 e já ter quase todo o ganho de *organização*. As etapas 4 e 5 trazem a independência de falha e escala.

## Quem é o dono?

Regra geral: **quem escreve na tabela é o dono**. Os outros pedem. Três situações:

| Situação | Exemplo | Solução |
|---|---|---|
| **Um** escreve | Avaliações | Ele é o dono. Fim |
| **Quase todos** escrevem | Auditoria | Criar um serviço dono; os demais enviam mensagens |
| **Dois** escrevem | `produtos`: catálogo altera descrição, estoque altera quantidade | Ver abaixo |

Para o terceiro caso:

- **Dividir a tabela:** `produtos` fica com o catálogo e `estoque` com o estoque. É a primeira opção a tentar, porque muitas vezes eram dois assuntos espremidos em uma tabela.
- **Delegar:** um é o dono e o outro lhe pede as alterações.
- **Compartilhar** um domínio entre os dois, assumindo o acoplamento.
- **Juntar os serviços:** talvez a divisão fosse um erro.

## Ler o que não é seu

Pagamentos precisa do nome do cliente para o recibo. Quatro caminhos:

| Caminho | Como | Ganho | Preço |
|---|---|---|---|
| **Perguntar** | Chamada ao serviço dono | Simples, dado fresco | Latência; se o dono cai, você para |
| **Copiar colunas** | Guardar o nome na sua tabela, atualizado por eventos | Rápido e independente | Pode estar atrasado; há sincronização a manter |
| **Cache replicado** | Cópia em memória em cada instância, sincronizada | O mais rápido | Só para dados pequenos e que mudam pouco |
| **Domínio compartilhado** | Os dois leem as mesmas tabelas | Junções e consistência | Volta o acoplamento |

Atenção ao "perguntar" dentro de um laço: para listar 100 pagamentos, 100 chamadas. É o N+1 do capítulo 5 com a latência da rede. Ofereça uma chamada em lote: `POST /clientes/buscar` com 100 identificadores.

E a cópia, não viola "cada fato em um lugar só"? Viola, com uma condição que a torna segura: **há um único dono da verdade**. As cópias são só de leitura, e sempre dá para refazê-las.

Para telas que cruzam muitos domínios, leva-se a ideia ao extremo: um banco só de consulta, montado por eventos, no formato exato da tela. Escritas em um modelo, leituras em outro. O nome é **CQRS**. É poderoso e dá trabalho; reserve para onde a dor existe.

## Publicar sem perder: a caixa de saída

O pedido foi gravado e o evento precisa sair:

```py
banco.salvar(pedido)
broker.publicar("PedidoCriado", pedido)   # e se cair entre as duas linhas?
```

É a **escrita dupla**, que já encontramos no cache (cap. 16) e na busca (cap. 20). Inverter a ordem não ajuda: o evento sairia sem que houvesse pedido.

A solução é notar que *uma* transação protege *um* banco, e então colocar as duas coisas no mesmo banco. Grava-se o evento em uma tabela, a **caixa de saída** (*outbox*), na **mesma transação** do pedido. Um processo separado lê a tabela e publica:

```text
┌──────── mesma transação ────────┐
│ INSERT pedidos                  │      publicador        ┌────────┐
│ INSERT caixa_de_saida ──────────┼───> lê, publica, ────> │ broker │
└─────────────────────────────────┘      marca enviado     └────────┘
```

```python
import json
import sqlite3

banco = sqlite3.connect(":memory:")
banco.executescript("""
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, cliente TEXT);
    CREATE TABLE caixa_de_saida (id INTEGER PRIMARY KEY, evento TEXT, enviado INTEGER DEFAULT 0);
""")
broker = []


def criar_pedido(cliente, falhar=False):
    with banco:
        pedido = banco.execute("INSERT INTO pedidos (cliente) VALUES (?)", (cliente,)).lastrowid
        if falhar:
            raise RuntimeError("queda no meio da transação")
        evento = json.dumps({"tipo": "PedidoCriado", "pedido": pedido})
        banco.execute("INSERT INTO caixa_de_saida (evento) VALUES (?)", (evento,))


def publicar_pendentes(cair_antes_de_marcar=False):
    pendentes = banco.execute("SELECT id, evento FROM caixa_de_saida WHERE enviado = 0").fetchall()
    for id, evento in pendentes:
        broker.append((id, evento))
        if cair_antes_de_marcar:
            return
        with banco:
            banco.execute("UPDATE caixa_de_saida SET enviado = 1 WHERE id = ?", (id,))


criar_pedido("beto")
try:
    criar_pedido("carla", falhar=True)
except RuntimeError as erro:
    print("Carla:", erro)

publicar_pendentes(cair_antes_de_marcar=True)  # publicou, mas não marcou
publicar_pendentes()                           # voltou e tentou de novo

print("Pedidos:", banco.execute("SELECT * FROM pedidos").fetchall())
print("Broker: ", broker)
```

Saída:

```text
Carla: queda no meio da transação
Pedidos: [(1, 'beto')]
Broker:  [(1, '{"tipo": "PedidoCriado", "pedido": 1}'), (1, '{"tipo": "PedidoCriado", "pedido": 1}')]
```

O pedido da Carla não existe *e* seu evento também não: coerente. O do Beto existe e o evento saiu **duas vezes**. A caixa de saída garante "pelo menos uma vez", e por isso o consumidor idempotente do capítulo 23 continua obrigatório. Os dois padrões andam em par.

Uma variação é ler o próprio log de transações do banco (capítulo 12) em vez de uma tabela. Chama-se **captura de mudanças** (CDC).

## Situação-problema: o evento velho que apagou o novo

> **A cena.** Beto muda o endereço para "Rua A" e, logo depois, para "Rua B". Entregas recebe os eventos trocados e fica com "Rua A".

**A solução.** O dono numera cada alteração, e a cópia só aceita versões maiores que a sua:

```sql
UPDATE clientes_copia SET endereco = :endereco, versao = :versao
WHERE id = :id AND versao < :versao;   -- evento velho altera 0 linhas
```

É o bloqueio otimista do capítulo 8 atravessando a rede. A mesma linha resolve a duplicata (versão igual, nada muda) e a ordem trocada.

## Situação-problema: restaurar só um dos bancos

> **A cena.** O banco de Pedidos se corrompe às 15h e é restaurado até 14h. Pagamentos e Entregas seguem em 15h. Agora existem pagamentos e coletas de pedidos que, para Pedidos, *nunca existiram*.

**O que acontece.** No monólito, restaurar devolvia *tudo* ao mesmo instante. Com bancos separados, cada um tem o próprio passado, e voltar um deles deixa os outros "no futuro". Restaurar todos até 14h também não é bom: perde-se uma hora de dados sadios, e a operadora do cartão não volta no tempo.

**A teoria.** Um conjunto de backups só é coerente se nenhum contém o *efeito* de algo cuja *causa* falta em outro. Isso é um **corte consistente**, difícil de obter com serviços independentes. Na prática, presume-se que não haverá e prepara-se a reconstrução.

**A solução:**

1. **Aproveitar os eventos.** Se o broker guarda histórico por alguns dias, os eventos de 14h a 15h ainda estão lá. Pedidos pode reconstruir boa parte ouvindo *os próprios eventos*.
2. **Perguntar aos vizinhos.** Pagamentos sabe os números dos pedidos pagos; Entregas tem itens e endereço. As cópias, que não são a verdade, servem de *evidência*.
3. **Saltar os contadores** antes de reabrir, para não reutilizar números que os vizinhos já conhecem (capítulo 17).
4. **Cuidar da caixa de saída.** Ela também voltou no tempo: eventos marcados como enviados às 14h30 podem estar pendentes de novo e serão republicados. Consumidores idempotentes não se importam.
5. **Reconciliar** e listar o que sobrou para uma pessoa.

Repare que as proteções que fizemos por outros motivos (eventos duráveis, idempotência, dono único) são as que tornam a recuperação possível.

## E os relatórios, com os dados espalhados?

O armazém do capítulo 21 lia as tabelas do monólito. Agora são vários bancos, com donos diferentes. Se a carga continuar lendo as tabelas internas de cada serviço, ela volta a acoplar todo mundo: renomear uma coluna em Pagamentos quebra o relatório da Ana, e quem renomeou nem sabia que ele existia.

| Caminho | Como | Preço |
|---|---|---|
| **Consulta federada** | Um programa pergunta a cada serviço na hora e junta | Sempre fresco; lento, e depende de todos no ar |
| **Armazém alimentado por eventos** | Assina os mesmos eventos que os outros serviços | O contrato é o evento, e não a tabela; tem atraso |
| **Malha de dados** (*data mesh*) | Cada domínio publica seus dados analíticos como **produto**, com dono, documentação e qualidade combinada | Exige equipes maduras e uma plataforma comum |

A malha inverte a responsabilidade. No armazém central, uma equipe de dados tenta entender o domínio alheio. Na malha, quem entende de pagamentos publica "pagamentos por dia", e mudanças internas não vazam. É a ideia de contrato do capítulo 3 aplicada à análise. *The Hard Parts* a recomenda para arquiteturas modernas já divididas em serviços e alerta que ela pede coordenação de contratos e convive mal com a exigência de dados perfeitamente sincronizados.

Com três serviços e uma Ana, o armazém alimentado por eventos basta.

## Três jeitos de chegar à consistência eventual

Um cliente encerra a conta, e Pedidos e Pagamentos precisam saber:

| Padrão | Como | Demora | Quando |
|---|---|---|---|
| **Sincronização em segundo plano** | Um processo compara e corrige de tempos em tempos | Minutos a horas | Sistemas distantes. Cuidado: ele escreve nas tabelas dos outros e duplica regras |
| **Orquestrado na requisição** | Um coordenador chama todos enquanto o cliente espera | Imediato, se tudo der certo | Quando a resposta precisa refletir o resultado |
| **Por eventos** | Publica-se `ContaEncerrada`; cada um reage | Normalmente segundos | O padrão mais usado |

Mesmo com eventos, mantenha uma **reconciliação** periódica que *compare e alerte*, sem corrigir às cegas: "há pagamento aprovado sem pedido?". Todo sistema distribuído acumula pequenas divergências; a diferença está em descobrir por um relatório ou por um cliente.

## Resumo

- Separe dados quando mudança, conexões ou falhas doerem mais que perder junções e transações.
- Vá em etapas: domínios, esquemas, conexões, servidores.
- Quem escreve é o dono; cópias são só de leitura.
- Caixa de saída resolve a escrita dupla, em par com o consumidor idempotente.
- Numere as versões: evento velho não pode sobrescrever o novo.
- Restaurar um banco só cria furos entre serviços; planeje reconstruir por eventos e vizinhos.
- Relatórios também precisam de contrato: assinam eventos, não leem tabelas alheias.
- Reconcilie periodicamente.

## Para praticar

1. Entregas consulta o serviço de Clientes a cada tela, e quando Clientes cai, Entregas cai. Que alternativa você propõe?
2. Por que não apagar a caixa de saída e apenas repetir a publicação até conseguir?

<details>
<summary>Respostas comentadas</summary>

1. Guardar em Entregas uma cópia do nome e do endereço, recebida no evento `PedidoCriado`. Além de independente, é mais correto: o endereço é o daquela compra.
2. Porque a repetição vive na memória do programa. Se ele cair durante as tentativas, ninguém mais sabe que havia algo a publicar. A tabela é a memória durável dessa pendência.

</details>

## O problema que fica

Eventos bastam quando os outros só precisam *saber*. Mas na compra os outros podem *recusar*: o estoque foi reservado, o pedido foi criado, e agora o cartão foi negado. Não há `ROLLBACK` que alcance três bancos. Como desfazer?

**Fontes:** *The Hard Parts*, caps. 6, 9, 10 e 14 (malha de dados). Consulta federada: *Database Systems: The Complete Book*, cap. 20. Caixa de saída, CDC e CQRS são complemento.

---
[← 24. Do monólito aos serviços](24-do-monolito-aos-servicos.md) · [Sumário](SUMARIO.md) · Próximo: [26. Sagas →](26-sagas.md)
