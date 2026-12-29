# 15. O monólito, e como ele vira lama

> **Vem do capítulo 6:** camadas. **Dos capítulos 7 a 14:** um banco único, bem modelado e transacional, cujo interior já conhecemos.
> **Ao final você saberá:** o que é (e o que não é) um monólito, o que se ganha e se perde com ele, quais mitos ignorar e como medir acoplamento e coesão antes que a estrutura se perca.

## O que é um monólito

**Monólito** é um sistema implantado como **uma unidade só**. Todo o código do backend sobe junto, como um programa. É exatamente o que construímos até agora.

A palavra ganhou má fama, injustamente. Repare no que ela *não* diz: não diz que o código é bagunçado, antigo ou lento. Diz apenas como é *implantado*.

Ela também não diz quantas *cópias* existem. O mesmo programa pode rodar em dez máquinas e continuar sendo um monólito, porque as dez recebem o mesmo pacote.

### Três sistemas com o mesmo nome

Quando alguém diz "temos um monólito", pode estar falando de coisas muito diferentes:

| Tipo | Implantação | Por dentro | Onde está a dor |
|---|---|---|---|
| **Sem estrutura** | Uma unidade | Tudo conhece tudo | Em qualquer mudança |
| **Em camadas** | Uma unidade | Dividido por tipo técnico (capítulo 6) | Cada assunto atravessa todas as camadas |
| **Modular** | Uma unidade | Dividido por assunto, com fronteiras | Exige disciplina para manter |

São duas perguntas independentes: *como se implanta?* e *como se organiza por dentro?* A maior parte das críticas ao monólito é, na verdade, crítica à primeira linha da tabela.

## Por dentro: a compra do Beto

Siga um pedido dentro do processo:

```text
┌───────────────────── um processo ─────────────────────┐
│ POST /pedidos                                         │
│   └─> checkout.finalizar()                            │
│         ├─> pedidos.criar(...)     chamada de função  │
│         ├─> cupons.usar(...)       chamada de função  │
│         └─> pagamentos.registrar() chamada de função  │
└───────────────┬───────────────────────────────────────┘
                │  BEGIN ... COMMIT   (uma transação para todos)
             [ banco ]
```

Cada seta é uma chamada de função, e disso saem quase todas as vantagens.

### O que ele tem de bom

- **Chamadas internas são quase gratuitas.** Levam nanossegundos e não se perdem no caminho.
- **Transações funcionam.** Pedido, cupom e estoque no mesmo banco, com ACID. Ou tudo vale, ou nada.
- **Mudar uma fronteira é barato.** Mover uma regra de `pedidos` para `cupons` é editar arquivos. As ferramentas acham todos os usos, e a mudança inteira entra de uma vez.
- **Um lugar para olhar.** Um programa para rodar no seu computador, um log para ler, um depurador para seguir o caso inteiro.
- **Barato.** Um servidor resolve por um bom tempo, e uma pessoa consegue operá-lo.

A terceira é a mais esquecida e a mais valiosa no começo, quando ninguém sabe ainda onde ficam as fronteiras certas.

### O que ele tem de ruim

- **Implantação em bloco.** Mudar três linhas exige publicar tudo. Uma mudança com defeito segura as outras.
- **Falha em bloco.** Se a geração de relatórios esgota a memória, a venda cai junto.
- **Escala em bloco.** Se só a busca está pesada, ainda assim é preciso replicar o programa inteiro.
- **Tecnologia em bloco.** Uma linguagem e uma versão de cada biblioteca para todos. Atualizar a de um atualiza a de todos.

Para a equipe de uma pessoa da Feirinha, o primeiro grupo vale muito e o segundo quase não incomoda. O segundo cresce com o *tamanho da equipe* e com a *diferença de necessidades* entre as partes. O capítulo 37 mostra até onde dá para aliviar cada um sem dividir o sistema.

### Mitos

| Diz-se | Na verdade |
|---|---|
| "Monólito não escala" | Várias cópias atrás de um distribuidor escalam muito. O limite costuma ser o banco, e ele seria o limite de qualquer forma |
| "Monólito é legado" | É um modo de implantar. Um sistema criado ontem pode ser um |
| "Monólito é código acoplado" | O acoplamento vem da falta de fronteiras. Com rede no meio, ele fica pior, não melhor |
| "Todo mundo começa monólito e *evolui*" | Dividir não é uma promoção. Muitos sistemas de sucesso nunca precisaram |

### Quando é a escolha certa

