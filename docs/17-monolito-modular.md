# 17. O monólito modular: paredes dentro de casa

> **Vem do capítulo 15:** acoplamento, coesão, ciclos e o alcance de uma mudança. **Do capítulo 16:** contextos delimitados. **Dos capítulos 7 a 10:** tabelas com dono e transações.
> **Ao final você saberá:** fatiar por domínio, desenhar a porta de um módulo, dividir as tabelas sem dividir o banco, quebrar ciclos e manter tudo isso de pé quando a pressa aperta.

## Dois jeitos de fatiar

As camadas do capítulo 6 agrupam por *tipo técnico*. A alternativa é agrupar por *assunto*, ou **domínio**:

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

### Quais serão os módulos?

Os contextos do capítulo 16 são os candidatos naturais: um módulo por contexto. O código que já existe confirma ou corrige o desenho:

- **Veja o que muda junto.** O histórico do código conta: arquivos sempre alterados na mesma leva pertencem ao mesmo módulo.
- **Veja o que precisa valer junto.** Regras que exigem a mesma transação preferem morar juntas.
- **Veja onde há mais setas.** Dois módulos que se chamam o tempo todo talvez sejam um.

Comece com **poucos módulos grandes**. Dividir um módulo depois é fácil; descobrir que dois deveriam ser um, depois de meses de ligações entre eles, é penoso.

## Monólito modular

É um monólito (uma unidade de implantação) dividido por domínio, com fronteiras **levadas a sério**. Três regras o sustentam.

### Regra 1: cada módulo tem uma porta de entrada

Os outros só usam o que está nela.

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

Uma boa porta:

- oferece **operações do negócio** (`cancelar`), não acesso a dados (`definir_estado`);
- é **estreita**: cada item exposto é uma promessa a manter;
- devolve **dados próprios para fora** (`ResumoDoPedido`), e não a linha da tabela.

### Regra 2: cada tabela tem um módulo dono

Só ele lê e escreve nela. O banco é um só, mas com território demarcado. Muitos bancos permitem agrupar tabelas em **esquemas** (`pedidos.itens`, `cupons.usos`), o que deixa o dono visível no nome.

E as junções entre módulos? É a pergunta mais difícil do capítulo. As opções, da mais rígida à mais solta:

| Opção | Como | Quando |
|---|---|---|
| Pedir ao dono | `clientes.buscar_nomes([1, 2, 3])` | O padrão. Peça em lote, para não cair no N+1 (capítulo 7) |
| Guardar o fato | O pedido grava o endereço da compra | Quando é história, e não cópia (capítulo 8) |
| Visão publicada | O dono mantém uma visão (capítulo 9) que os outros podem ler | Listagens e relatórios |
| Junção direta | `JOIN` com a tabela alheia | Exceção registrada, só para leitura |

E a chave estrangeira entre módulos (`pedidos.cliente_id → clientes.id`)? Ela protege contra pedido sem cliente e amarra os dois módulos. Enquanto o banco for um só, **mantenha**: a proteção vale mais que a pureza. Anote que ela é uma amarra, para o dia em que precisar cortá-la.

### Regra 3: as dependências não formam ciclo

```text
        cupons      entregas
           \          /
            v        v
            pedidos ───> pagamentos
               |
               v
            catalogo
```

Quando um ciclo aparece, há quatro saídas:

1. **Passar o dado** em vez de buscá-lo. Se `entregas` só quer o endereço, quem a chama pode informá-lo.
2. **Subir a coordenação.** Se `pedidos` e `cupons` precisam um do outro, crie quem use os dois. Foi o que fez o `checkout` no capítulo 15.
3. **Extrair o comum.** O que ambos querem do outro talvez seja um terceiro assunto.
4. **Juntar.** Se nada funciona, talvez sejam um módulo só. Não é derrota.

Há uma quinta, inverter a seta com avisos, que depende de ideias dos capítulos 18 e 23.

### E o código que todos usam?

Dinheiro, datas, identificadores: algum código é mesmo comum. Mantenha-o **pequeno e estável**, sem regras de negócio. Um módulo `comum` que cresce toda semana é a bola de lama com outro nome, e com o maior acoplamento de entrada do sistema.

## Fazer a parede existir

Fronteiras que dependem de boa vontade não duram. Em ordem de força:

1. **Combinado**, escrito e revisado. Falha na primeira sexta-feira.
2. **Teste de importações**, que *reprova* quem entra sem usar a porta. Vamos escrevê-lo no capítulo 51.
3. **Vigia no banco**, que recusa o acesso à tabela alheia.

