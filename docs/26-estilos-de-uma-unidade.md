# 26. Estilos de arquitetura: outros jeitos de organizar uma unidade só

> **Vem dos capítulos 6, 15 e 17:** camadas, monólito e módulos. **Do capítulo 24:** portas e adaptadores. **Dos capítulos 18 e 22:** interfaces, estratégias e corrente de responsabilidade.
> **Ao final você saberá:** o que é um estilo de arquitetura, como funcionam camadas, pipeline e microkernel, onde cada um brilha e como combiná-los dentro do mesmo monólito.

## O que é um estilo

Um **estilo de arquitetura** é a forma geral do sistema: quais são os grandes blocos, como conversam e como são implantados. É a diferença entre um sobrado, um prédio e uma vila. Os padrões dos capítulos 19 a 25 são a disposição dos cômodos.

Como nos padrões, o nome vem com consequências conhecidas. "É um pipeline" já conta que será fácil acrescentar etapas e difícil interagir com o usuário no meio.

Duas perguntas separam os estilos:

1. **Quantas unidades de implantação?** Uma (*monolíticos*) ou várias (*distribuídos*).
2. **Dividido por quê?** Por tipo técnico ou por domínio.

| | Dividido por técnica | Dividido por domínio |
|---|---|---|
| **Uma unidade** | Camadas, pipeline | Monólito modular; microkernel (núcleo e extensões) |
| **Várias unidades** | Orientada a eventos (em parte), baseada em espaço, SOA | Baseada em serviços, microsserviços |

A linha de baixo espera pelos capítulos 44 a 50, depois que conhecermos a rede. Aqui completamos a de cima. **Todos os estilos deste capítulo são monólitos**, e nenhum é "o monólito antigo".

## Camadas

Já a conhecemos do capítulo 6. Faltou um detalhe: camadas podem ser **fechadas** ou **abertas**.

- **Fechada:** o pedido tem de passar por ela. É o que dá o isolamento.
- **Aberta:** pode ser pulada. Útil para uma camada de serviços comuns, que nem todos precisam atravessar.

Cada camada aberta troca isolamento por atalho. Registre quais são, ou todas viram abertas sem que ninguém decida.

**Quando:** sistemas pequenos, prazo curto, regras simples, equipe que já conhece. **Quando não:** muitos assuntos que mudam em ritmos distintos.

**Portas e adaptadores** (capítulo 24) é a variação em que as setas apontam para o domínio. Vale por módulo, onde houver regra que mereça proteção.

## Pipeline

**Problema.** Dados entram de um jeito e precisam sair de outro, passando por várias transformações.
**Ideia.** Uma sequência de **filtros**, cada um com uma tarefa só, ligados por **canos** de mão única. É o `cat vendas.csv | grep queijo | sort` do terminal.

*Fundamentals* distingue quatro tipos de filtro: o **produtor** origina os dados, o **transformador** converte, o **testador** deixa passar ou não, e o **consumidor** encerra.

Os restaurantes mandam planilhas de pedidos, cada uma com seus defeitos:

```python
PLANILHA = """produto;quantidade
Queijo ;2
mel;zero
pão;10

QUEIJO;3"""


def ler(texto):  # produtor
    for numero, linha in enumerate(texto.splitlines()[1:], start=2):
        yield numero, linha


def sem_vazias(itens):  # testador
    return ((n, linha) for n, linha in itens if linha.strip())


def interpretar(itens, recusados):  # transformador e testador
    for n, linha in itens:
        produto, quantidade = linha.split(";")
        if quantidade.isdigit():
            yield produto.strip().lower(), int(quantidade)
        else:
            recusados.append(f"linha {n}: quantidade '{quantidade}'")


def somar(itens):  # consumidor
    total = {}
    for produto, quantidade in itens:
        total[produto] = total.get(produto, 0) + quantidade
    return total


recusados = []
print("pedido:   ", somar(interpretar(sem_vazias(ler(PLANILHA)), recusados)))
print("recusados:", recusados)
```

Saída:

```text
pedido:    {'queijo': 5, 'pão': 10}
recusados: ["linha 3: quantidade 'zero'"]
```

Cada filtro se testa sozinho, com uma lista de entrada e uma de saída. Um restaurante com outro formato troca só o `ler`. E, como cada etapa entrega um item por vez (o Iterator do capítulo 23), uma planilha de um milhão de linhas não ocupa mais memória.