Uma ou poucas equipes; um domínio que ainda está sendo descoberto; regras que precisam de transação; pouco dinheiro ou pouca gente para operar. É o retrato da Feirinha, e da maioria dos sistemas.

## A grande bola de lama

O vilão verdadeiro tem outro nome: ***Big Ball of Mud***, descrito por Brian Foote e Joseph Yoder em 1997. É o sistema sem estrutura discernível, em que tudo conhece tudo. O sintoma é uma frase: *"mexi no cupom e quebrou a entrega"*.

Ninguém decide construir uma. Ela surge aos poucos:

1. A tela de cupons precisa do total do pedido. Ler a tabela direto leva cinco minutos; pedir uma função a quem cuida de pedidos, um dia. Lê-se a tabela.
2. Outros três lugares copiam a ideia, que "já funciona ali".
3. Ninguém mais altera a coluna `total`, porque não se sabe quem a usa. Cria-se `total_2`.
4. Mudanças pequenas passam a levar semanas, e a pressa produz mais atalhos.

Cada passo foi razoável isoladamente. Para enxergar o problema cedo, precisamos de dois conceitos.

## Acoplamento

Duas partes estão **acopladas** se mudar uma pode exigir mudar a outra. Algum acoplamento é inevitável, já que partes que não se relacionam não formam um sistema. O problema é o acoplamento *desnecessário* ou *escondido*:

```py
# Dentro do código de cupons:
banco.execute("UPDATE pedidos SET total = total - 500 WHERE id = ?", (pedido_id,))
```

O código de cupons conhece a tabela de pedidos por dentro. Quem alterar a coluna `total` quebrará os cupons sem ter como saber.

Nem todo acoplamento pesa igual. Do mais leve ao mais grave:

| O que uma parte sabe da outra | Exemplo | Quem quebra |
|---|---|---|
| O nome de uma operação | `pedidos.aplicar_desconto(512, 500)` | Só se a operação mudar |
| O formato dos dados | Espera um campo `total` em centavos | Se o campo mudar de nome ou de unidade |
| A ordem dos passos | "Chame `validar` antes de `gravar`" | Se alguém esquecer |
| O interior | Escreve na tabela da outra | A qualquer mudança, em silêncio |

### Medindo

*Fundamentals* apresenta duas contagens simples sobre "quem usa quem":

- **acoplamento de entrada** (*aferente*): quantos dependem de mim. Alto significa *cuidado ao mudar*;
- **acoplamento de saída** (*eferente*): de quantos eu dependo. Alto significa *quebro com facilidade*.

A **instabilidade** é a parte de saída no total: `saída ÷ (entrada + saída)`. Perto de 0, muitos contam com você e você não conta com ninguém. Perto de 1, o contrário. Nenhum extremo é ruim em si. O perigo é a parte de que *todos* dependem depender, ela mesma, de muita coisa.

## Coesão

**Coesão** mede o quanto as coisas *dentro* de uma parte pertencem umas às outras. Um módulo `pagamentos` com cobrar, estornar e consultar é coeso. Um `utilidades` com formatar data, enviar e-mail e calcular frete é uma gaveta de bagunça.

Um teste rápido: **tente dar um nome**. Se só sai "gerenciador" ou "outros", a coesão é baixa.

A meta clássica: **alta coesão dentro, baixo acoplamento entre**. As duas se puxam. Quem separa coisas que pertencem juntas ganha partes pequenas *e* muito acoplamento entre elas.

## Situação-problema: mexi no cupom e quebrou a entrega

> **A cena.** Uma mudança de duas linhas em `cupons` derruba o cálculo de rotas de entrega. "Mas um não tem nada a ver com o outro!"

**O que acontece.** Entrega não usa cupons. Usa pedidos, que usa cupons. O caminho existe, só não é visível em nenhum arquivo. Basta desenhar quem usa quem e seguir as setas de trás para a frente:

```python
USA = {
    "catalogo": set(),
    "pagamentos": set(),
    "clientes": set(),
    "pedidos": {"catalogo", "pagamentos", "clientes", "cupons"},
    "cupons": {"pedidos"},  # aplica o desconto no pedido
    "entregas": {"pedidos", "clientes"},
}


def quem_usa(parte):
    return {p for p, usados in USA.items() if parte in usados}


def alcance(parte):
    """Tudo o que pode quebrar se 'parte' mudar."""
    atingidos, a_ver = set(), [parte]
    while a_ver:
        for p in quem_usa(a_ver.pop()) - atingidos:
            atingidos.add(p)
            a_ver.append(p)
    return atingidos


print(f"{'parte':<11} entrada saída instab. alcance")
for parte in USA:
    entrada, saida = len(quem_usa(parte)), len(USA[parte])
    instabilidade = saida / (entrada + saida)
    print(f"{parte:<11} {entrada:^7} {saida:^5} {instabilidade:^7.2f} {', '.join(sorted(alcance(parte))) or 'ninguém'}")
```

