# 41. Decidindo: juntando tudo

> **Vem de todos os anteriores**, e fecha a ideia do capítulo 1: tudo é trade-off, e o porquê importa mais que o como.
> **Ao final você saberá:** conduzir uma análise de trade-offs, enfrentar uma situação-problema inédita, registrar decisões, protegê-las com testes automáticos e rever a jornada inteira.

## Um método em cinco passos

**1. Qual é o problema, em números?** "Está lento" não serve. "O p95 da busca é 3 s; queremos 500 ms" serve (capítulo 24).

**2. Quais características importam aqui?** Duas ou três, em ordem.

**3. Quais são as opções?** Pelo menos três, e uma delas é *não fazer nada*.

**4. O que cada uma custa neste contexto?** Não liste prós e contras genéricos. Modele casos reais: "o que acontece no sábado se o serviço X cair?"

**5. Quando rever?** "Se passarmos de 500 pedidos por segundo."

### Exemplo: busca lenta

| Opção | Resolve? | Custo | Se falhar |
|---|---|---|---|
| Nada | Não | Clientes desistem | – |
| Índice textual no próprio banco | p95 estimado de 400 ms | Dias de trabalho | Como hoje |
| Motor de busca dedicado | p95 estimado de 80 ms | Semanas, mais um sistema a operar e sincronizar | Navegar por categorias |

O motor dedicado é *melhor em busca*, mas a meta é 500 ms e a segunda opção chega lá por uma fração do custo. **Escolha o que atende à meta, não o que vence a comparação.** E a estimativa deve ser confirmada com um experimento antes do compromisso.

### Armadilhas de raciocínio

- **Fora de contexto:** "a empresa famosa faz assim". Ela tem outra escala, outra equipe e outros problemas.
- **Entusiasmo:** só se ouvem vantagens. Volte ao capítulo 1.
- **Contagem de prós:** cinco vantagens irrelevantes não vencem uma desvantagem fatal. Vantagens se *pesam*, não se contam.
- **Paralisia:** decisão barata de desfazer não merece três reuniões.

## Um roteiro para qualquer situação-problema

Você encontrará casos que não estão neste livro. As situações dos capítulos anteriores, porém, foram resolvidas com as mesmas perguntas:

1. **Qual regra não pode ser violada?** Escreva em uma frase: "um assento tem no máximo um dono".
2. **Quem é o árbitro?** Todos os que podem violar a regra passam pelo *mesmo ponto*? Se não, crie um.
3. **Entre verificar e agir, algo pode mudar?** Junte os dois em uma operação só.
4. **E se cair exatamente aqui?** Faça a pergunta entre cada par de passos (teste da queda).
5. **E se acontecer duas vezes, atrasado ou fora de ordem?** Idempotência, versão, lápide.
6. **Quantas cópias existem, e qual delas é a verdade?** Se duas aceitam escritas, como se juntam?
7. **Como alguém percebe que deu errado, e quem decide o que a máquina não pode decidir?** Alarme, reconciliação, painel.

As mesmas poucas ideias aparecem com roupas diferentes:

| Ideia | Onde apareceu |
|---|---|
| Condição junto da gravação | Estoque e assento (8), cupom (14), versão de evento (36), passo da saga (37) |
| Restrição única como rede | E-mail (5), assento (8), chave de idempotência (33) |
| Posse com prazo | Reserva (8), trava distribuída (25), sala de espera (34) |
| O destino recusa o atrasado | Ficha de cerca (25), principal antigo (27), antigo shard (28), lápide (37) |
| Um único dono por vez | Invariante (14), *failback* (27), assento por região (29), migração (35) |
| Fotografia mais log | PITR e réplica (27), mudança de shard (28), extração de serviço (35) |
| Juntar movimentos, não valores | Estoque divergente (27), conflitos (29) |

### Testando o roteiro: a promoção relâmpago

> **A cena.** "Os 50 primeiros pedidos do dia ganham um brinde." O contador fica em cache, há três servidores, e às vezes o pedido é cancelado.