O terceiro pega o que os outros não veem: SQL escondido em texto. No SQLite, uma função consultada antes de cada comando faz esse papel nos testes. (No PostgreSQL, usam-se usuários com privilégios diferentes, como no capítulo 9.)

```python
import sqlite3
from contextlib import contextmanager

DONO = {"pedidos": "pedidos", "cupons": "cupons"}  # tabela -> módulo
VIGIADAS = {sqlite3.SQLITE_READ, sqlite3.SQLITE_INSERT, sqlite3.SQLITE_UPDATE, sqlite3.SQLITE_DELETE}
atual = [None]


def vigia(acao, tabela, *_):
    invade = acao in VIGIADAS and atual[0] and DONO.get(tabela, atual[0]) != atual[0]
    return sqlite3.SQLITE_DENY if invade else sqlite3.SQLITE_OK


@contextmanager
def modulo(nome):
    anterior, atual[0] = atual[0], nome
    try:
        yield
    finally:
        atual[0] = anterior


banco = sqlite3.connect(":memory:", cached_statements=0)
banco.executescript("""
    CREATE TABLE pedidos (id INTEGER PRIMARY KEY, total INTEGER);
    CREATE TABLE cupons (codigo TEXT PRIMARY KEY, usos INTEGER, limite INTEGER);
    INSERT INTO pedidos VALUES (512, 4500);
    INSERT INTO cupons VALUES ('MENOS5', 99, 100);
""")
banco.set_authorizer(vigia)


def aplicar_desconto(pedido_id, valor):  # a porta de "pedidos"
    with modulo("pedidos"):
        banco.execute("UPDATE pedidos SET total = total - ? WHERE id = ?", (valor, pedido_id))


def cupom_invasor(pedido_id):
    with modulo("cupons"):
        banco.execute("UPDATE pedidos SET total = total - 500 WHERE id = ?", (pedido_id,))


def cupom_educado(pedido_id):
    with modulo("cupons"):
        banco.execute("UPDATE cupons SET usos = usos + 1 WHERE codigo = 'MENOS5'")
        aplicar_desconto(pedido_id, 500)


for usar in (cupom_invasor, cupom_educado):
    try:
        with banco:  # uma transação, dois módulos
            usar(512)
        print(usar.__name__, "-> aceito")
    except sqlite3.DatabaseError as erro:
        print(usar.__name__, "-> recusado:", erro)
print("total:", banco.execute("SELECT total FROM pedidos").fetchone()[0])
```

Saída:

```text
cupom_invasor -> recusado: access to pedidos.total is prohibited
cupom_educado -> aceito
total: 4000
```

Repare que o módulo educado alterou as *duas* tabelas na **mesma transação**, cada uma pelas mãos do dono. É o melhor dos dois mundos, e só existe porque o banco é um.

## Situação-problema: o cupom que só vale para os 100 primeiros

> **A cena.** `FEIRA10` vale para 100 usos. O módulo de pedidos lê a contagem, vê 99 e aplica o desconto. O módulo de assinaturas faz a mesma coisa em outro ponto do código. Resultado: 108 usos.

**O que acontece.** Há dois problemas sobrepostos. O primeiro é a corrida do capítulo 10. O segundo é de *arquitetura*: a regra "no máximo 100" está escrita em dois lugares, e corrigir um deles não corrige o outro.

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

Quem chama passa a **transação já aberta**. Assim, se a criação do pedido falhar, o uso do cupom é desfeito junto. Essa é uma vantagem concreta do monólito, e no capítulo 47 veremos quanto custa ficar sem ela.

**O que custa.** Durante uma campanha, todos os pedidos passam a disputar a *mesma linha* do cupom, e cada um a segura até o `COMMIT`. Consuma o cupom por último na transação, para segurar a trava pelo menor tempo. O capítulo 28 mostra como calcular esse limite.

## Situação-problema: transformar a lama em módulos, sem parar

> **A cena.** O sistema já é uma bola de lama de 80 mil linhas. "Vamos passar três meses reorganizando." No segundo mês, a Ana pede o Pix, e os dois trabalhos colidem.

**A teoria.** Reorganizar tudo de uma vez exige parar o resto, e o resto não para. O que funciona é melhorar **por onde já se está passando**, e impedir que o que foi arrumado se desarrume.

**A solução:**

