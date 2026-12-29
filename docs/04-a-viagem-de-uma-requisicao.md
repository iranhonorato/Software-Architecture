# 4. A viagem de uma requisição

> **Vem dos capítulos 1 a 3:** atributos de qualidade, trade-offs e como comparar alternativas.
> **Ao final você saberá:** o que acontece entre o Enter e a página, e por que dividimos sistemas em frontend, backend e banco de dados.

## Cliente e servidor

Quase tudo na web é uma conversa entre dois papéis:

- **Cliente**: quem pede. O navegador ou o aplicativo do celular.
- **Servidor**: quem responde. Um programa rodando em outro computador, esperando pedidos.

É como um restaurante. O cliente não entra na cozinha: faz um pedido e recebe um prato. Não precisa saber qual fogão foi usado, e a cozinha pode trocar de fogão sem avisar ninguém.

O pedido se chama **requisição** (*request*) e o prato, **resposta** (*response*).

## Passo a passo

Beto digita `feirinha.com.br/produtos`:

```text
 Beto (navegador)          DNS                 Servidor da Feirinha
      |                     |                          |
      |-- onde fica         |                          |
      |   feirinha.com.br?->|                          |
      |<- 203.0.113.10 -----|                          |
      |                                                |
      |---------- GET /produtos (HTTP) --------------->|
      |                                                |-- consulta os dados
      |<--------- 200 OK + conteúdo -------------------|
      |                                                |
   desenha a tela
```

1. **DNS.** Computadores se encontram por números, os endereços IP. O DNS é a agenda de contatos da internet: recebe o nome e devolve o número.
2. **Requisição HTTP.** O navegador manda uma mensagem de texto estruturada para aquele número. HTTP é o formato combinado dessa conversa.
3. **Processamento.** O servidor entende o pedido, busca os dados e monta a resposta.
4. **Resposta.** Volta um código de resultado e o conteúdo.
5. **Desenho.** O navegador transforma o conteúdo em tela.

Na prática há um passo entre 1 e 2: o navegador e o servidor combinam uma chave para cifrar a conversa. É o **HTTPS**, e hoje não há motivo para usar HTTP sem ele.

## Lendo uma conversa HTTP

A requisição:

```http
GET /produtos?categoria=queijo HTTP/1.1
Host: feirinha.com.br
Accept: application/json
```

A resposta:

```http
HTTP/1.1 200 OK
Content-Type: application/json

[
  {"id": 7, "nome": "Queijo da Serra", "preco_centavos": 4500}
]
```

O formato entre colchetes é **JSON**, o mais usado para trocar dados na web. E o preço está em centavos, como número inteiro, de propósito: computadores guardam números decimais com pequenas imprecisões, e dinheiro não tolera isso.

### Os verbos

| Método | Significa | Exemplo | Repetir muda algo? |
|---|---|---|---|
| `GET` | Quero ler | `GET /produtos/7` | Não |
| `POST` | Quero criar | `POST /pedidos` | **Sim**, pode criar dois |
| `PUT` | Substitua por isto | `PUT /produtos/7` | Não, o resultado final é o mesmo |
| `DELETE` | Apague | `DELETE /cesta/itens/3` | Não, continua apagado |

Guarde a última coluna. Uma operação que pode ser repetida sem alterar o resultado final é chamada de **idempotente**. Isso parece detalhe agora e será decisivo no capítulo 42, quando a rede começar a falhar.

### Os códigos de resposta

O primeiro dígito conta a história:

- **2xx**: deu certo. `200 OK`, `201 Created`.
- **3xx**: está em outro lugar. `301 Moved Permanently`.
- **4xx**: o *pedido* tem problema. `400` malformado, `401` não identificado, `403` proibido, `404` não existe.
- **5xx**: o *servidor* tem problema. `500` erro interno, `503` indisponível.

A diferença entre 4xx e 5xx diz de quem é a responsabilidade. Repetir um pedido que deu `400` é inútil: ele continuará errado. Repetir um que deu `503` pode funcionar daqui a pouco.

## As três partes

Olhando para a viagem, aparecem três trabalhos de naturezas diferentes:

```text
┌──────────────┐   HTTP   ┌──────────────┐   SQL   ┌──────────────┐
│   FRONTEND   │ ───────> │   BACKEND    │ ──────> │    BANCO     │
│ mostra e     │ <─────── │ decide       │ <────── │ lembra       │
│ coleta       │   JSON   │              │ linhas  │              │
└──────────────┘          └──────────────┘         └──────────────┘
  no aparelho               no nosso                  no nosso
  do cliente                servidor                  servidor
```

