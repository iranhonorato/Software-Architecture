# 13. O monólito, e como não transformá-lo em lama

> **Vem do capítulo 4:** camadas. **Dos capítulos 5 a 12:** um banco único, bem modelado e transacional, cujo interior já conhecemos.
> **Ao final você saberá:** o que é (e o que não é) um monólito, como medir acoplamento e coesão, e como organizar um monólito em módulos.

## O que é um monólito

**Monólito** é um sistema implantado como **uma unidade só**. Todo o código do backend sobe junto, como um programa. É exatamente o que construímos até agora.

A palavra ganhou má fama, injustamente. Repare no que ela *não* diz: não diz que o código é bagunçado, antigo ou lento. Diz apenas como é *implantado*.

### O que ele tem de bom

- **Chamadas internas são quase gratuitas.** Uma função chama outra em nanossegundos e a chamada não se perde no caminho.
- **Transações funcionam.** Pedido e estoque no mesmo banco, com ACID.
- **Tudo em um lugar.** Um programa para rodar, um log para ler, um depurador para seguir o caso inteiro.
- **Barato.** Um servidor resolve por um bom tempo.

### O que ele tem de ruim

- **Implantação em bloco.** Mudar três linhas exige publicar tudo.
- **Falha em bloco.** Se a geração de relatórios esgota a memória, a venda cai junto.
- **Escala em bloco.** Se só a busca está pesada, ainda assim é preciso replicar o programa inteiro.

Para a equipe de uma pessoa da Feirinha, o primeiro grupo vale muito e o segundo quase não incomoda. O segundo cresce com o *tamanho da equipe* e com a *diferença de necessidades* entre as partes.

## A grande bola de lama

O vilão verdadeiro tem outro nome: ***Big Ball of Mud***, descrito por Brian Foote e Joseph Yoder em 1997. É o sistema sem estrutura discernível, em que tudo conhece tudo. O sintoma é uma frase: *"mexi no cupom e quebrou a entrega"*.

Ninguém decide construir uma. Ela surge aos poucos, um atalho por vez. Para evitá-la, precisamos de dois conceitos.

### Acoplamento

Duas partes estão **acopladas** se mudar uma pode exigir mudar a outra. Algum acoplamento é inevitável, já que partes que não se relacionam não formam um sistema. O problema é o acoplamento *desnecessário* ou *escondido*:

```py
# Dentro do módulo de cupons:
banco.execute("UPDATE pedidos SET total = total - 500 WHERE id = ?", (pedido_id,))
```

O módulo de cupons conhece a tabela de pedidos por dentro. Quem alterar a coluna `total` quebrará os cupons sem ter como saber.

### Coesão

**Coesão** mede o quanto as coisas *dentro* de uma parte pertencem umas às outras. Um módulo `pagamentos` com cobrar, estornar e consultar é coeso. Um `utilidades` com formatar data, enviar e-mail e calcular frete é uma gaveta de bagunça.

Um teste rápido: **tente dar um nome**. Se só sai "gerenciador" ou "outros", a coesão é baixa.

A meta clássica: **alta coesão dentro, baixo acoplamento entre**.

## Dois jeitos de fatiar

As camadas do capítulo 4 agrupam por *tipo técnico*. A alternativa é agrupar por *assunto*, ou **domínio**:

```text
Por camada técnica               Por domínio

feirinha/                        feirinha/
  apresentacao/                    catalogo/
    produtos.py                      api.py  regras.py  dados.py
    pedidos.py                     pedidos/
    pagamentos.py                    api.py  regras.py  dados.py
  negocio/                         pagamentos/
    produtos.py                      api.py  regras.py  dados.py
    pedidos.py                     entregas/
    pagamentos.py                    api.py  regras.py  dados.py
  persistencia/
    ...
```

Chega o pedido "permitir pagamento por Pix". À esquerda, mexe-se em três pastas compartilhadas com todos os assuntos. À direita, em uma. Como as mudanças costumam vir por assunto do negócio, a divisão por domínio tende a mantê-las locais. As camadas não sumiram: foram para *dentro* de cada módulo.

## Monólito modular

É um monólito (uma unidade de implantação) dividido por domínio, com fronteiras **levadas a sério**. Três regras:

**1. Cada módulo tem uma porta de entrada.** Os outros só usam o que está nela.

```py
# feirinha/pedidos/__init__.py  -> a porta
def aplicar_desconto(pedido_id: int, valor_centavos: int) -> None: ...
def buscar_resumo(pedido_id: int) -> ResumoDoPedido: ...
```

```py
# O módulo de cupons, agora:
from feirinha import pedidos
pedidos.aplicar_desconto(pedido_id, 500)
```

Agora `pedidos` pode reorganizar suas tabelas à vontade. E a regra "desconto não pode passar do total" fica onde deveria: dentro de `pedidos`.

