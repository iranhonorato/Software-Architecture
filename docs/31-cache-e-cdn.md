# 31. Cache e CDN: não responda duas vezes a mesma pergunta

> **Vem do capítulo 30:** vários servidores sem estado, todos pressionando um banco. **Do capítulo 28:** memória é muito mais rápida que disco, distância custa caro e lê-se mil vezes mais do que se compra.
> **Ao final você saberá:** usar cache, escolher por quanto tempo confiar nele e evitar as armadilhas clássicas.

## A ideia

**Cache** é uma cópia guardada em lugar mais rápido ou mais próximo. Você já faz isso: o sal fica na bancada, não na despensa.

A lista de produtos é consultada centenas de vezes por segundo e muda algumas vezes por hora. Em vez de perguntar ao banco sempre, guardamos a resposta em memória, num programa compartilhado por todos os servidores (Redis e Memcached são os mais conhecidos).

```text
Servidor ──1. tem?──> Cache
    |                   |
    |<── sim (acerto) ──┘
    |
    └── não (falha): 2. pergunta ao banco  3. guarda no cache  4. responde
```

Esse fluxo, em que a aplicação consulta o cache e depois o banco, chama-se **cache-aside**. (*System Design Interview* o apresenta como *read-through*. A rigor, nesse outro nome é o próprio cache que busca no banco. Você verá os termos misturados.)

```python
class Cache:
    def __init__(self, relogio):
        self.dados = {}
        self.relogio = relogio

    def pegar(self, chave):
        valor, expira_em = self.dados.get(chave, (None, 0))
        return valor if self.relogio() < expira_em else None

    def guardar(self, chave, valor, ttl):
        self.dados[chave] = (valor, self.relogio() + ttl)

    def apagar(self, chave):
        self.dados.pop(chave, None)


agora = 0
cache = Cache(relogio=lambda: agora)
banco = {"queijo": 4500}
idas_ao_banco = 0


def preco(produto):
    global idas_ao_banco
    valor = cache.pegar(produto)
    if valor is None:
        idas_ao_banco += 1
        valor = banco[produto]
        cache.guardar(produto, valor, ttl=60)
    return valor


for _ in range(1000):
    preco("queijo")
print("1000 leituras, idas ao banco:", idas_ao_banco)

banco["queijo"] = 5000  # o produtor reajusta
print("t=0s   cache diz", preco("queijo"), "| banco diz", banco["queijo"])
agora = 61
print("t=61s  cache diz", preco("queijo"), "| banco diz", banco["queijo"])
```

Saída:

```text
1000 leituras, idas ao banco: 1
t=0s   cache diz 4500 | banco diz 5000
t=61s  cache diz 5000 | banco diz 5000
```

O ganho e o custo na mesma tela: mil leituras com uma ida ao banco, e uma janela em que o cache **mente**.

## Quanto tempo confiar?

O **TTL** (*time to live*) é o prazo de validade da cópia. Curto demais, o cache quase não ajuda. Longo demais, mostra dados velhos. A pergunta certa é *qual é o prejuízo de mostrar isto desatualizado?*

| Dado | TTL razoável | Porquê |
|---|---|---|
| Descrição do produto | Horas | Mudança rara e inofensiva |
| Lista da vitrine | 1 minuto | Um atraso pequeno não incomoda |
| Estoque exibido | Segundos | É só um aviso; quem garante é o banco |
| **Preço na hora de cobrar** | **Não use cache** | Errar custa dinheiro e confiança |

Repare na terceira linha. A vitrine pode dizer "resta 1" com atraso porque o `UPDATE ... WHERE estoque >= 1` do capítulo 10 impede a venda indevida. **O cache informa; o banco decide.**

### Apagar quando mudar

Além do prazo, podemos invalidar a cópia ao alterar o dado:

```py
def reajustar(produto, novo_preco):
    banco[produto] = novo_preco
    cache.apagar(produto)      # a próxima leitura busca o valor novo
```

Apague em vez de sobrescrever: se dois reajustes ocorrem juntos, as escritas no cache podem chegar em ordem trocada e deixar o valor velho. E mantenha o TTL *mesmo assim*, pois o programa pode cair entre as duas linhas. O prazo é a rede de proteção.

Por que não há garantia total? Porque banco e cache são dois sistemas, e uma transação só protege um banco (capítulo 10). É a primeira vez que duas cópias do mesmo dado podem discordar. Não será a última.

## Situação-problema: o preço velho que não vai embora

> **A cena.** O produtor reajusta o queijo de R$ 45 para R$ 50. O código grava no banco e apaga a chave do cache, como manda o figurino. Mesmo assim, o site mostra R$ 45 por mais uma hora.

**O que acontece.** Uma leitura estava em andamento e se entrelaçou com a mudança:

```text
Leitor                             Escritor
cache vazio
lê do banco: 4500
                                   grava 5000 no banco
                                   apaga a chave do cache
guarda 4500 no cache  <- a cópia velha chegou DEPOIS da limpeza
```

**A teoria.** É a corrida do capítulo 10 entre *dois sistemas*. "Ler do banco e guardar no cache" também é um "ler, decidir, gravar", e o valor pode envelhecer no caminho.

**A solução**, conforme o prejuízo:

- **Prazo curto.** O erro ainda ocorre, mas dura pouco. Basta na maioria dos casos, e é por isso que o TTL nunca é dispensável.
- **Versão.** Cada valor carrega o número de versão da linha, e o cache só aceita uma versão maior que a que já tem. Para funcionar, a escrita deve deixar no cache a *versão nova* em vez de apenas apagar a chave. É a ficha de cerca do capítulo 30 com outro nome.
- **Não usar cache** onde errar é inaceitável.

