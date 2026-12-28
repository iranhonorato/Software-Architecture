# 11. O plano de consulta: como o banco decide o caminho

> **Vem do capítulo 7:** SQL diz *o que*, não *como*. **Do capítulo 10:** páginas, árvores B e índices ignorados.
> **Ao final você saberá:** o que o otimizador faz, os três algoritmos de junção, por que uma estimativa errada deixa a consulta mil vezes mais lenta e como ler um plano.

## De uma pergunta a um plano

"Pedidos da feira do Lago com o nome do cliente" pode ser respondido de dezenas de formas: filtrar antes ou depois de juntar, começar por clientes ou por pedidos, usar este índice ou nenhum. Todas dão **o mesmo resultado**, com custos que variam por fatores de mil. O **otimizador** escolhe, em milissegundos:

```text
 SQL ──> analisar ──> plano lógico ──> gerar alternativas ──> estimar custos ──> executar
         (sintaxe,    (o que fazer)    (como fazer)           (páginas e linhas)  a mais barata
          nomes)
```

O nome engana: ele não procura o plano *ótimo*, e sim um plano bom, sem gastar mais tempo escolhendo do que executando.

### A regra mais valiosa: filtrar cedo

Filtrar antes de juntar diminui tudo o que vem depois. Se 50 dos 100 mil pedidos são da feira do Lago, é melhor juntar 50 linhas com clientes do que juntar 100 mil e descartar 99.950. O banco faz isso sozinho, empurrando os filtros para perto das tabelas, desde que consiga *enxergar* o filtro. Filtros feitos no seu programa, depois da consulta, ele não vê.

## Três jeitos de juntar

Temos `pedidos` e `clientes`, e queremos os pares. Contemos o trabalho de cada algoritmo:

```python
import random

random.seed(7)
clientes = [(c, f"cliente {c}") for c in range(1_000)]
pedidos = [(p, random.randrange(1_000)) for p in range(5_000)]
random.shuffle(clientes)


def lacos_aninhados():
    passos, pares = 0, 0
    for _, cliente_id in pedidos:
        for id_, _ in clientes:
            passos += 1
            pares += id_ == cliente_id
    return pares, passos


def por_hash():
    passos, tabela = 0, {}
    for id_, nome in clientes:            # construir com a menor
        tabela[id_] = nome
        passos += 1
    pares = 0
    for _, cliente_id in pedidos:         # sondar com a maior
        pares += cliente_id in tabela
        passos += 1
    return pares, passos


def por_intercalacao():
    a, b = sorted(clientes), sorted(pedidos, key=lambda p: p[1])
    i = j = pares = passos = 0
    while i < len(a) and j < len(b):
        passos += 1
        if a[i][0] < b[j][1]:
            i += 1
        else:                             # iguais: todo pedido tem cliente
            pares += 1
            j += 1
    return pares, passos


for nome, algoritmo in [("Laços aninhados", lacos_aninhados), ("Hash", por_hash),
                        ("Intercalação", por_intercalacao)]:
    pares, passos = algoritmo()
    print(f"{nome:16} pares={pares}  passos={passos:>9,}".replace(",", "."))
```

Saída:

```text
Laços aninhados  pares=5000  passos=5.000.000
Hash             pares=5000  passos=    6.000
Intercalação     pares=5000  passos=    5.999
```

(Na intercalação não contamos a ordenação, que é gratuita se os dados já vêm ordenados de um índice.)

| Algoritmo | Como | Brilha quando | Sofre quando |
|---|---|---|---|
| **Laços aninhados** | Para cada linha de um lado, procura no outro | Um lado é minúsculo e o outro tem índice | Os dois são grandes |
| **Hash** | Monta uma tabela em memória com o lado menor e passa o outro | Dois lados grandes, junção por igualdade | O menor não cabe na memória |
| **Intercalação** (*merge*) | Percorre os dois lados em ordem, juntos | Já estão ordenados, ou o resultado precisa sair ordenado | É preciso ordenar do zero |

**Laços aninhados não são "o algoritmo ruim".** Para mostrar *um* pedido com três itens, são três buscas em índice, imbatível. Para um relatório do ano, é um desastre. O N+1 do capítulo 5 é um laço aninhado feito por você, fora do banco e com uma viagem de rede por volta.

### Contando em páginas

Digamos que clientes ocupe 600 páginas, pedidos 4.000, e que haja 101 páginas de memória para a tarefa:

- **Laços aninhados por blocos.** Carrega clientes em 6 levas de 100 páginas e, para cada leva, lê pedidos inteiro: 600 + 6 × 4.000 = **24.600** páginas.
- **Hash com sobra para o disco.** Clientes não cabe em 101 páginas. O banco divide os dois lados em pedaços pelo mesmo hash, grava e depois junta pedaço com pedaço: lê, grava e lê de novo, 3 × 4.600 = **13.800**.
- **Hash com memória suficiente** (mais de 600 páginas): lê cada um uma vez, **4.600**.

