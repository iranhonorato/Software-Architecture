# 27. Documentando a arquitetura: desenhos que ajudam a decidir

> **Vem do capítulo 3:** ADRs. **Dos capítulos 16 e 17:** contextos e módulos. **Do capítulo 26:** estilos e a forma geral do sistema.
> **Ao final você saberá:** escolher a visão certa para cada leitor, desenhar em níveis, escrever uma legenda que evite mal-entendidos e impedir que o desenho minta com o tempo.

## Para quem é o desenho?

Documentar tudo é impossível, e ninguém leria. A pergunta não é "o que documentar?", e sim **"quem precisa decidir o quê?"**

| Leitor | O que quer saber | O que ajuda |
|---|---|---|
| Ana | Do que dependemos? Quanto custa? | Um desenho do sistema e seus vizinhos |
| Quem chegou ontem | Por onde começo? O que é o quê? | Visão geral e um dicionário |
| Quem vai mudar uma regra | Que parte mexo, e quem é afetado? | Módulos e setas |
| Quem opera | O que roda onde? O que reiniciar? | Processos e máquinas |
| Quem revê a decisão | Por que é assim? | ADRs |

O código responde muito bem a *como funciona*. Não responde *por quê*, *o que não existe de propósito* nem *qual é a forma do todo*. É isso que se documenta.

## Um desenho por pergunta

O erro clássico é o diagrama único com tudo: servidores, classes, tabelas, setas para todo lado. Ele tenta responder a cinco perguntas e não responde a nenhuma.

Uma **visão** mostra o sistema por um ângulo e omite o resto *de propósito*. Um mapa do metrô ignora as ruas, e é por isso que funciona. Quatro visões cobrem quase tudo:

- **Lógica:** quais são as partes e o que cada uma sabe. Os contextos do capítulo 16.
- **De desenvolvimento:** como o código se organiza e quem importa quem.
- **De execução:** o que acontece, em que ordem, em um caso concreto.
- **Física:** o que roda em que máquina.

### Níveis de aproximação

O modelo **C4**, de Simon Brown, organiza os desenhos como um mapa em que se dá zoom: **contexto**, **contêineres**, **componentes** e **código**. Cada nível abre uma caixa do anterior.

**Nível 1, contexto.** O sistema é *uma* caixa. Quem usa, e com quem ele fala?

```text
 [Cliente] ──compra──>  ┌──────────┐ ──cobra──────> [Operadora de cartão]
                        │ FEIRINHA │
 [Produtor] ─separa──>  └──────────┘ ──envia──────> [Serviço de e-mail]
                             ^
 [Restaurante] ─planilha─────┘
```

**Nível 2, contêineres.** Abre a caixa: o que roda separadamente? (*Contêiner* aqui é "algo que executa ou guarda dados", não a tecnologia de mesmo nome.)

```text
 Cliente ──HTTPS──> [Site: páginas]
                         │ JSON
                         v
                    [Backend: Python] ──SQL──> [(Banco relacional)]
                         │
                         └──HTTPS──> Operadora de cartão
```

**Nível 3, componentes.** Abre o backend: os módulos do capítulo 17 e suas setas.

**Nível 4, código.** Classes. Quase nunca vale a pena desenhar: envelhece em dias, e o editor mostra melhor.

Os dois primeiros níveis cabem em uma folha, mudam pouco e servem a quase todos. **Comece por eles e pare se bastarem.**

### Uma história por vez

Desenhos de caixas mostram *o que existe*. Para mostrar *o que acontece*, use uma **sequência**, com um caso concreto e o tempo descendo:

```text
Beto        Site         Backend       Banco      Operadora
 │ comprar   │              │            │            │
 │──────────>│ POST /pedidos│            │            │
 │           │─────────────>│ reservar   │            │
 │           │              │───────────>│            │
 │           │              │ cobrar (chave 512)      │
 │           │              │────────────────────────>│
 │           │              │        ... e se não vier resposta?
```

A última linha é a parte útil. Desenhe também o caminho em que algo falha: é nele que se descobrem as perguntas sem resposta.

## A legenda que falta

A maioria dos diagramas falha não pelo que mostra, mas por ser ambígua. Uma seta de A para B quer dizer "A chama B", "dados vão de A para B" ou "A depende de B"? As três costumam aparecer no mesmo quadro.

Um desenho legível tem:

- **título** que diga a pergunta: "O que roda onde, em produção";
- **toda caixa** com nome, tipo e responsabilidade em poucas palavras;
- **toda seta** com um verbo e, se atravessar a rede, o protocolo;
- **uma legenda** para cores e formas;
- **data** e quem mantém.

O teste: entregue-o a alguém de outra equipe, sem explicar nada, e peça que o explique a você.

## O texto que acompanha

Uma página por sistema costuma bastar:

```markdown
# Feirinha: visão geral

**Para que serve.** Vendas de feiras de produtores locais.
**Exigências e prioridades.** Não vender o mesmo item duas vezes.
  Depois: facilidade de mudança, custo.
**Como está organizada.** Monólito modular, um banco (ADR nº 1 e nº 12).
  [desenho de contexto] [desenho de contêineres]
**Limites.** Seis contextos e quem cuida de cada um.
**O que surpreende.** Cesta limitada a 20 itens (ADR nº 5).
**O que NÃO faz.** Não guarda número de cartão. Não calcula rota.
**Como rodar, publicar e pedir socorro.** [endereços]
```