**2. Cada tabela tem um módulo dono.** Só ele lê e escreve nela. O banco é um só, mas com território demarcado.

**3. As dependências não formam ciclo.** Se `pedidos` usa `pagamentos` e `pagamentos` usa `pedidos`, os dois são, na prática, um módulo só.

```text
        cupons      entregas
           \          /
            v        v
            pedidos ───> pagamentos
               |
               v
            catalogo
```

Fronteiras que dependem de boa vontade não duram. No capítulo 35 vamos escrever um teste que *reprova* o código que as viola.

## Situação-problema: o cupom que só vale para os 100 primeiros

> **A cena.** `FEIRA10` vale para 100 usos. O módulo de pedidos lê a contagem, vê 99 e aplica o desconto. O módulo de assinaturas faz a mesma coisa em outro ponto do código. Resultado: 108 usos.

**O que acontece.** Há dois problemas sobrepostos. O primeiro é a corrida do capítulo 8. O segundo é de *arquitetura*: a regra "no máximo 100" está escrita em dois lugares, e corrigir um deles não corrige o outro.

**A teoria.** Uma regra que precisa ser sempre verdadeira é uma **invariante**. Toda invariante precisa de **um dono**: um único módulo por onde passam todas as mudanças que podem violá-la. Sem isso, a proteção vale tanto quanto o pedaço de código mais descuidado.

**A solução.** O módulo `cupons` é dono da tabela e expõe uma operação completa, não uma consulta seguida de uma gravação:

```py
# cupons/__init__.py
def consumir(transacao, codigo: str) -> bool:
    """Gasta um uso. Devolve False se o cupom se esgotou."""
    r = transacao.execute(
        "UPDATE cupons SET usos = usos + 1 WHERE codigo = ? AND usos < limite", (codigo,)
    )
    return r.rowcount == 1
```

Quem chama passa a **transação já aberta**. Assim, se a criação do pedido falhar, o uso do cupom é desfeito junto. Essa é uma vantagem concreta do monólito, e no capítulo 34 veremos quanto custa ficar sem ela.

**O que custa.** Durante uma campanha, todos os pedidos passam a disputar a *mesma linha* do cupom, e cada um a segura até o `COMMIT`. Consuma o cupom por último na transação, para segurar a trava pelo menor tempo. O capítulo 22 mostra como calcular esse limite.

## Por que se dar ao trabalho?

Primeiro, porque torna o sistema mais fácil de entender hoje. Segundo, porque preserva a opção de amanhã: se um dia `pagamentos` precisar virar um programa separado, a costura já existe. *Fundamentals* recomenda justamente isso: ter no banco a mesma separação dos componentes facilita migrar depois, se for preciso.

O inverso também vale. **Dividir uma bola de lama em vários serviços produz uma bola de lama distribuída**, com todos os problemas de antes mais os da rede.

```text
Decisão:  monólito modular, dividido por domínio, com um banco relacional.
Porquê:   equipe pequena; regras mudam por assunto; estoque e pedido
          precisam de transação.
Custo:    implantação, falha e escala continuam em bloco; as fronteiras
          exigem disciplina.
```

## Resumo

- Monólito é modo de implantar, não sinônimo de código ruim.
- O vilão é a falta de estrutura, a bola de lama.
- Alta coesão dentro, baixo acoplamento entre.
- Dividir por domínio mantém a maioria das mudanças em um lugar.
- Monólito modular: porta de entrada, dono por tabela, sem ciclos.
- Toda regra que não pode ser violada precisa de um único módulo dono.

## Para praticar

1. `entregas` precisa do endereço do cliente e faz `SELECT endereco FROM clientes`. O que fazer?
2. A empresa tem um monólito confuso e quer "resolver migrando para microsserviços". Que risco você apontaria?

<details>
<summary>Respostas comentadas</summary>

1. Pedir ao módulo dono: `clientes.buscar_endereco(id)`. Ou, melhor, receber o endereço junto com o pedido, já que a entrega deve ir para o endereço informado na compra, mesmo que o cadastro mude depois. É um fato histórico, como o preço no capítulo 5.
2. As fronteiras confusas continuarão confusas, agora com rede no meio e sem transações. Melhor criar os módulos dentro do monólito primeiro.

</details>

## O problema que fica

Os módulos têm fronteiras. Dentro deles, porém, a bagunça continua possível: em `pagamentos`, a mesma escada de `if forma == "pix"` se repete em quatro funções, e a Ana acabou de pedir uma forma nova. As fronteiras dizem *onde* cada regra mora. Como escrever o que está lá dentro para que mudar seja fácil?

**Fontes:** *Fundamentals*, caps. 3, 8, 9, 10 e 18; *The Hard Parts*, caps. 2 a 5.

---
[← 12. Log e recuperação](12-log-e-recuperacao.md) · [Sumário](SUMARIO.md) · Próximo: [14. Princípios de design →](14-principios-de-design.md)