1. *Regra:* no máximo 50 brindes. 2. *Árbitro:* o cache pode perder o valor em uma queda; melhor uma linha no banco. 3. *Verificar e agir:* `UPDATE promocao SET restantes = restantes - 1 WHERE restantes > 0`. 4. *Queda:* na mesma transação do pedido, ou o brinde some sem dono. 5. *Repetição:* um brinde por pedido, com `UNIQUE (pedido_id)`. 6. *Cópias:* a página mostra "restam poucos", não o número exato. 7. *Percepção:* um relatório compara brindes e pedidos válidos.

Sobrou uma pergunta que nenhuma técnica responde: *se um pedido premiado é cancelado, o 51º ganha?* É do negócio. Encontrar perguntas assim antes do lançamento é metade do valor do roteiro.

## Registrar: ADR

As três linhas que usamos (decisão, porquê, custo) crescem para um **registro de decisão de arquitetura** (*Architecture Decision Record*). É um arquivo curto, numerado, guardado junto do código:

```markdown
# 18. Manter Pedidos e Estoque no mesmo serviço

## Status
Aceita em 10/03. Rever se as equipes passarem a bloquear uma à outra.

## Contexto
Estamos extraindo serviços do monólito. Pedidos e Estoque têm equipes
diferentes, o que sugere separar. Porém toda venda grava nos dois.
Alternativas: (a) separar com saga; (b) separar com banco compartilhado;
(c) manter juntos.

## Decisão
Manter juntos, porque a venda exige gravação atômica e vender sem estoque
é o erro mais caro para o produtor.

## Consequências
+ A venda continua sendo uma transação local, sem compensações.
- As duas equipes compartilham a implantação.
- Estoque escala junto com Pedidos, mesmo sem precisar.

## Conformidade
O teste de fronteiras impede outros módulos de acessar a tabela `estoque`.
```

Se a decisão mudar, **não edite o registro antigo**: marque-o como "substituída pela nº 27" e escreva a 27. O histórico evita que alguém proponha, daqui a um ano, a ideia que já foi testada e abandonada.

## Proteger: funções de aptidão

No capítulo 14 prometemos um teste que reprova quem viola fronteiras. Uma **função de aptidão** (*fitness function*) é qualquer verificação automática e objetiva de uma característica de arquitetura. Esta lê o código e confere quem importa quem:

```python
import ast

PERMITIDO = {
    "catalogo": set(),
    "pagamentos": set(),
    "pedidos": {"catalogo", "pagamentos"},
    "cupons": {"pedidos"},
}

# Num projeto real, isto seria lido dos arquivos em disco
CODIGO = {
    "pedidos/regras.py": "from feirinha import catalogo, pagamentos",
    "cupons/regras.py": "from feirinha import pedidos",
    "pagamentos/regras.py": "from feirinha import pedidos",
    "cupons/dados.py": "from feirinha.pedidos.dados import tabela",
}


def violacoes(codigo):
    for arquivo, fonte in codigo.items():
        modulo = arquivo.split("/")[0]
        for no in ast.walk(ast.parse(fonte)):
            if not isinstance(no, ast.ImportFrom):
                continue
            partes = no.module.split(".")
            if len(partes) > 2:
                yield f"{arquivo}: entrou em '{no.module}' sem passar pela porta"
                continue
            usados = [partes[1]] if len(partes) == 2 else [nome.name for nome in no.names]
            for usado in usados:
                if usado != modulo and usado not in PERMITIDO[modulo]:
                    yield f"{arquivo}: '{modulo}' não pode depender de '{usado}'"


for problema in violacoes(CODIGO):
    print("REPROVADO", problema)
```

Saída:

```text
REPROVADO pagamentos/regras.py: 'pagamentos' não pode depender de 'pedidos'
REPROVADO cupons/dados.py: entrou em 'feirinha.pedidos.dados' sem passar pela porta
```

