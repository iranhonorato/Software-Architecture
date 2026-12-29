# 40. APIs e integração: da chamada local ao contrato

> **Vem do capítulo 5:** o contrato entre frontend e backend. **Do capítulo 17:** a porta de um módulo. **Do capítulo 16:** camada anticorrupção. **Do capítulo 39:** fronteiras de confiança e credenciais.
> **Ao final você saberá:** escolher a forma de integrar dois sistemas, desenhar uma API que dure, mudá-la sem quebrar quem usa e receber avisos de terceiros com segurança.

## O que muda quando a chamada sai de casa

No monólito, `pedidos.buscar_resumo(512)` é uma função. Se ela mudar, as ferramentas apontam todos os usos e se corrige tudo de uma vez. Quando quem chama está em *outro* programa, de *outra* equipe ou empresa:

| | Função | API |
|---|---|---|
| Quem usa | Você sabe, e pode corrigir | Talvez não saiba, e não pode |
| Mudar | Hoje | Em meses, com aviso |
| Custo da chamada | Nanossegundos | Milissegundos |
| Falha | Exceção | Erro, demora ou silêncio |
| Confiança | Mesmo processo | Quem está chamando? |

Uma **API** (*Application Programming Interface*) é a porta do capítulo 17 com uma diferença: **publicada, vira promessa**. O capítulo 42 cuida da linha do silêncio. Este cuida das outras.

## Quatro jeitos de integrar

| Forma | Como | Boa quando | Cuidado |
|---|---|---|---|
| **Arquivo** | Uma planilha por noite | Muito volume, sem pressa, sistemas antigos | Atraso; quem confere se veio completo? |
| **Banco compartilhado** | Os dois leem as mesmas tabelas | Quase nunca, entre sistemas diferentes | Sua estrutura interna virou contrato |
| **API** | Um pede, o outro responde | Precisa da resposta agora | Os dois precisam estar no ar |
| **Mensagem** | Um avisa, o outro lê depois | Reagir a fatos; tolerar demora | Capítulo 43 |

O parceiro que lia as tabelas está na segunda linha. Ninguém pode renomear uma coluna sem derrubá-lo, e nem sabíamos que ele existia.

## Desenhar uma API

**Parta de quem usa, não das tabelas.** A pergunta é "o que o restaurante precisa fazer?", e não "que colunas temos?".

No estilo mais comum, **REST** sobre HTTP, os endereços nomeiam *coisas*, e os verbos do capítulo 4 dizem o que fazer com elas:

```text
GET    /v1/feiras/812/produtos?ate=5000      lista, com filtro
POST   /v1/pedidos                           cria          -> 201 e o endereço do novo
GET    /v1/pedidos/512                       consulta
POST   /v1/pedidos/512/cancelamento          ação do negócio, com nome próprio
```

O que separa uma API boa de uma sofrível são os detalhes:

- **Erros que ajudam.** Código HTTP certo e um corpo estável: `{"codigo": "sem_estoque", "mensagem": "...", "produto_id": 7}`. O programa lê o `codigo`; a pessoa, a `mensagem`.
- **Listas em páginas**, continuando de onde parou (capítulo 9), com um máximo.
- **Unidades no nome:** `preco_centavos`, `criado_em` com fuso horário. Ninguém deve adivinhar.
- **Repetição segura.** Toda criação aceita uma **chave de idempotência**, para que repetir não crie dois pedidos. O capítulo 42 mostra o funcionamento.
- **Granularidade certa.** Se montar uma tela exige 12 chamadas, a API está fina demais. Se toda chamada devolve 200 campos, grossa demais.
- **Limites publicados:** quantas chamadas por minuto, e o que acontece ao passar.
- **Só o que alguém precisa.** Todo campo exposto será usado por alguém, e você o carregará para sempre.

Escreva o contrato em um formato que programas leiam, como o **OpenAPI**. Dele saem documentação, exemplos e testes. Escrevê-lo *antes* do código permite que os dois lados trabalhem em paralelo e que o desenho seja criticado enquanto é barato.

### E os outros estilos?

| Estilo | Ideia | Combina com | Custo |
|---|---|---|---|
| **REST** | Coisas e verbos sobre HTTP | APIs públicas, o caso geral | Várias idas, ou campos demais |
| **GraphQL** | Quem pede escolhe os campos | Muitas telas diferentes sobre os mesmos dados | Consultas caras imprevisíveis; cache difícil |
| **gRPC** | Funções remotas, formato binário e tipado | Conversa interna intensa | Pouco prático no navegador e para depurar |
| **Webhook** | Nós chamamos o parceiro quando algo ocorre | Avisar terceiros | Entregar, repetir, provar quem somos |