1. **Desenhe** as setas de hoje, com o programa do capítulo 15. Sem julgar.
2. **Escolha um módulo na ponta**, com poucas entradas. `pagamentos` é melhor candidato que `pedidos`.
3. **Crie a porta** e encaminhe para o código antigo. Nada mudou por dentro.
4. **Passe os usuários para a porta**, um por vez. Cada passo é publicável.
5. **Feche.** Ligue o teste, com uma *lista de exceções* do que ainda falta. A regra é uma só: **a lista nunca cresce**.
6. Repita com o próximo.

**O que custa.** Meses com arquitetura mista, o que incomoda. Em troca, as entregas continuam, e dá para parar em qualquer passo com ganho.

## Por que se dar ao trabalho?

Primeiro, porque torna o sistema mais fácil de entender hoje. Segundo, porque preserva a opção de amanhã: se um dia `pagamentos` precisar virar um programa separado, a costura já existe. *Fundamentals* recomenda justamente isso: ter no banco a mesma separação dos componentes facilita migrar depois, se for preciso.

O inverso também vale. **Dividir uma bola de lama em vários programas produz uma bola de lama distribuída**, com todos os problemas de antes mais os da rede.

```text
Decisão:  monólito modular, dividido por domínio, com um banco relacional.
Porquê:   equipe pequena; regras mudam por assunto; estoque e pedido
          precisam de transação.
Custo:    implantação, falha e escala continuam em bloco; as fronteiras
          exigem disciplina e um teste que as vigie.
```

## Como testar

Módulos dão um bom tamanho de teste: **pela porta**. Chame `pedidos.aplicar_desconto` e confira com `pedidos.buscar_resumo`, sem olhar as tabelas. Assim o módulo pode ser reorganizado por dentro sem quebrar um só teste. Se um teste precisa escrever direto na tabela de outro módulo para se preparar, a porta está incompleta.

Some a isso a verificação de fronteiras, que é também um teste: ela falha quando a *estrutura* é violada, mesmo que o resultado esteja certo.

## Resumo

- Dividir por domínio mantém a maioria das mudanças em um lugar.
- Um módulo por contexto, ajustado pelo que muda junto e pelo que precisa valer junto. Comece com poucos.
- Três regras: porta estreita, dono por tabela, nenhum ciclo.
- Entre módulos, peça ao dono em lote; junção direta é exceção.
- Ciclo se quebra passando o dado, subindo a coordenação, extraindo ou juntando.
- Parede sem vigia cai. Use teste de importações e restrição no banco.
- Toda invariante tem um único módulo dono.
- Lama se arruma aos poucos, com uma lista de exceções que só encolhe.

## Para praticar

1. `entregas` precisa do endereço do cliente e faz `SELECT endereco FROM clientes`. O que fazer?
2. Uma pessoa propõe os módulos `validacao`, `calculos` e `integracoes`. O que há de errado?
3. A tela "resumo do produtor" mostra vendas, repasses e avaliações, de três módulos. Onde ela mora?

<details>
<summary>Respostas comentadas</summary>

1. Pedir ao módulo dono: `clientes.buscar_endereco(id)`. Ou, melhor, receber o endereço junto com o pedido, já que a entrega deve ir para o endereço informado na compra, mesmo que o cadastro mude depois. É um fato histórico, como o preço no capítulo 7.
2. São tipos técnicos, não assuntos. O Pix tem validação, cálculo e integração, e mexeria nos três. É a divisão por camada com outros nomes.
3. Em um módulo próprio, `painel`, que usa as três portas e de quem ninguém depende. Pô-la em `pedidos` criaria setas novas e, provavelmente, um ciclo.

</details>

## O problema que fica

Os módulos têm fronteiras. Dentro deles, porém, a bagunça continua possível: em `pagamentos`, a mesma escada de `if forma == "pix"` se repete em quatro funções, e a Ana acabou de pedir uma forma nova. As fronteiras dizem *onde* cada regra mora. Como escrever o que está lá dentro para que mudar seja fácil?

**Fontes:** *Fundamentals*, caps. 3, 8, 9, 10 e 18; *The Hard Parts*, caps. 2 a 5. O vigia no banco, as saídas para ciclos e o roteiro de arrumação são complemento.

---
[← 16. Modelagem de domínio](16-modelagem-de-dominio.md) · [Sumário](SUMARIO.md) · Próximo: [18. Princípios de design →](18-principios-de-design.md)
