# 3. Decidir e registrar: trade-offs, alternativas e ADRs

> **Vem do capítulo 1:** tudo é trade-off, e o porquê importa mais que o como. **Do capítulo 2:** exigências, prioridades e restrições.
> **Ao final você saberá:** comparar alternativas com critério, gastar em cada decisão o esforço que ela merece e escrever um registro que sobreviva a quem decidiu.

## Uma decisão tem partes

"Vamos usar um servidor só" é o *fim* de uma decisão. Para que alguém possa concordar, discordar ou revê-la, faltam as outras partes:

1. **Contexto:** que problema, com que restrições?
2. **Alternativas:** o que mais foi considerado?
3. **Critérios:** o que pesou?
4. **Escolha.**
5. **Consequências:** o que se ganha, e o que se aceita perder?
6. **Revisão:** o que faria mudar de ideia?

Este livro usa esse raciocínio em todos os capítulos. Quando um padrão ou um estilo aparecer, leia-o assim: *que problema, que alternativas, que consequências?*

## Quanto esforço ela merece?

O teste do capítulo 1, *quanto custa voltar atrás*, diz onde gastar tempo:

| | Barata de desfazer | Cara de desfazer |
|---|---|---|
| **Impacto pequeno** | Decida agora, sozinho | Uma conversa rápida |
| **Impacto grande** | Experimente e observe | Compare, registre, peça opinião |

Um atalho valioso: às vezes dá para **mudar a casa da tabela**. Antes de comparar três fornecedores de pagamento por um mês, pergunte se é possível isolar o fornecedor em um ponto só do código. Se for, a decisão cara ficou barata.

E adiar também é decidir. *Fundamentals* fala no **último momento responsável**: o ponto em que esperar mais custa mais do que se aprende. Antes dele, espere. Depois, a falta de decisão vira a decisão.

## Comparar sem se enganar

Um exemplo do primeiro dia. Como os produtores vão receber os pedidos?

**Primeiro, liste pelo menos três alternativas.** Com uma, não há escolha. Com duas, a discussão vira torcida. E uma delas é sempre *não fazer nada*.

**Depois, elimine pelas exigências.** Do capítulo 2 veio que o galpão não tem sinal.

**Só então compare o que sobrou, pelas prioridades:**

| Alternativa | Funciona sem sinal? | Custo | Fácil de mudar | Se falhar |
|---|---|---|---|---|
| Nada (mensagens no celular) | Não ✘ | Zero | – | Pedidos se perdem |
| Aplicativo para produtores | Só se for feito para isso | Meses | Ruim | Ninguém separa |
| Lista impressa às 5h | **Sim** | Uma tarde | Ótimo | A Ana reimprime |
| Painel na tela do galpão | Precisa de cabo | Semanas | Bom | Volta-se ao papel |

A lista impressa não vence por ser elegante. Vence porque atende à exigência pelo menor custo e *não impede* as outras depois.

Três cuidados:

- **Consequência, não adjetivo.** "Mais moderno" não ajuda. "Leva três meses" ajuda.
- **O mesmo rigor para a favorita.** Escreva a pior consequência da opção de que você mais gosta. Se não achar nenhuma, lembre-se da primeira lei.
- **Na dúvida, experimente.** Um teste de dois dias encerra discussões de duas semanas.

## Registrar: o ADR

As três linhas do capítulo 1 (decisão, porquê, custo) crescem para um **registro de decisão de arquitetura**, ou **ADR** (*Architecture Decision Record*). É um arquivo curto, numerado, guardado junto do código:

```markdown
# 1. Usar um único banco de dados

## Status
Aceita em 02/08. Rever se houver mais de uma equipe.

## Contexto
Uma pessoa programa. Estoque e pagamento precisam bater sempre (exigência).
O orçamento é de R$ 500 por mês (restrição).
Alternativas: (a) planilha compartilhada; (b) um banco; (c) um banco para
pedidos e outro para produtos.

## Decisão
Um banco único, porque só (b) garante que pedido e estoque mudem juntos
com uma pessoa para cuidar de tudo.
(a) não impede venda dupla. (c) dobra o trabalho sem ganho hoje.

## Consequências
+ Uma cópia de segurança, um lugar para consultar.
- Se o banco cair, tudo cai. Aceito: voltamos em até 2 horas.
```

O que torna um ADR útil:

- **Uma decisão por registro.** Se houver "e também", são dois.
- **Alternativas recusadas, com o motivo.** É a parte mais consultada. Evita repetir a discussão.
- **Consequências ruins, por escrito.** Um registro só com vantagens é propaganda.
- **Uma página.** Se for maior, ninguém escreve o próximo.
- **Junto do código**, para ser revisado como ele.

### Não se edita o passado

Se a decisão mudar, **não altere o registro antigo**: marque-o como "substituído pelo nº 27" e escreva o 27. O histórico evita que alguém proponha, daqui a um ano, a ideia que já foi testada e abandonada.

Com o tempo, a pasta conta a história do sistema. Um pequeno programa a mantém coerente:

