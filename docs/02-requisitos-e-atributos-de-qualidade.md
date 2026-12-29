# 2. Requisitos e atributos de qualidade: descobrir o problema

> **Vem do capítulo 1:** o que o sistema faz, como ele se comporta e por que escolher poucas características.
> **Ao final você saberá:** transformar uma conversa em requisitos, separar regra de restrição, escrever um atributo de qualidade que se possa medir e negociar prioridades antes de desenhar qualquer solução.

## A solução disfarçada de pedido

A Ana abre a conversa assim: "preciso de um aplicativo". Isso não é um problema. É uma *solução* que ela imaginou para um problema que ainda não contou.

Algumas perguntas depois:

- *O que acontece hoje?* Os pedidos chegam por mensagem no celular dela.
- *O que dá errado?* Ela esquece pedidos, e dois clientes levam o mesmo queijo.
- *Quando dói mais?* Na sexta à noite, quando todos escrevem juntos.
- *Como você saberia que melhorou?* "Se nenhum pedido se perdesse e eu dormisse na sexta."

A última resposta vale mais que as outras. É o **critério de sucesso**, e nele não há a palavra "aplicativo". Um site simples talvez baste.

> Antes de perguntar *o que construir*, pergunte *o que precisa deixar de acontecer*.

## Três coisas diferentes

Da conversa saem três tipos de informação. Misturá-las é a origem de muita discussão:

| Tipo | Pergunta | Na Feirinha | Dá para negociar? |
|---|---|---|---|
| **Requisito funcional** | O que o sistema faz? | "O cliente monta uma cesta e paga" | Sim: pode ficar para depois |
| **Atributo de qualidade** | Quão bem ele faz? | "A vitrine abre rápido, mesmo na sexta" | Sim: pode ser mais ou menos rigoroso |
| **Restrição** | O que já está decidido? | "Uma pessoa programa. Precisa estar no ar até dezembro" | Quase nunca |

**Atributo de qualidade** é outro nome para as *características de arquitetura* do capítulo 1. É o termo mais comum em especificações.

As restrições merecem atenção porque decidem em silêncio. Prazo, orçamento, tamanho da equipe, leis e sistemas que já existem eliminam opções antes de qualquer comparação. Escreva-as primeiro.

## Entender o negócio pelos fatos

Para descobrir as regras, peça que a Ana conte a história de um pedido *em fatos*, no passado:

```text
cesta montada ─> pedido feito ─> pagamento recebido ─> pedido separado ─> pedido entregue
                      │                  │
                      └> pedido cancelado└> pagamento recusado
```

Para cada fato, três perguntas:

1. **Quem ou o que o provoca?** O cliente, o produtor, o relógio?
2. **Que regra precisa valer?** "Só se cancela antes de separar."
3. **O que pode dar errado?** É aqui que aparecem os requisitos que ninguém disse.

A terceira rende mais. "E se o cliente não buscar?" A Ana nunca tinha pensado nisso, e a resposta muda o sistema: vai ser preciso devolver ao estoque.

Guarde também **as palavras dela**. Se ela diz "banca" e o código diz "loja", toda conversa futura exigirá tradução. O capítulo 16 transforma esse cuidado em método.

## "Rápido" não é requisito

"O site tem de ser rápido, seguro e nunca cair." Ninguém discorda, e por isso a frase não serve para nada. Dois projetos opostos a atendem no papel.

Um atributo de qualidade útil é um **cenário**, com seis partes:

| Parte | Pergunta | Exemplo |
|---|---|---|
| Origem | Quem provoca? | Clientes |
| Estímulo | O que acontece? | Abrem a vitrine |
| Ambiente | Em que condição? | Sexta, 20h, com 300 pessoas juntas |
| Parte afetada | O quê? | A página de produtos |
| Resposta | O que se espera? | A lista aparece completa |
| **Medida** | Como saber? | Em menos de 1 segundo, em 95 de cada 100 aberturas |