**Quando:** importações, relatórios, processamento de imagens, compiladores, cargas para análise. **Quando não:** telas interativas, ou fluxos em que uma etapa precisa voltar a outra.

**O que custa.** O formato entre os filtros é um contrato: mudá-lo atinge os dois vizinhos. E erros precisam de um caminho próprio. Sem a lista de `recusados`, a linha 3 sumiria em silêncio.

**Pipeline ou corrente de responsabilidade?** Na corrente (capítulo 22), um *pedido* passa por elos que podem encerrá-lo. No pipeline, um *fluxo de dados* é transformado a cada passo.

## Microkernel

**Problema.** Há um núcleo estável e muitas variações, que surgem o tempo todo e nem sempre são feitas pela mesma equipe.
**Ideia.** Um **núcleo** mínimo, que faz o caso comum, e **extensões** (*plug-ins*) que se encaixam por um contrato. Editores de código e navegadores são assim.

```text
        [Feira do Centro]   [Feira do Lago]
                 \            /
                  v          v
[Nota de MG] ──> [  NÚCLEO  ] <── [Festival]
                  registro de extensões
```

Três peças: o núcleo; o **contrato**, que diz o que uma extensão recebe e devolve; e o **registro**, que diz quais existem e quando se aplicam. O núcleo não conhece nenhuma extensão pelo nome.

É a Strategy (capítulo 22) promovida a arquitetura. A diferença é de alcance: aqui, "poder ser estendido" é a característica principal do sistema, e não de uma função.

**Quando:** produtos com muita personalização por cliente, região ou lei. **Quando não:** quando o que varia é o próprio núcleo.

## Situação-problema: cada feira quer a sua regra

> **A cena.** A Feirinha atende 40 feiras. A do Centro cobra taxa de banca. A do Lago dá frete grátis a associados. A de Minas exige um campo a mais na nota. O código de fechamento tem 27 `if feira_id == ...`, e cada feira nova atrasa as outras.

**O que acontece.** Toda variação mora no caminho comum. Um defeito na regra da feira 812 derruba o fechamento de *todas*. E ninguém se arrisca a apagar o `if` de uma feira que já saiu.

**A teoria.** O núcleo depende dos detalhes, quando deveria ser o contrário. É a inversão de dependência do capítulo 18, agora no nível do sistema.

**A solução.** Um núcleo que calcula o caso comum e consulta as extensões registradas para aquela feira:

```python
REGISTRO = {}


def extensao(feira):
    def registrar(regra):
        REGISTRO.setdefault(feira, []).append(regra)
        return regra
    return registrar


# --- Extensões: cada uma devolve linhas a acrescentar na conta (descrição, centavos)
@extensao("centro")
def taxa_de_banca(pedido):
    return [("taxa de banca", 200)]


@extensao("lago")
def frete_do_associado(pedido):
    return [("frete grátis de associado", -pedido["frete"])] if pedido["associado"] else []


@extensao("serra")
def regra_com_defeito(pedido):
    return [("desconto", -pedido["desconto_que_nao_existe"])]


# --- Núcleo: não cita feira alguma
def fechar(feira, pedido):
    linhas = [("produtos", pedido["produtos"]), ("frete", pedido["frete"])]
    for regra in REGISTRO.get(feira, []):
        try:
            linhas += regra(pedido)
        except Exception as erro:
            return f"{feira}: PEDIDO RETIDO ({regra.__name__}: {erro!r})"
    return f"{feira}: {sum(valor for _, valor in linhas)} {[nome for nome, _ in linhas]}"


pedido = {"produtos": 4500, "frete": 1200, "associado": True}
for feira in ("centro", "lago", "serra", "praia"):
    print(fechar(feira, pedido))
```

Saída:

```text
centro: 5900 ['produtos', 'frete', 'taxa de banca']
lago: 4500 ['produtos', 'frete', 'frete grátis de associado']
serra: PEDIDO RETIDO (regra_com_defeito: KeyError('desconto_que_nao_existe'))
praia: 5700 ['produtos', 'frete']
```

A Feira da Praia, que não tem regras próprias, simplesmente funciona. O defeito da Serra atinge só a Serra.

Note a decisão tomada no `except`. Uma extensão de *preço* que falha **retém** o pedido, porque cobrar errado é pior que atrasar. Se fosse uma extensão de *enfeite*, como uma mensagem de aniversário, o certo seria ignorar e seguir. Quem define isso é o contrato, e tem de ser antes da falha.