Repare no salto entre o segundo e o terceiro. Com um pouco menos de memória, a mesma consulta triplica o trabalho. É uma causa comum de "ficou lento de repente": os dados cresceram até ultrapassar a memória da operação, e a ordenação ou o hash transbordou para o disco.

## Estimar: o ponto fraco

Para escolher, o banco precisa saber *quantas linhas* cada etapa produzirá, antes de executar. Ele guarda **estatísticas** por coluna: quantas linhas, quantos valores distintos, os mais frequentes e um **histograma** da distribuição. São obtidas por amostragem de tempos em tempos.

Sem histograma, a hipótese é a divisão por igual: linhas ÷ valores distintos. Veja quando isso erra:

```python
from collections import Counter

# 200 feiras; a do Centro concentra metade dos pedidos
pedidos = ["Centro"] * 50_000 + [f"feira-{n % 199}" for n in range(50_000)]
contagem = Counter(pedidos)

uniforme = len(pedidos) // len(contagem)
frequentes = dict(contagem.most_common(1))
resto = (len(pedidos) - sum(frequentes.values())) // (len(contagem) - len(frequentes))

for feira in ("Centro", "feira-7"):
    print(f"{feira:8} real={contagem[feira]:>6} "
          f"| supondo igual={uniforme} | com os mais frequentes={frequentes.get(feira, resto)}")
```

Saída:

```text
Centro   real= 50000 | supondo igual=500 | com os mais frequentes=50000
feira-7  real=   252 | supondo igual=500 | com os mais frequentes=251
```

Achando que virão 500 linhas, o banco usa o índice e laços aninhados. Vêm 50 mil, e a cada uma ele visita uma página ao acaso.

**Os erros se multiplicam.** Com duas condições, o banco costuma supor independência e multiplicar as frações. "Estado = Amazonas" (2%) e "cidade = Manaus" (1%) viram 0,02%. Mas toda Manaus fica no Amazonas: o certo é 1%, cinquenta vezes mais. Após três junções, uma pequena imprecisão vira um erro de mil vezes. Alguns bancos aceitam estatísticas conjuntas para colunas relacionadas.

### A ordem das junções

Com quatro tabelas há 24 sequências possíveis; com dez, mais de 3 milhões. O banco explora parte delas, guardando o melhor plano de cada subconjunto para não refazer contas. O bom começo é quase sempre a tabela que, *depois do filtro*, ficou menor. É mais um motivo para as estimativas importarem tanto.

## Ler um plano

`EXPLAIN` mostra o plano escolhido. `EXPLAIN ANALYZE` **executa** a consulta e mostra também o que aconteceu (cuidado: com um `DELETE`, ele apaga de verdade). Um exemplo no estilo do PostgreSQL:

```text
Nested Loop           (rows=500)   (actual rows=50000  time=9800 ms)
  -> Index Scan using idx_feira on pedidos
                      (rows=500)   (actual rows=50000  time=2100 ms)
       Index Cond: (feira_id = 1)
  -> Index Scan using clientes_pkey on clientes
                      (rows=1)     (actual rows=1  loops=50000)
```

Um roteiro de três perguntas:

1. **Onde a estimativa se afasta do real?** Ache a etapa *mais interna* com grande diferença: aqui, 500 contra 50.000. É a raiz; o resto é consequência.
2. **Onde está o tempo?** Note `loops=50000`: uma busca rapidíssima, cinquenta mil vezes.
3. **Muito é lido para pouco sair?** "Linhas removidas pelo filtro: 990.000" pede um índice.

Correções, nesta ordem: atualizar as estatísticas (`ANALYZE`), criar ou ajustar o índice, reescrever a consulta. Só por último, forçar um plano, porque ele ficará forçado também quando os dados mudarem.

## Situação-problema: ontem voava, hoje se arrasta

> **A cena.** De madrugada foram importados 2 milhões de produtos de uma cooperativa. De manhã, a busca que levava 10 ms leva 40 segundos. O código não mudou.

**O que acontece.** As estatísticas são de antes da importação. O banco acredita que a tabela tem 3 mil linhas, para as quais ler tudo e usar laços aninhados é ótimo.

**A teoria.** O plano depende dos *dados*, e não só da consulta. O mesmo SQL pode trocar de plano sozinho, para melhor ou para pior, quando os dados cruzam um limiar. Por isso testar com 100 linhas prova que a consulta está certa, e nada diz sobre a velocidade.

**A solução.** Atualizar as estatísticas ao final de toda carga grande, como último passo do próprio script. Guardar os planos das consultas principais ajuda a perceber a troca.