Na dúvida, REST. Os outros resolvem dores específicas.

## Mudar sem quebrar

Recorde a assimetria do capítulo 5: acrescentar é seguro, remover quebra. Em detalhe:

| Mudança | Segura? |
|---|---|
| Campo novo na resposta | Sim, *se* quem lê ignora o que não conhece |
| Campo **opcional** novo no pedido | Sim |
| Campo **obrigatório** novo no pedido | **Não** |
| Remover ou renomear campo | **Não** |
| Mudar o sentido ou a unidade | **Não**, e é a pior: ninguém recebe erro |
| Valor novo em uma lista (`situacao: "devolvido"`) | **Depende**, como veremos |
| Regra mais rígida na entrada | **Não** |

Do lado de quem consome, a virtude é ser um **leitor tolerante**: use só os campos de que precisa e ignore o resto.

Quando for preciso quebrar, crie uma **versão** nova (`/v2`) e mantenha a antiga. O caro não é criar; é *aposentar*:

1. anuncie, com data e guia de migração;
2. meça **quem** ainda usa a antiga, pela credencial;
3. avise individualmente;
4. faça pequenas interrupções programadas, para acordar os distraídos;
5. desligue.

Duas versões no ar são toleráveis. Quatro são o sintoma de que ninguém faz o passo 5.

## Do outro lado: consumir a API alheia

Agora somos nós os clientes, e o fornecedor vai mudar sem perguntar. Use a camada anticorrupção do capítulo 16, na forma do Adapter do capítulo 21: *um* lugar traduz nomes, unidades e erros. Guarde ali também o prazo e a política de repetição.

E antes de depender de alguém: qual é o limite de chamadas? Há ambiente de testes? O que fazemos no dia em que sair do ar?

## Situação-problema: a mudança inofensiva que quebrou 12 parceiros

> **A cena.** A Feirinha cria a situação `devolvido` para pedidos. "Só um valor novo, não removemos nada." Na manhã seguinte, 12 parceiros reclamam: programas que travaram, e um que marcou pedidos devolvidos como *entregues* e cobrou por eles.

**O que acontece.** Quem escreveu os programas dos parceiros conhecia quatro situações e tratou as quatro. O que fazer com a quinta ninguém combinou, e cada um inventou uma resposta.

```python
RESPOSTA = {"id": 512, "situacao": "devolvido", "campo_novo": True}
CONHECIDAS = {"pendente": "aguardar", "pago": "separar", "enviado": "acompanhar", "entregue": "cobrar"}


def parceiro_rigido(pedido):
    return CONHECIDAS[pedido["situacao"]]


def parceiro_otimista(pedido):
    if pedido["situacao"] in ("pendente", "pago", "enviado"):
        return CONHECIDAS[pedido["situacao"]]
    return "cobrar"  # "se não é nenhuma das outras, foi entregue"


def parceiro_tolerante(pedido):
    return CONHECIDAS.get(pedido["situacao"], "pausar e avisar uma pessoa")


for parceiro in (parceiro_rigido, parceiro_otimista, parceiro_tolerante):
    try:
        print(f"{parceiro.__name__:<19}", parceiro(RESPOSTA))
    except KeyError as erro:
        print(f"{parceiro.__name__:<19} travou: {erro}")
```

Saída:

```text
parceiro_rigido     travou: 'devolvido'
parceiro_otimista   cobrar
parceiro_tolerante  pausar e avisar uma pessoa
```

**A teoria.** O contrato real não é o que você documentou. É tudo o que alguém pode *observar* e de que passou a depender: a ordem da lista, o texto do erro, o fato de haver só quatro valores. É a **lei de Hyrum**: com usuários suficientes, todo comportamento observável será usado por alguém.

**A solução:**

- **Declarar desde o início** que a lista pode crescer, e o que fazer com o desconhecido: "trate como situação intermediária".
- **Oferecer o que a pessoa realmente quer saber.** Um campo `encerrado: true` ou `cobravel: false` muda menos que uma lista de situações internas.
- **Mandar um valor desconhecido no ambiente de testes**, de propósito, para que os frágeis se revelem cedo.
- **Avisar** antes, mesmo de mudanças "inofensivas".

