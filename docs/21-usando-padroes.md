# 21. Usando padrões com critério

> **Vem dos capítulos 14 a 20:** princípios e o catálogo. **Do capítulo 1:** todo ganho tem custo, e o porquê importa mais que o como.
> **Ao final você saberá:** partir do sintoma para o padrão, distinguir os parecidos, refatorar código em uso com segurança e reconhecer os antipadrões.

## Do sintoma ao padrão

Ninguém acorda precisando de um Strategy. Acorda com uma dor. Leia esta tabela da esquerda para a direita, nunca ao contrário:

| Sintoma | Experimente antes | Se não bastar | Cap. |
|---|---|---|---|
| A mesma escada de `if` sobre o tipo em vários lugares | Um dicionário de funções | Strategy, com fábrica | 16, 18 |
| `if cupom is not None` por toda parte | Um valor padrão | Objeto Nulo | 15 |
| `if estado == ...` em cada operação | Uma tabela de passagens | State | 18 |
| Nomes e códigos de um fornecedor espalhados | Uma função de tradução | Adapter | 17 |
| Para fazer algo simples, chamam-se seis peças em ordem | Uma função | Facade | 17 |
| Uma subclasse para cada combinação | Um parâmetro | Decorator ou Bridge | 17 |
| Registro e permissão repetidos em toda função | Uma função auxiliar | Decorator, Proxy ou corrente | 17, 18 |
| Um módulo chama cinco só para avisar | Uma lista de funções | Observer | 19 |
| Ninguém sabe quem fez o quê, nem como desfazer | Uma tabela de registro | Command | 18 |
| Teste de regra que precisa de banco | Receber por parâmetro | Repository | 14, 20 |
| Metade da operação gravada | Mover o `COMMIT` para quem coordena | Unidade de trabalho | 20 |

A coluna do meio é a mais importante. **Muitas vezes ela basta.**

## Os que se confundem

O desenho engana. Pergunte a intenção:

| Dupla | Pergunta que separa |
|---|---|
| Strategy × State | Quem usa escolhe (Strategy), ou o objeto muda sozinho (State)? |
| Strategy × Template Method | Troca o algoritmo inteiro, ou só alguns passos? |
| Decorator × Proxy | Acrescenta e repassa, ou decide *se* repassa? |
| Adapter × Facade | Encaixa numa interface que já existe, ou cria uma mais simples? |
| Adapter × Bridge | Remenda o que nasceu separado, ou planeja a separação? |
| Observer × Mediator | Cada um reage, ou alguém conduz? |
| Command × Memento | Guarda o que foi feito, ou como estava? |
| Factory Method × Abstract Factory | Um objeto, ou uma família que combina? |

Se, depois da pergunta, ainda houver dúvida sobre o nome, não discuta o nome. Combine o que a peça faz e siga.

## Padrões andam juntos

Um pedido pago na Feirinha, com os nomes que aprendemos:

```text
POST /pedidos
   │
   ├─ corrente de conferências            Chain of Responsibility (18)
   ├─ criar_pedido()                      Camada de serviço (20), uma Facade (17)
   │    └─ unidade de trabalho            Unidade de trabalho (20)
   │         ├─ repositórios              Repository (20)
   │         ├─ frete escolhido           Strategy (18)
   │         └─ passagem para PAGO        State (18)
   └─ após o COMMIT: avisos               Observer (19)

Cobrança do cartão:  fábrica (16) ──> Decorator (17) ──> Adapter (17) ──> operadora
```

Dá a impressão de que foi tudo planejado. Não foi: cada peça entrou quando uma dor apareceu. Num dia qualquer, metade delas ainda era uma função simples, e estava certo assim.

## Situação-problema: a função de 400 linhas, com a loja aberta

> **A cena.** `calcular_total` cresceu por três anos. Mistura cupom, frete e produtor parceiro. Cada mudança quebra outra coisa, e a pessoa que a escreveu saiu. A Ana quer um tipo novo de cupom até sexta.

**Por que é difícil.** Ninguém sabe *tudo* o que a função faz. Reescrevê-la "do jeito certo" é apostar que lembramos de todos os casos.