As seções "o que surpreende" e "o que não faz" são as mais lidas por quem chega.

## Situação-problema: o diagrama que mentia

> **A cena.** Na parede há um desenho bonito dos módulos. Com base nele, a equipe decide mudar `catalogo`, "de que só pedidos depende". A mudança derruba o cálculo de entregas. O desenho tinha um ano e meio.

**O que acontece.** O código mudou centenas de vezes; o desenho, nenhuma. E um desenho errado é *pior* que nenhum: sem ele, alguém teria ido verificar.

**A teoria.** Todo documento separado do código começa a envelhecer no dia em que é feito. São duas cópias do mesmo fato, e o capítulo 7 já mostrou no que dá. Há três saídas: **gerar** uma da outra, **comparar** as duas automaticamente ou **escolher só o que muda pouco** para desenhar.

**A solução.** Deixar o desenho junto do código, em texto, e fazer um programa comparar o *declarado* com o *real*:

```python
import re

# O que o documento declara (em texto, versionado junto do código)
DESENHO = """
entregas -> pedidos
cupons -> pedidos
pedidos -> catalogo
pedidos -> pagamentos
pedidos -> agenda
"""

# O que o código realmente importa (num projeto real, lido dos arquivos)
CODIGO = {
    "entregas": "from feirinha import pedidos, catalogo",
    "cupons": "from feirinha import pedidos",
    "pedidos": "from feirinha import catalogo, pagamentos",
}

declaradas = set(re.findall(r"(\w+) -> (\w+)", DESENHO))
reais = {
    (modulo, usado.strip())
    for modulo, linha in CODIGO.items()
    for usado in linha.split("import")[1].split(",")
}

for a, b in sorted(reais - declaradas):
    print(f"no código e fora do desenho: {a} -> {b}")
for a, b in sorted(declaradas - reais):
    print(f"no desenho e fora do código: {a} -> {b}")
print("desenho em dia" if reais == declaradas else "REPROVADO: atualize o desenho ou o código")
```

Saída:

```text
no código e fora do desenho: entregas -> catalogo
no desenho e fora do código: pedidos -> agenda
REPROVADO: atualize o desenho ou o código
```

A primeira diferença teria evitado o problema. E ela pode ter dois significados: o desenho está velho, ou o código violou uma decisão. O programa não sabe qual. *Alguém* precisa olhar, e é exatamente isso que se quer.

**O que custa.** O desenho em texto é menos bonito, e a verificação só cobre o que dá para extrair do código. Para o resto, uma data de revisão visível e o hábito: mudou a estrutura, muda o desenho **na mesma alteração**.

## Quanto documentar?

| Sinal | Ajuste |
|---|---|
| A mesma pergunta aparece toda semana | Escreva a resposta |
| Ninguém abriu a página em um ano | Apague |
| O desenho contradiz o código | Corrija hoje ou remova hoje |
| Quem chega leva um mês para se achar | Falta a visão geral |
| Mudar uma linha exige editar quatro documentos | Há documento demais |

Documentação também se revisa. Uma boa ocasião é a chegada de alguém: peça que siga o texto e anote onde tropeçou.

## Resumo

- Documente para uma decisão e um leitor, não por completude.
- Uma visão por pergunta. O desenho com tudo não responde a nada.
- Contexto e contêineres primeiro; código, quase nunca.
- Desenhe também o caminho em que algo falha.
- Toda seta tem verbo; todo desenho, título, legenda e data.
- Desenho velho engana: gere, compare ou desenhe só o que muda pouco.
- ADRs guardam o porquê; desenhos, a forma; o código, o como.

## Para praticar

1. Pedem "o diagrama da arquitetura" para uma reunião com a Ana sobre custos. Qual você leva?
2. Um diagrama tem setas entre "Pedidos", "PostgreSQL", "classe Cesta" e "equipe de Logística". O que há de errado?

<details>
<summary>Respostas comentadas</summary>

1. O de contexto, com os serviços pagos destacados e o valor de cada um. Módulos e classes não ajudam nessa conversa.
2. Mistura quatro visões: assunto, tecnologia, código e organização. Cada seta quer dizer uma coisa. Separe por pergunta, e ligue os desenhos por nomes iguais.

</details>

## O problema que fica

A Feirinha está organizada por fora e por dentro, documentada, e apareceu no jornal. A Ana pergunta: "vai aguentar sábado?" Responder "acho que sim" não é engenharia. Antes de aumentar qualquer coisa, precisamos medir.

**Fontes:** *Fundamentals*, cap. 21 (diagramas e apresentação). O modelo C4 é de Simon Brown; a ideia de várias visões vem de Philippe Kruchten ("4+1"). A comparação entre desenho e código é complemento.

---
[← 26. Estilos de uma unidade só](26-estilos-de-uma-unidade.md) · [Sumário](SUMARIO.md) · Próximo: [28. Medindo o sistema →](28-medindo-o-sistema.md)