**O que custa.** Mais texto no contrato e parceiros que não o leem. Por isso a verificação automática do próximo capítulo é tão útil.

## Receber avisos: webhooks

A operadora quer avisar que um pagamento foi aprovado e chama um endereço *nosso*. Qualquer pessoa na internet pode chamar também. Como saber que é ela?

Os dois lados conhecem um segredo, e a mensagem vem **assinada** com ele:

```python
import hashlib
import hmac

SEGREDO = b"combinado-com-a-operadora"


def assinar(corpo, instante):
    return hmac.new(SEGREDO, f"{instante}.{corpo}".encode(), hashlib.sha256).hexdigest()


vistos = set()


def receber(aviso_id, corpo, instante, assinatura, agora):
    if not hmac.compare_digest(assinar(corpo, instante), assinatura):
        return "401 assinatura inválida"
    if abs(agora - instante) > 300:
        return "401 aviso velho demais"
    if aviso_id in vistos:
        return "200 já recebido"
    vistos.add(aviso_id)
    return "200 anotado para processar"


corpo = '{"pedido": 512, "situacao": "aprovado"}'
boa = assinar(corpo, 1000)
print(receber("a1", corpo, 1000, boa, agora=1010))
print(receber("a1", corpo, 1000, boa, agora=1020))
print(receber("a2", corpo.replace("512", "513"), 1000, boa, agora=1010))
print(receber("a3", corpo, 1000, boa, agora=9000))
```

Saída:

```text
200 anotado para processar
200 já recebido
401 assinatura inválida
401 aviso velho demais
```

São três defesas: a assinatura cobre o conteúdo *e* o instante, o prazo impede que alguém reapresente um aviso capturado, e o identificador cuida da repetição legítima, que **vai** acontecer. Responda rápido: anote a tarefa (capítulo 37), devolva 200 e processe depois.

## Um porteiro na entrada

Com vários consumidores, algumas tarefas se repetem em toda rota: conferir a credencial, limitar chamadas, registrar, encaminhar versões. Um **porteiro** (*API gateway*) as reúne na entrada. Ele cuida do que é *igual para todos*. Regra de negócio não entra ali.

## Resumo

- Função se muda hoje; API publicada é promessa.
- Banco compartilhado entre sistemas é contrato escondido.
- Desenhe a partir de quem usa: erros úteis, páginas, unidades, idempotência, limites.
- Acrescentar é seguro só para leitores tolerantes. Mudar o sentido é a pior quebra.
- O contrato real é tudo o que se pode observar. Diga o que fazer com o desconhecido.
- Versão nova é fácil; aposentar a antiga é um projeto.
- Consuma APIs alheias por um tradutor; receba avisos assinados, com prazo e sem repetir.

## Para praticar

1. Alguém propõe `GET /v1/pedidos/512/cancelar`. Quais são os problemas?
2. O parceiro que lia as tabelas precisa migrar. Como conduzir sem derrubá-lo?

<details>
<summary>Respostas comentadas</summary>

1. `GET` promete não alterar nada (capítulo 4). Navegadores, buscadores e caches podem repeti-lo ou buscá-lo antes da hora, e o pedido seria cancelado por um robô. Use `POST /v1/pedidos/512/cancelamento`.
2. Descubra o que ele *faz* com os dados, ofereça uma API para isso e crie, no intervalo, uma visão (capítulo 9) com o formato que ele já usa. A tabela verdadeira fica livre para mudar. Acompanhe pelo registro de acesso e, quando ele deixar de usar a visão, retire o usuário do banco.

</details>

## O problema que fica

Prometemos formatos, códigos de erro e comportamentos. Quem garante que a próxima alteração, feita às pressas numa sexta, não quebra uma dessas promessas sem ninguém notar? E que o *fornecedor* continua cumprindo as dele?

**Fontes:** *The Hard Parts*, cap. 13 (contratos rígidos e frouxos). REST foi descrito por Roy Fielding; o leitor tolerante, por Martin Fowler; a lei de Hyrum, por Hyrum Wright. Os exemplos e a situação-problema são complemento.

---
[← 39. Segurança e privacidade](39-seguranca-e-privacidade.md) · [Sumário](SUMARIO.md) · Próximo: [41. Estratégia de testes →](41-estrategia-de-testes.md)