- **Frontend** *mostra e coleta*. Roda no aparelho do Beto.
- **Backend** *decide*. Verifica se há estoque, calcula o total, cobra.
- **Banco de dados** *lembra*. Continua sabendo dos pedidos depois que tudo é desligado.

No restaurante: salão, cozinha e despensa.

### Por que separar?

Porque cada parte muda por motivos diferentes e vive em um lugar diferente. O visual muda por gosto; a regra de desconto, por estratégia; os dados quase não podem mudar de formato sem cuidado. Separadas, é possível reformar o salão sem mexer na despensa.

E o custo? Existe, como sempre. Agora há duas conversas onde antes haveria uma chamada de função. Conversas demoram, podem falhar e precisam de um formato combinado. Para quase todo sistema web a troca vale a pena, mas é uma troca.

### Onde as partes rodam

Atenção a uma confusão comum. Separar *responsabilidades* não é o mesmo que separar *máquinas*. No primeiro dia, o backend e o banco da Feirinha rodam no mesmo computador alugado:

```text
Decisão:  um servidor só para backend e banco.
Porquê:   barato e simples; são poucas visitas por dia.
Custo:    se a máquina quebra, tudo para. Os dois disputam a mesma memória.
```

É o "um servidor só" que abre *System Design Interview*, e é um começo perfeitamente digno.

## Situação-problema: 500 cliques no mesmo instante

> **A cena.** Às 10h00 abre a venda do Festival. Quinhentas pessoas clicam no assento A12 "ao mesmo tempo". O que o servidor enxerga? Quem clicou primeiro?

**O que acontece.** Cada clique vira uma requisição que viaja por um caminho próprio. Beto clica primeiro, mas está no 4G do ônibus; Carla clica 50 ms depois, em fibra ótica. A de Carla chega antes:

```text
        clique      chegada ao servidor
Beto    10:00:00.000 ─────────────────> 10:00:00.180
Carla   10:00:00.050 ────> 10:00:00.065
```

No servidor, as conexões entram em uma **fila de espera** do sistema operacional. O programa retira algumas por vez, tantas quantas consegue atender em paralelo. Se a fila enche, as conexões excedentes são recusadas ou expiram.

**A teoria.** Três consequências que valem para o resto do livro:

1. **O servidor não conhece a ordem dos cliques**, só a das chegadas. E o horário enviado pelo aparelho não serve de prova: pode estar errado ou ter sido adulterado.
2. **A ordem de chegada também não é a ordem de conclusão.** Duas requisições atendidas em paralelo avançam em ritmos imprevisíveis, e a segunda pode terminar antes.
3. **Logo, alguém precisa criar uma ordem.** Se 500 disputam uma coisa só, tem de existir *um único ponto* por onde todos passem, um de cada vez.

**A solução.** Esse ponto será o banco de dados, e o mecanismo está no capítulo 10. Por ora, fica a mudança de pergunta. Não é "quem clicou primeiro?", impossível de saber com justiça, e sim "**quem o árbitro registrou primeiro?**". Se a Ana quiser justiça de verdade, precisará de outra regra, como fila com senha ou sorteio, anunciada antes.

## Resumo

- Cliente pede, servidor responde; DNS traduz nome em endereço; HTTP é o formato da conversa.
- 4xx é erro de quem pediu, 5xx é erro de quem responde.
- Operação idempotente pode ser repetida sem mudar o resultado final.
- Frontend mostra, backend decide, banco lembra.
- Separar responsabilidades não exige separar máquinas.
- A ordem dos cliques não chega ao servidor; quem precisa de ordem precisa de um árbitro.

## Para praticar

1. Beto clica em "Comprar", a internet cai e ele não vê resposta alguma. O pedido foi feito?
2. Um site devolve `200 OK` com o texto "Erro: produto não existe". Qual é o problema?

<details>
<summary>Respostas comentadas</summary>

1. **Não dá para saber.** A requisição pode ter se perdido na ida (não foi feito) ou a resposta na volta (foi feito). Essa incerteza é a raiz de muitos problemas de sistemas distribuídos e volta no capítulo 42.
2. Quem consome a resposta automaticamente lê o código, vê sucesso e segue em frente. O correto é `404`.

</details>

## O problema que fica

Temos três partes. Vamos abrir uma por vez, na ordem em que o cliente as encontra. Primeiro, a que roda no aparelho dele e que, portanto, **não controlamos**.

**Fontes:** *System Design Interview*, cap. 1; *Fundamentals*, cap. 9 (cliente/servidor e três camadas). A explicação de verbos e códigos HTTP é complemento deste texto.

---
[← 3. Decidir e registrar](03-decidir-e-registrar.md) · [Sumário](SUMARIO.md) · Próximo: [5. Frontend →](05-frontend.md)