Em uma frase: *"Na sexta às 20h, com 300 pessoas, a vitrine abre completa em menos de 1 segundo em 95% das vezes."* Agora dá para projetar, testar e discordar.

O mesmo vale para os atributos que parecem impossíveis de medir:

| Vago | Cenário |
|---|---|
| Fácil de mudar | Uma forma de pagamento nova entra em até 3 dias, sem alterar o cadastro de produtos |
| Seguro | Quem descobre o endereço de um pedido alheio não consegue vê-lo |
| Sempre disponível | No sábado, das 6h às 12h, o site fica fora do ar no máximo 5 minutos |
| Barato | Até R$ 500 por mês enquanto houver menos de mil pedidos |
| Fácil de operar | Uma pessoa sozinha publica uma versão nova em 15 minutos |

Repare na terceira linha. A Ana não precisa do site às 3h de terça. Dizer *quando* importa barateia muito o projeto.

### Um cenário é quase um teste

Escritos assim, os requisitos podem ser conferidos por um programa:

```python
CENARIOS = [
    # (atributo, o que se mede, limite, unidade)
    ("desempenho", "vitrine na sexta às 20h", 1.0, "s"),
    ("disponibilidade", "fora do ar no sábado", 5, "min"),
    ("custo", "gasto por mês", 500, "reais"),
    ("manutenção", "nova forma de pagamento", 3, "dias"),
]
MEDIDO = {
    "vitrine na sexta às 20h": 0.7,
    "fora do ar no sábado": 12,
    "gasto por mês": 380,
}

for atributo, medida, limite, unidade in CENARIOS:
    valor = MEDIDO.get(medida)
    if valor is None:
        situacao = "NÃO MEDIDO"
    else:
        situacao = "atende" if valor <= limite else "NÃO ATENDE"
    print(f"{atributo:<15} {medida:<24} {'?' if valor is None else valor} de {limite} {unidade}: {situacao}")
```

Saída:

```text
desempenho      vitrine na sexta às 20h  0.7 de 1.0 s: atende
disponibilidade fora do ar no sábado     12 de 5 min: NÃO ATENDE
custo           gasto por mês            380 de 500 reais: atende
manutenção      nova forma de pagamento  ? de 3 dias: NÃO MEDIDO
```

Duas linhas pedem ação, e a última é a mais comum nos projetos reais: um requisito que todos citam e ninguém mede. No capítulo 51 essa ideia volta como verificação automática.

## Escolher o que importa

Todos os atributos são desejáveis, e eles brigam entre si:

| Mais de | Costuma custar |
|---|---|
| Segurança | Facilidade de uso, desempenho |
| Disponibilidade | Dinheiro, consistência |
| Desempenho | Simplicidade |
| Flexibilidade | Simplicidade, tempo de entrega |
| Prazo curto | Quase tudo o mais, mais tarde |

Uma conversa que funciona é a da **troca**: não pergunte "disponibilidade é importante?", porque a resposta é sempre sim. Pergunte: *"por R$ 300 a mais por mês, o site volta em 5 minutos em vez de 2 horas. Vale?"* A Ana sabe responder a isso.

Depois classifique:

- **Exigência:** sem isto não serve. Elimina opções. *Não vender o mesmo queijo duas vezes.*
- **Prioridade:** no máximo três. Desempata opções.
- **Desejável:** se vier de graça.

Se tudo virou exigência, ninguém escolheu nada.

## Situação-problema: o requisito que ninguém disse

> **A cena.** O site fica pronto, faz tudo o que foi pedido e é entregue em novembro. Na primeira feira, ninguém separa pedido nenhum. Os produtores estão no galpão, com as mãos molhadas e sem sinal de celular.

**O que acontece.** A Ana foi ouvida; os produtores, não. Ela não omitiu o fato por má vontade. Para ela era *óbvio* demais para mencionar.