```python
ADRS = {
    1: {"titulo": "Um único banco de dados", "status": "aceita"},
    2: {"titulo": "Pedidos por planilha", "status": "substituída por 4"},
    3: {"titulo": "Lista impressa às 5h", "status": "aceita", "rever_em": "2026-06"},
    4: {"titulo": "Pedidos pelo site", "status": "aceita"},
    5: {"titulo": "Limite de 20 itens por cesta", "status": "aceita"},
    6: {"titulo": "Aviso ao produtor por SMS", "status": "substituída por 9"},
}


def problemas(adrs, hoje):
    for numero, adr in adrs.items():
        if adr["status"].startswith("substituída por "):
            nova = int(adr["status"].split()[-1])
            if nova not in adrs:
                yield f"nº {numero}: aponta para o nº {nova}, que não existe"
        elif adr.get("rever_em", "9999") <= hoje:
            yield f"nº {numero}: a revisão venceu em {adr['rever_em']}"


print("Em vigor:", [n for n, a in ADRS.items() if a["status"] == "aceita"])
for problema in problemas(ADRS, hoje="2026-09"):
    print("ATENÇÃO", problema)
```

Saída:

```text
Em vigor: [1, 3, 4, 5]
ATENÇÃO nº 3: a revisão venceu em 2026-06
ATENÇÃO nº 6: aponta para o nº 9, que não existe
```

Dois esquecimentos comuns: uma decisão provisória que ninguém voltou a olhar e uma substituição anunciada cujo registro novo nunca foi escrito.

### O que merece um registro?

Escreva quando a decisão for cara de desfazer, quando surpreender quem chegar depois ou quando tiver sido discutida por mais de meia hora. Não registre a escolha de cada biblioteca.

## Situação-problema: a cerca no meio do nada

> **A cena.** Alguém novo na equipe encontra uma linha estranha: a cesta aceita no máximo 20 itens. Não há comentário. "Que limite sem sentido, estamos perdendo venda." Remove. No sábado, um restaurante pede 60 caixas, e a caminhonete do produtor leva 20. Quarenta caixas de hortaliça ficam ao sol.

**O que acontece.** O limite não era um capricho nem um defeito. Era uma restrição do mundo físico, escrita em código e sem explicação.

**A teoria.** É a **cerca de Chesterton**, de um texto do escritor G. K. Chesterton: se você encontra uma cerca no meio do campo e não vê para que serve, *não a derrube*. Descubra primeiro por que foi posta. Pode ser que o motivo tenha acabado, e aí se remove com segurança.

O corolário é para quem constrói: **quem ergue a cerca deve deixar a placa.** O código mostra *como* é. Nunca mostra as alternativas recusadas nem o caminhão pequeno.

**A solução** tem dois lados:

- *Para quem chega:* antes de remover o que parece absurdo, procure o registro, o histórico do código e quem estava lá. Sem resposta, remova de forma reversível e observe.
- *Para quem decide:* um ADR de dez linhas e, no código, o número dele:

```py
MAXIMO_DE_ITENS = 20  # capacidade da caminhonete: ver ADR nº 5
```

**O que custa.** Quinze minutos por decisão importante, e disciplina para manter. O preço de não ter é pago por outra pessoa, mais tarde, e por isso é tão fácil de ignorar.

## Decidir em grupo

- **Escreva antes de reunir.** Um rascunho de ADR com status *proposta* rende mais que uma hora de conversa sem texto.
- **Ouça quem vai operar e quem vai manter.** São eles que pagam as consequências.
- **Defina quem decide.** Consultar todos não significa exigir que todos concordem.
- **Discordar e seguir.** Quem foi voto vencido tem direito a ver seu argumento nas alternativas.
- **Julgue pelo que se sabia.** Uma boa decisão pode ter mau resultado. O contexto escrito permite ver a diferença.

## Resumo

- Decisão tem contexto, alternativas, critérios, escolha, consequências e condição de revisão.
- Gaste esforço conforme o custo de voltar atrás, e tente baratear esse custo.
- Três alternativas no mínimo, incluindo não fazer nada. Elimine por exigência; depois compare.
- ADR: curto, numerado, junto do código, com o que foi recusado e o lado ruim.
- Não edite o passado: substitua.
- Antes de derrubar a cerca, descubra por que ela existe.

## Para praticar

1. Um ADR diz: "Decisão: usar a ferramenta X. Motivo: é a melhor do mercado". O que falta?
2. A equipe descobre que a decisão nº 1 deu errado. Quem a tomou deve ser cobrado?

<details>
<summary>Respostas comentadas</summary>

1. Quase tudo: que problema ela resolve, quais outras foram avaliadas, melhor *em quê* e *para quem*, e que custo se aceitou. Quando o contexto mudar, ninguém saberá se o motivo ainda vale.
2. Pergunte primeiro o que se sabia na época. Se o contexto registrado era razoável e o mundo mudou, a decisão foi boa e venceu. Se havia informação ignorada, o que se corrige é o modo de decidir. Cobrar pessoas ensina a equipe a não registrar.

</details>

## O problema que fica

Sabemos o que a Ana quer, o que priorizar e como escolher. Falta matéria-prima: para comparar soluções é preciso conhecer as peças. O que acontece, fisicamente, quando um cliente digita o endereço da Feirinha e aperta Enter?

**Fontes:** *Fundamentals*, caps. 1, 2 e 19 (leis da arquitetura, ADRs, último momento responsável); *The Hard Parts*, caps. 1 e 15 (análise de trade-offs). O formato de ADR foi popularizado por Michael Nygard. A tabela de esforço e o uso da cerca de Chesterton são complemento.

---
[← 2. Requisitos e atributos de qualidade](02-requisitos-e-atributos-de-qualidade.md) · [Sumário](SUMARIO.md) · Próximo: [4. A viagem de uma requisição →](04-a-viagem-de-uma-requisicao.md)