**O que custa.** Uma amostragem que lê parte da tabela. Barato perto de uma manhã perdida.

## Situação-problema: rápida para todas as feiras, menos uma

> **A cena.** A tela de pedidos abre em 20 ms para 199 feiras. Para a do Centro, leva 10 segundos. Depois de reiniciar os servidores, às vezes a situação *se inverte*.

**O que acontece.** Para não planejar a cada execução, o sistema reaproveita o plano de uma consulta com parâmetro (`feira_id = ?`). Se o plano foi feito pensando em uma feira pequena, o índice é ótimo para ela e péssimo para a do Centro, que tem metade da tabela.

**A teoria.** É o problema da distribuição desigual somado ao reaproveitamento. Não existe *um* plano bom para os dois casos. A "celebridade" voltará no capítulo 26.

**A solução.** Pedir plano novo para essa consulta (a maioria dos bancos permite), ou, melhor, torná-la boa para todos: a tela mostra só os 20 últimos pedidos, e um índice em `(feira_id, criado_em)` atende com `LIMIT 20` lendo poucas páginas *em qualquer feira*.

**O que custa.** Planejar toda vez custa cerca de um milissegundo. O índice custa escrita. Prefira a solução cujo custo **não depende do tamanho** do cliente.

## Situação-problema: o relatório que derrubou a loja

> **A cena.** Todo dia às 11h alguém emite "vendas do ano por produto". Nesse horário a loja inteira fica lenta, inclusive páginas que não têm nada a ver.

**O que acontece.** O relatório lê 200 mil páginas. Ele disputa o disco e **expulsa da memória** as páginas quentes da loja. Terminado o relatório, a loja continua lenta até reaquecer.

**A teoria.** O *buffer pool* é compartilhado. Uma leitura sequencial enorme é o pior visitante para a regra "sai o menos usado recentemente", porque todas as páginas dela são recentes e nenhuma será usada de novo. Vários bancos se protegem reservando um anel pequeno para leituras grandes, o que atenua sem eliminar a disputa.

**A solução.** Para hoje: limite de tempo por consulta e relatórios em uma réplica (capítulo 25). A definitiva é um lugar próprio, com os dados organizados para esse tipo de pergunta. É o tema do capítulo 29.

## Resumo

- SQL descreve; o otimizador escolhe o caminho, estimando páginas e linhas.
- Filtre cedo e dentro do banco.
- Laços aninhados para poucas linhas com índice; hash para muitas; intercalação para dados já ordenados.
- Quando uma operação não cabe na memória, o custo dá um salto.
- Plano ruim quase sempre é estimativa ruim. Compare o estimado com o real.
- O plano muda com os dados: teste com volume realista e atualize as estatísticas após cargas.
- Prefira consultas cujo custo não dependa do tamanho do cliente.

## Para praticar

1. Uma junção entre 10 linhas filtradas de `pedidos` e `clientes` (1 milhão, com índice na chave). Qual algoritmo você espera ver?
2. O plano estima 1 linha e obtém 80 mil em `WHERE estado = 'AM' AND cidade = 'Manaus' AND cep LIKE '690%'`. Qual é a causa provável?
3. Um colega resolve uma consulta lenta trazendo as duas tabelas para o programa e juntando em Python com um dicionário. Que algoritmo ele escreveu? O que perdeu?

<details>
<summary>Respostas comentadas</summary>

1. Laços aninhados com índice: 10 buscas de 3 ou 4 páginas cada. Montar um hash exigiria ler 1 milhão de clientes.
2. As três condições dizem quase a mesma coisa, e o banco multiplicou as frações como se fossem independentes. Estatísticas conjuntas ou um filtro só pela mais específica ajudam.
3. Uma junção por hash. Perdeu os filtros antecipados, transferiu as duas tabelas inteiras pela rede, gastou memória do servidor de aplicação e fixou um algoritmo que não se adapta quando os dados mudam.

</details>

## O problema que fica

Do capítulo 10 ficou uma dívida: o banco altera páginas *na memória* e as grava depois. Se faltar energia nesse intervalo, metade das alterações está no disco e metade evaporou. Como, então, ele promete que o confirmado é confirmado?

**Fontes:** *Database Systems: The Complete Book*, caps. 15 (algoritmos de junção, custo em blocos, memória) e 16 (reescrita, estimativas, histogramas, ordem de junções). Os números do exemplo são próprios. Leitura de planos, reaproveitamento de planos e estatísticas conjuntas são complemento.

---
[← 10. Armazenamento e índices](10-armazenamento-e-indices.md) · [Sumário](SUMARIO.md) · Próximo: [12. Log e recuperação →](12-log-e-recuperacao.md)