**A teoria.** **Refatorar** é mudar a estrutura *sem mudar o comportamento*. Se os dois mudam juntos e o resultado é diferente, não há como saber se é defeito ou intenção. Daí a regra: **ou se muda a estrutura, ou o comportamento; nunca os dois no mesmo passo.** E "comportamento" é o que o código faz hoje, não o que deveria fazer. Um teste que registra o que ele faz hoje chama-se **teste de caracterização**.

**A solução.** Pequenos passos, comparando o antigo com o novo:

```python
from itertools import product


def total_antigo(centavos, cupom, entrega):  # um resumo das 400 linhas
    t = centavos
    if cupom == "FEIRA10":
        t = int(t * 0.9)
    elif cupom == "MENOS5":
        if t > 500:
            t = t - 500
    if entrega == "correio":
        if centavos < 20000:
            t = t + 1200
    elif entrega == "motoboy":
        t = t + 1500
    return t


# A estrutura nova: duas famílias de estratégias, cada uma em seu lugar
CUPONS = {
    None: lambda t: 0,
    "FEIRA10": lambda t: t * 10 // 100,
    "MENOS5": lambda t: 500 if t > 500 else 0,
}
FRETES = {
    "retirada": lambda t: 0,
    "correio": lambda t: 0 if t >= 20000 else 1200,
    "motoboy": lambda t: 1500,
}


def total_novo(centavos, cupom, entrega):
    return centavos - CUPONS[cupom](centavos) + FRETES[entrega](centavos)


casos = list(product(range(1, 30001), CUPONS, FRETES))
diferentes = [c for c in casos if total_antigo(*c) != total_novo(*c)]
print(f"{len(casos)} casos, {len(diferentes)} diferentes")
print("cupons envolvidos:", {cupom for _, cupom, _ in diferentes})
exemplo = diferentes[0]
print("exemplo:", exemplo, "antigo", total_antigo(*exemplo), "novo", total_novo(*exemplo))
print("maior diferença:", max(abs(total_antigo(*c) - total_novo(*c)) for c in diferentes), "centavo")
```

Saída:

```text
270000 casos, 81000 diferentes
cupons envolvidos: {'FEIRA10'}
exemplo: (1, 'FEIRA10', 'retirada') antigo 0 novo 1
maior diferença: 1 centavo
```

A comparação achou o que ninguém lembrava. O código antigo arredonda o *total* para baixo; o novo arredonda o *desconto* para baixo. A diferença é de um centavo, na maioria dos valores com `FEIRA10`.

Qual está certo? **Não é uma pergunta técnica.** É dinheiro, e quem responde é a Ana. Mas *neste passo* a resposta é uma só: preservar o antigo (`t - t * 90 // 100`), publicar, e tratar o arredondamento como mudança separada, com data e aviso.

O roteiro completo:

1. Escreva testes de caracterização, ou compare com o antigo como acima.
2. Extraia **uma** parte. Compare. Publique.
3. Repita até a mudança pedida ficar fácil. Pare aí: o objetivo é o cupom de sexta, não a beleza.
4. Só então acrescente o cupom novo.
5. Apague o código antigo.

Kent Beck resume: *primeiro torne a mudança fácil, depois faça a mudança fácil*.

**O que custa.** Mais publicações pequenas e, por um tempo, duas versões convivendo. A alternativa, reescrever tudo de uma vez, custa mais e avisa tarde. O capítulo 32 usará a mesma tática para um sistema inteiro.

## Antipadrões: soluções que parecem boas

Um **antipadrão** também é uma resposta que se repete e tem nome. A diferença é que ela piora o problema:

| Antipadrão | Como se reconhece | Saída |
|---|---|---|
| **Objeto deus** | Uma classe que todos usam e que todos alteram | Separar por assunto (capítulo 13) |
| **Martelo de ouro** | "Aqui a gente resolve tudo com eventos" | Voltar ao problema; listar três opções |
| **Código espaguete** | Impossível seguir o fluxo sem rabiscar | Extrair funções com nome |
| **Código lasanha** | Oito camadas, e sete só repassam | Remover camadas |
| **Lava seca** | "Ninguém sabe o que faz, então não mexa" | Testes de caracterização, depois apagar |
| **Generalidade especulativa** | Interface com uma implementação, "para o futuro" | Usar a classe direto |
| **Singleton como variável global** | Testes que dependem da ordem | Passar por parâmetro (capítulo 16) |