**O que custa:**

- **O contrato vira promessa.** Quarenta extensões dependem dele, e mudá-lo exige compatibilidade, como em uma API (capítulo 5).
- **A conta fica espalhada.** "Por que deu 5900?" só se responde sabendo quais extensões rodaram. Por isso o núcleo guarda a descrição de cada linha.
- **O isolamento é parcial.** O `try` contém uma exceção. Não contém uma extensão que consome toda a memória: o processo é um só.

Antes de criar um microkernel, veja se a variação não é apenas um *dado*. "Taxa de banca de R$ 2,00" cabe em uma coluna de configuração. Extensão é para quando muda a *lógica*.

## Combinando

Estilos não são exclusivos. A Feirinha, dentro de **uma** unidade de implantação, usa todos:

```text
Monólito modular
├── catalogo      camadas (cadastro simples)
├── pedidos       portas e adaptadores (regras ricas)
│     └── fechamento: microkernel (regras por feira)
├── importacao    pipeline (planilhas dos restaurantes)
└── pagamentos    portas e adaptadores
```

O estilo *geral* é o monólito modular. Os outros aparecem onde o problema tem a forma deles. O erro é o inverso: impor pipeline a tudo porque funcionou na importação. É o martelo de ouro do capítulo 25.

## Comparando

| Estilo | Fácil de mudar | Simples de entender | Fácil de testar | Falha isolada | Brilha em |
|---|---|---|---|---|---|
| Camadas | Dentro da camada; entre elas, não | ●●● | ●● | ● | Sistemas pequenos |
| Monólito modular | ●● | ●● | ●● | ● | Negócios com vários assuntos |
| Portas e adaptadores | ●●● no domínio | ●● | ●●● | ● | Regras ricas |
| Pipeline | ●●● por etapa | ●●● | ●●● | ● | Transformar dados |
| Microkernel | ●●● nas extensões; ● no núcleo | ●● | ●● | ●● | Muita variação |

Os pontos são uma avaliação qualitativa, para comparar e não para somar. A coluna que quase não muda é a da falha isolada: tudo roda no mesmo processo. *Esse* é o limite que uma unidade só não vence.

## Resumo

- Estilo é a forma geral do sistema; padrão, a dos cômodos.
- Duas perguntas: quantas unidades, e dividido por técnica ou por domínio?
- Camadas abertas são atalhos: registre quais são.
- Pipeline transforma dados em etapas de mão única, e precisa de um caminho para o que foi recusado.
- Microkernel mantém o núcleo estável e a variação fora dele, sob contrato.
- Estilos se combinam: um para o todo, outros onde o problema pede.
- Nenhum deles isola uma falha de memória, porque o processo é um só.

## Para praticar

1. Um sistema recebe fotos dos produtores, corrige a cor, reduz, põe marca-d'água e salva. Que estilo? E se o produtor puder ajustar a cor à mão, no meio?
2. Uma extensão da Feira do Lago lê direto a tabela `pedidos`. Qual é o risco, e o que você faria?

<details>
<summary>Respostas comentadas</summary>

1. Pipeline. O ajuste manual quebra o fluxo de mão única: uma pessoa pode levar dias. Divida em dois pipelines, com o resultado do primeiro guardado e o segundo iniciado pela aprovação.
2. O contrato deixou de ser o contrato. Renomear uma coluna quebra uma extensão que o núcleo nem sabe que existe, e a regra do dono da tabela (capítulo 17) caiu. Se ela precisa do dado, o contrato deve entregá-lo no `pedido`.

</details>

## O problema que fica

Já são seis contextos, três estilos e uma dúzia de decisões. Quem escreveu cada parte sabe por que ela é assim. Duas pessoas novas começam na segunda-feira. Como mostrar a elas, e à Ana, a forma do todo?

**Fontes:** *Fundamentals*, caps. 9 (estilos, partição técnica e por domínio), 10 (camadas abertas e fechadas), 11 (pipeline) e 12 (microkernel). A tabela comparativa é uma avaliação própria, inspirada no formato usado naquele livro, e a situação-problema é complemento.

---
[← 25. Usando padrões com critério](25-usando-padroes.md) · [Sumário](SUMARIO.md) · Próximo: [27. Documentando a arquitetura →](27-documentando-a-arquitetura.md)