Rodando a cada alteração, a fronteira deixa de depender de boa vontade. (O exemplo é simplificado: só examina `from ... import`. Existem ferramentas prontas para várias linguagens.) Outras funções de aptidão da Feirinha:

- o p95 da vitrine fica abaixo de 500 ms no teste de carga (cap. 24);
- o backup é restaurado todo mês em menos de 15 minutos (cap. 27);
- toda chamada externa tem prazo configurado (cap. 33);
- desligar uma réplica em ambiente de teste não interrompe as vendas (cap. 27);
- 500 compradores simultâneos do mesmo assento resultam em exatamente uma venda (cap. 8);
- as consultas da vitrine usam índice, conferido pelo plano com volume realista (cap. 11);
- nenhuma transação passa de 10 minutos aberta (cap. 10);
- a volta ao banco original é ensaiada duas vezes por ano (cap. 27).

## A jornada

| Cap. | Dor | Resposta | Custo aceito |
|---|---|---|---|
| 2–5 | Vender pela internet | Frontend, backend, banco | – |
| 6–7 | Cópias discordantes, relatórios errados | Normalização, SQL cuidadoso | Mais junções |
| 8 | Mesmo queijo, ou assento, vendido duas vezes | Transações, reserva com prazo | Alguma espera |
| 9 | Conflitos e *deadlocks* na multidão | Ordem única, isolamento certo, repetição | Transações canceladas |
| 10–11 | Consultas lentas | Índices, planos conferidos | Escrita mais cara |
| 12 | Falta de energia | Log, *checkpoint*, cópia mais log | Espera pelo disco |
| 13–14 | Código virando lama | Monólito modular | Disciplina |
| 15–22 | Cada regra nova quebra outra | Princípios de design e padrões, com critério | Mais indireção |
| 23 | Planilhas, e regras por feira | Pipeline e microkernel dentro do monólito | Contratos a manter |
| 25 | Um servidor não basta | Balanceador, sem estado | Mais máquinas |
| 26 | Banco repete respostas | Cache e CDN | Dado desatualizado |
| 27 | Banco pode sumir, ou voltar diferente | Réplicas, backup, *failback* | Atraso, custo |
| 28 | Escritas não cabem | Partição | Sem junções globais |
| 29 | Cópias discordam | Consistência por operação | Pensar caso a caso |
| 31 | Relatórios derrubam a loja | Armazém separado, colunar | Dados com atraso |
| 32 | Uma parte atrapalha as outras no mesmo programa | Papéis, lista de tarefas, chaves de lançamento | Ainda um pacote só |
| 33 | Rede falha | Prazo, repetição, idempotência, disjuntor | Mais código |
| 34 | Cliente espera à toa | Mensagens | Incerteza, rastreio |
| 35 | Equipes se atropelam | Serviços | Rede no meio |
| 36–37 | Sem transação comum | Caixa de saída, sagas | Estados intermediários |
| 38–40 | Que forma dar ao todo? | Estilos combinados, por característica | Mais peças a operar |

Repare no padrão: **cada resposta criou a dor seguinte**. Não porque estivesse errada, e sim porque todo ganho tem custo.

Daí o conselho mais importante deste livro: **avance só até onde a sua dor exige**. A maioria dos sistemas vive muito bem parando no capítulo 27, com um monólito modular, um banco relacional, cache, réplica e backup testado, mais as práticas do capítulo 32. Os demais são ferramentas para quando os números, e não a moda, pedirem.

## Exercício final

O livro resolveu a disputa por *um* assento. Agora projete a **venda inteira**: 50 mil lugares, abertura às 10h, 500 mil pessoas nos primeiros 5 minutos.

1. Quais são as três características prioritárias?
2. Faça a conta de guardanapo do pico.
3. O que pode ser eventual e o que precisa ser forte?
4. **Incidente 1.** Às 10h02 o serviço de pagamento para. O que o cliente vê?
5. **Incidente 2.** Às 10h04 o banco principal cai. A réplica está 2 segundos atrasada. Você promove?
6. **Incidente 3.** Você promoveu. Às 10h30 o antigo principal volta, com 90 vendas que o novo não conhece. E agora?
7. Escreva um ADR para a decisão mais difícil.