Saída:

```text
parte       entrada saída instab. alcance
catalogo       1      0    0.00   cupons, entregas, pedidos
pagamentos     1      0    0.00   cupons, entregas, pedidos
clientes       2      0    0.00   cupons, entregas, pedidos
pedidos        2      4    0.67   cupons, entregas, pedidos
cupons         1      1    0.50   cupons, entregas, pedidos
entregas       0      2    1.00   ninguém
```

**A teoria.** O impacto de uma mudança é **transitivo**: segue as setas até o fim. E há algo pior na tabela. `cupons` aparece no próprio alcance, e `pedidos` também: um usa o outro. É um **ciclo**, e dentro de um ciclo não existe "mudar só um". Na prática, os dois são uma parte só com dois nomes.

**A solução** tem dois tempos. *Agora:* cortar o ciclo. Pedidos não precisa saber que cupons existem; para ele, basta que alguém peça um desconto. Quem conhece os dois passa a ser o fechamento da compra, *acima* deles:

```py
# checkout: usa os dois, e nenhum dos dois o conhece
pedido = pedidos.criar(cesta)
cupons.usar("FEIRA10", pedido.id)     # cupons chama pedidos.aplicar_desconto
```

Sem a seta de `pedidos` para `cupons`, o alcance de `cupons` cai para um só: `checkout`. A entrega ficou fora dele.

*Para sempre:* tornar a estrutura visível e vigiada. Esse programa é um rascunho do que o capítulo 51 fará com o código de verdade.

**O que custa.** Uma parte a mais, que conhece as outras. E o alcance não some: mudar `pedidos` ainda atinge entregas, cupons e checkout. Ele fica menor e *previsível*.

## Resumo

- Monólito é modo de implantar, não sinônimo de código ruim.
- "Como se implanta" e "como se organiza por dentro" são perguntas separadas.
- Ganhos: chamadas baratas, transações, fronteiras fáceis de mover, operação simples.
- Custos: implantação, falha, escala e tecnologia em bloco. Crescem com a equipe.
- O vilão é a falta de estrutura, e ela chega um atalho razoável por vez.
- Alta coesão dentro, baixo acoplamento entre. O pior acoplamento é conhecer o interior do outro.
- O impacto de uma mudança segue as setas; ciclos fundem as partes.

## Para praticar

1. Um sistema tem 15 programas, implantados sempre juntos, todos lendo e escrevendo nas mesmas tabelas. É um monólito?
2. Na tabela da situação-problema, `clientes` tem entrada 2 e saída 0. O que isso recomenda a quem vai alterá-lo?
3. A empresa tem um monólito confuso e quer "resolver separando em vários programas". Que risco você apontaria?

<details>
<summary>Respostas comentadas</summary>

1. Tem os defeitos de um, sem as vantagens: implanta em bloco e acopla pelas tabelas, mas perdeu as chamadas baratas e a simplicidade. O capítulo 44 dá nome a isso.
2. Cuidado com o que ele *oferece*: acrescentar é seguro; renomear ou remover atinge dois módulos diretamente e mais por tabela. É a regra dos contratos do capítulo 5. Por dentro, pode mudar à vontade.
3. As fronteiras confusas continuarão confusas, agora com rede no meio e sem transações. Melhor criar as fronteiras dentro do monólito primeiro.

</details>

## O problema que fica

Sabemos medir a lama e cortar um ciclo. Falta o plano da casa. Antes de erguer paredes, é preciso saber onde elas devem ficar, e isso não está no código: está nas regras do negócio.

**Fontes:** *Fundamentals*, caps. 3 (acoplamento, coesão, instabilidade), 9 (bola de lama; monolítico e distribuído) e 10. A discussão dos mitos e o cálculo de alcance são complemento.

---
[← 14. Log e recuperação](14-log-e-recuperacao.md) · [Sumário](SUMARIO.md) · Próximo: [16. Modelagem de domínio →](16-modelagem-de-dominio.md)