Repare que o espaguete é *falta* de estrutura, e a lasanha, *excesso*. Fugir de um leva muita gente direto ao outro.

### Quando remover um padrão

Padrão também se desfaz, e isso é boa refatoração. Sinais: a Strategy tem uma estratégia há dois anos; a fábrica cria uma classe só; toda mudança pequena passa por cinco arquivos; para explicar o fluxo é preciso depurar.

## Os mesmos desenhos, em escala maior

Os próximos capítulos espalham o sistema por várias máquinas. Você vai reconhecer velhos conhecidos, com uma diferença importante: haverá uma rede no meio.

| Aqui, no código | Lá, na arquitetura | Cap. |
|---|---|---|
| Proxy | Balanceador de carga, cache, CDN | 23, 24 |
| Decorator e Proxy | Prazo, repetição e disjuntor em volta de uma chamada | 30 |
| Command | Mensagem em fila | 31 |
| Observer | Eventos e tópicos | 31 |
| Facade | Porteiro (*API gateway*), backend para o frontend | 32 |
| Adapter | Traduzir o contrato de outro serviço | 32 |
| State e Mediator | Saga conduzida por um orquestrador | 34 |

Não é coincidência. As perguntas são as mesmas ("quem conhece quem?", "o que varia?"), só o custo de errar cresce.

```text
Decisão:  começar com funções; introduzir um padrão quando a segunda ou
          terceira variação real aparecer. Repository e unidade de trabalho
          só nos módulos com regras (pedidos, cupons, pagamentos).
Porquê:   equipe pequena; as regras mudam toda semana, e nem sempre
          na direção que imaginamos.
Custo:    refatorar mais vezes; módulos com estilos diferentes.
```

## Resumo

- Vá do sintoma ao padrão, passando antes pela solução simples.
- Parecidos se distinguem pela intenção.
- Estrutura e comportamento nunca mudam no mesmo passo.
- Antes de refatorar, registre o que o código faz hoje, com os defeitos.
- Excesso de estrutura é tão ruim quanto a falta. Remover um padrão é legítimo.
- Os mesmos desenhos reaparecem na arquitetura, agora com rede no meio.

## Para praticar

1. Sintoma: "para testar o cálculo do repasse, preciso subir o banco e um servidor de e-mail". Que passos, em que ordem?
2. Uma revisão de código diz: "deveria usar Factory aqui". O código tem um `Pix()` em um lugar só. O que você responde?
3. Você encontra `NotificadorObserverFactoryImpl`. Que pergunta faz primeiro?

<details>
<summary>Respostas comentadas</summary>

1. Primeiro, separar o cálculo puro (recebe números, devolve números) do que busca e do que envia. Esse passo costuma bastar. Se o cálculo precisa mesmo consultar dados, receba um repositório por parâmetro. O e-mail sai do cálculo e vira aviso posterior.
2. "Que mudança ela facilitaria?" Se não há segunda forma de pagamento nem previsão concreta, a fábrica é custo puro. Se já houver outra prometida para o mês que vem, a conversa é outra.
3. "O que acontece no negócio que exigiu isto?" Se alguém souber, o nome deveria dizer: `AvisaProdutor`. Bons nomes falam do problema; o padrão é detalhe de construção.

</details>

## O problema que fica

A Feirinha está organizada por fora e por dentro, e apareceu no jornal. A Ana pergunta: "vai aguentar sábado?" Responder "acho que sim" não é engenharia. Antes de aumentar qualquer coisa, precisamos medir.

**Fontes:** complemento. Refatoração: Martin Fowler, *Refactoring*. Testes de caracterização: Michael Feathers, *Working Effectively with Legacy Code*. Padrões como destino da refatoração: Joshua Kerievsky, *Refactoring to Patterns*. Os nomes dos antipadrões são de uso corrente na área. Trade-offs: *Fundamentals*, cap. 1.

---
[← 20. Padrões de aplicação](20-padroes-de-aplicacao.md) · [Sumário](SUMARIO.md) · Próximo: [22. Medindo o sistema →](22-medindo-o-sistema.md)