<details>
<summary>Um caminho possível (não é "a" resposta)</summary>

1. Consistência nos assentos, elasticidade no pico, tolerância a falhas do pagamento.
2. 500 mil pessoas × 10 requisições ÷ 300 s ≈ 17 mil por segundo, com o primeiro minuto bem pior. As vendas são 50 mil no total: mesmo que todas em 5 minutos, cerca de 170 por segundo. **O desafio é a multidão, não as vendas.**
3. O mapa pode ser eventual, com cache de 1 a 2 segundos. Reserva e confirmação são fortes, com as duas transações curtas do capítulo 8 e o `UNIQUE` em `vendas`.
4. O disjuntor abre. "Seu lugar está guardado": estendem-se os prazos das reservas ativas e pausa-se a entrada de novas pessoas, para não prender todos os assentos com quem não consegue pagar.
5. A 170 vendas por segundo, 2 segundos são até 340 vendas perdidas, e os mesmos assentos seriam revendidos. Se o principal puder voltar em poucos minutos, vale *esperar* em modo somente leitura. O melhor é ter decidido antes: replicação **síncrona** para a confirmação de venda, o que torna a promoção segura.
6. O antigo permanece isolado. Extraia as 90 vendas. Para cada uma: se o assento continua livre no novo, importe; se foi revendido, é conflito para uma pessoa resolver, com reembolso ou lugar melhor. Enquanto isso, bloqueie no novo os assentos ainda livres dessa lista. Depois refaça o antigo como réplica.
7. Boa candidata: a **sala de espera virtual**, que libera pessoas em ritmo controlado em vez de dimensionar tudo para 500 mil. O custo é a fila visível e a necessidade de regras justas.

Vale comparar com *Fundamentals* (cap. 15), que considera improvável um banco central suportar dezenas de milhares de compradores simultâneos e sugere a **arquitetura baseada em espaço** (capítulo 39 daqui): dados em memória, replicados entre as unidades de processamento e gravados no banco depois. São duas respostas à mesma multidão. A sala de espera impede que ela chegue ao banco; a arquitetura baseada em espaço tira o banco do caminho, em troca de mais complexidade e do risco de colisão de dados. Escolher e justificar é o exercício.

</details>

## Para seguir adiante

Os livros que servem de base a este texto vão muito mais fundo:

- ***Fundamentals of Software Architecture***, de Richards e Ford: estilos arquiteturais, características e o lado humano do trabalho.
- ***Software Architecture: The Hard Parts***, de Ford, Richards, Sadalage e Dehghani: decomposição, dados distribuídos e sagas. Leia depois do anterior.
- ***System Design Interview***, de Alex Xu: sistemas completos, como chat, feed e encurtador de links. Ótimo para treinar com o método deste capítulo.
- ***Database Systems: The Complete Book***, de Garcia-Molina, Ullman e Widom: o interior dos bancos, com demonstrações e algoritmos. Denso; leia depois dos capítulos 9 a 12 daqui.
- ***Banco de Dados***, de Vanderson Silva (e-Tec), e ***SQL: Curso Prático***, de Celso Oliveira: em português, com muitos exercícios. São o melhor complemento para os capítulos 5 a 8.

Para os capítulos 15 a 22, que seguem outras referências:

- ***Design Patterns***, de Gamma, Helm, Johnson e Vlissides: o catálogo original dos 23. Melhor para consultar que para ler de ponta a ponta.
- ***Refactoring*** e ***Patterns of Enterprise Application Architecture***, de Martin Fowler: como mudar código em uso, e os padrões entre regra e banco.

**Fontes:** *Fundamentals*, caps. 6, 15, 18 e 19; *The Hard Parts*, caps. 1 e 15; *System Design Interview*, cap. 3.

---
[← 40. Escolhendo um estilo](40-escolhendo-um-estilo.md) · [Sumário](SUMARIO.md) · [Glossário](glossario.md)