## Situação-problema: 500 pessoas olhando o mesmo assento

> **A cena.** O mapa do Festival fica em cache por 2 segundos. O A12 é reservado, e por 2 segundos centenas de pessoas ainda o veem livre e tentam comprá-lo.

Isso é um defeito? **Não**, desde que a reserva passe pelo banco. O cache errou *a exibição*; o `UPDATE` com condição protegeu *a regra*. As tentativas excedentes recebem `409` e a tela sugere outros lugares (capítulo 5).

O cache pode até ajudar na disputa: assim que o A12 é reservado, grava-se `A12: ocupado` com o mesmo prazo da reserva, e os pedidos seguintes são recusados sem tocar no banco. Só há uma direção segura para essa informação: o cache pode **recusar cedo**, mas nunca **autorizar**. Se ele disser "ocupado" por engano, perde-se uma venda por alguns segundos. Se dissesse "é seu" por engano, haveria dois donos.

## Três armadilhas

**Debandada** (*cache stampede*). A lista da vitrine expira às 10h00 de sábado, e 200 requisições percebem juntas e vão todas ao banco. *Remédios:* deixar só uma recalcular enquanto as outras esperam ou usam a cópia velha; sortear um pouco os prazos para que nem tudo expire junto.

**Depender do cache para sobreviver.** O cache reinicia vazio e o banco recebe 100% das leituras de uma vez, o que não ocorria há meses. *Remédio:* teste esse cenário. Se o banco não aguenta sem o cache, o cache deixou de ser otimização e virou peça crítica, que precisa de redundância.

**Vazar dados entre pessoas.** Guardar a resposta de `/minha-conta` com a chave `/minha-conta` faz a Carla ver os dados do Beto. *Remédio:* a chave precisa conter *tudo* que altera a resposta, como em `conta:beto`.

## Quando a memória enche

O cache é menor que o banco, então algo precisa sair. A política mais comum é **LRU**: sai o que está há mais tempo sem uso. Funciona porque o acesso costuma ser concentrado, com poucos produtos respondendo pela maioria das visitas.

Acompanhe a **taxa de acerto**. Com 95%, o banco recebe 5% das leituras. Se subir para 98%, recebe 2%: parece pouca diferença, mas é menos da metade da carga.

## CDN: o cache perto do cliente

Uma foto guardada em São Paulo demora a chegar em Manaus. Uma **CDN** é uma rede de servidores espalhados que guardam cópias de arquivos **estáticos**: imagens, CSS, JavaScript.

```text
Cliente em Manaus ──> CDN em Manaus ──(só na 1ª vez)──> Origem em São Paulo
```

A primeira visita busca na origem; as seguintes, não. Ganham todos: o cliente recebe mais rápido e nossos servidores deixam de entregar 25 GB de fotos.

E ao trocar o logotipo? Em vez de pedir à CDN que esqueça o antigo, **mude o nome do arquivo**: `logo.a1b2.png` vira `logo.c3d4.png`. Um nome nunca muda de conteúdo, então o TTL pode ser de um ano.

O próprio navegador é mais uma camada:

```http
Cache-Control: public, max-age=31536000, immutable     (arquivos com versão no nome)
Cache-Control: private, no-store                       (dados pessoais)
```

> **Crescer não é dividir.** A maior parte das leituras deixou de chegar ao banco, e nenhuma fronteira do código mudou. Se um serviço de catálogo tivesse sido criado para "aliviar o banco", faria as mesmas consultas, com uma rede a mais.

## Como testar

Não escreva `sleep(60)` para ver se o cache vence. O `Cache` deste capítulo recebe o **relógio** por parâmetro, e o teste avança o tempo sozinho: em `t=59` ainda vale, em `t=60` não. Teste também o que não se vê: que duas pessoas diferentes *não* recebem a mesma cópia, e que o sistema continua certo, só mais lento, com o cache **desligado**.

## Resumo

- Cache troca frescor por velocidade.
- TTL se decide pelo prejuízo de estar desatualizado.
- Apague ao alterar e mantenha o prazo como rede de proteção.
- O cache informa, o banco decide. Ele pode recusar cedo, nunca autorizar.
- Uma leitura atrasada pode regravar o valor velho após a limpeza: mantenha prazo ou versão.
- CDN aproxima arquivos estáticos; versione pelo nome.

## Para praticar

1. A taxa de acerto cai de 95% para 90%. Quanto aumenta a carga no banco?
2. Alguém sugere guardar o saldo do vale-compras em cache por 5 minutos. O que você responde?

<details>
<summary>Respostas comentadas</summary>

1. As falhas vão de 5% para 10%: a carga de leitura **dobra**.
2. Para exibir no topo da página, com um prazo menor, talvez. Para autorizar uma compra, não: o cliente gastaria o mesmo saldo várias vezes. A decisão deve ser no banco.

</details>

## O problema que fica

O site voa. Temos vários servidores e um cache redundante, mas faça a pergunta do capítulo 30 para o banco: *e se este sumir?* Hoje, a resposta é: a Feirinha acaba. Não só cai; perde todos os pedidos.

**Fontes:** *System Design Interview*, cap. 1. Debandada e chaves de cache são complemento.

---
[← 30. Escalando a aplicação](30-escalando-a-aplicacao.md) · [Sumário](SUMARIO.md) · Próximo: [32. Resiliência do banco →](32-resiliencia-do-banco.md)