**A teoria.** Requisitos têm **partes interessadas** (*stakeholders*): todos os que usam, pagam, operam ou são afetados. Cada uma enxerga um pedaço. O que falta quase nunca está na lista de quem pediu. Está na rotina de quem não foi consultado.

**A solução.** Fazer uma lista de papéis e passar por todos, ainda que rapidamente:

| Papel | O que só ele sabe |
|---|---|
| Ana (dona) | O que dá prejuízo |
| Cliente | O que o faz desistir da compra |
| Produtor | Que o galpão não tem sinal |
| Quem entrega | Que o endereço "perto da igreja" não basta |
| Contador | Que dados a nota exige e por quantos anos guardá-los |
| Quem vai operar | A que horas ninguém pode atender um chamado |

E **observar** uma sexta-feira de verdade. Uma hora no galpão revelaria mais que três reuniões. A saída foi barata: uma lista impressa às 5h da manhã. Descoberta antes, teria custado uma tarde.

**O que custa.** Dias de conversa sem uma linha de código, e a pressa vai reclamar. Limite o esforço: o bastante para as decisões *caras de desfazer* do capítulo 1. O resto se descobre construindo e mostrando.

## Quando parar de perguntar

Requisitos mudam, e a primeira versão estará errada em algum ponto. O objetivo não é uma lista completa. É ter respostas para:

1. Quem usa, e o que precisa deixar de acontecer?
2. Que regras nunca podem ser violadas?
3. Quais restrições já eliminam opções?
4. Quais são os três atributos prioritários, com cenário e medida?
5. O que **não** será feito agora?

A quinta evita mais atrasos que as outras quatro. A Feirinha escreve: *não haverá aplicativo; não haverá entrega fora da cidade; o Festival fica para o ano que vem*.

## Resumo

- Um pedido costuma ser uma solução disfarçada. Procure a dor e o critério de sucesso.
- Separe requisito funcional, atributo de qualidade e restrição.
- Conte o negócio em fatos e pergunte o que pode dar errado em cada um.
- Atributo útil é um cenário com condição e medida.
- Negocie trocas concretas; classifique em exigência, prioridade e desejável.
- O requisito que falta está com quem não foi ouvido.
- Escreva também o que não será feito.

## Para praticar

1. "O sistema deve usar tal banco de dados" é requisito funcional, atributo ou restrição?
2. Reescreva como cenário: "a busca precisa funcionar bem no celular".
3. A Ana quer disponibilidade total, prazo de um mês e custo mínimo. Como conduzir a conversa?

<details>
<summary>Respostas comentadas</summary>

1. Depende do motivo. Se a empresa já paga por ele e a equipe só conhece esse, é restrição. Se é gosto de alguém, é uma solução disfarçada: pergunte qual problema ela resolve.
2. Por exemplo: "um cliente, em um celular simples com rede móvel, digita 'queijo' e vê os primeiros resultados em até 2 segundos, em 95% das buscas". O importante é ter condição e medida.
3. Com trocas. "Em um mês e com este valor, se o servidor quebrar no sábado, voltamos em 2 horas. Para voltar em 5 minutos, são mais três semanas e o dobro por mês." Ela escolhe, e a escolha fica registrada.

</details>

## O problema que fica

Sabemos o que precisa acontecer, o que não pode acontecer e o que importa mais. Quase sempre haverá mais de um jeito de atender a isso. Como escolher entre eles, e como lembrar, daqui a um ano, por que escolhemos assim?

**Fontes:** *Fundamentals*, caps. 4 e 5 (identificar e priorizar características) e 6 (medi-las). O cenário em seis partes segue o formato de *Software Architecture in Practice*, de Len Bass, Paul Clements e Rick Kazman; a história contada em fatos se inspira no *event storming*, de Alberto Brandolini. Ambos são complemento, explicados de conhecimento geral.

---
[← 1. O que é arquitetura](01-o-que-e-arquitetura.md) · [Sumário](SUMARIO.md) · Próximo: [3. Decidir e registrar →](03-decidir-e-registrar.md)
