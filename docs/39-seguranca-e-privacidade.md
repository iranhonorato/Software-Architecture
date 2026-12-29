# 39. Segurança e privacidade por desenho

> **Vem dos capítulos 5, 6, 7 e 9:** não confiar no cliente, autenticar e autorizar, injeção de SQL e menor privilégio. **Do capítulo 21:** proxy de proteção. **Do capítulo 38:** registros e resposta a incidentes.
> **Ao final você saberá:** pensar como quem ataca, guardar senhas e segredos, verificar permissões no lugar certo, coletar menos dados pessoais e decidir o que proteger primeiro.

## Segurança não se acrescenta no fim

Já encontramos o tema várias vezes, porque ele atravessa tudo:

| Onde | O que vimos | Princípio |
|---|---|---|
| Capítulo 5 | Preço enviado pelo navegador; XSS | Não confie na entrada |
| Capítulo 6 | Estar logado não dá direito ao pedido 512 | Autenticar não é autorizar |
| Capítulo 7 | SQL montado com texto colado | Dado não vira código |
| Capítulo 9 | A aplicação que podia apagar tabelas | Menor privilégio |
| Capítulo 21 | Memória por fora da autorização | A ordem das proteções importa |
| Capítulo 32 | Invasão que apaga também as cópias | Cópia de segurança fora do alcance |

Falta juntar as peças em um *método*, e este é o momento. Dentro de um programa, uma chamada entre módulos é confiável. Quando o sistema se dividir, cada chamada atravessará a rede, e cada porta nova precisará de proteção.

## Pensar como quem ataca

**Modelar ameaças** é uma conversa de uma hora, com um desenho na mesa (o de contêineres do capítulo 27) e quatro perguntas:

1. O que estamos construindo?
2. O que pode dar errado?
3. O que faremos a respeito?
4. Ficou bom o bastante?

Marque no desenho cada **fronteira de confiança**: todo ponto em que o dado passa de um lugar menos confiável para um mais confiável. É ali que se valida. Para a segunda pergunta, a lista **STRIDE** ajuda a não esquecer nada:

| Ameaça | Na Feirinha | Defesa típica |
|---|---|---|
| **S** – fingir ser outro | Entrar na conta do Beto com senha vazada | Autenticação forte |
| **T** – adulterar | Trocar o valor de uma cobrança no caminho | Assinatura, HTTPS |
| **R** – negar o que fez | "Nunca alterei esse preço" | Registro de auditoria |
| **I** – vazar informação | Ver pedidos trocando o número no endereço | Autorização, criptografia |
| **D** – derrubar o serviço | Milhares de buscas por segundo | Limites, cache |
| **E** – ganhar poder | Produtor que vira administrador | Verificar no servidor, menor privilégio |

Classifique por *impacto × facilidade* e trate primeiro o que é grave e fácil. Não existe sistema seguro em absoluto: existe risco conhecido e aceito, ou não. Registre o que foi aceito em um ADR.

### Defesa em profundidade

Nenhuma barreira é perfeita, e por isso se usam várias, *independentes*. Se a injeção passar pela validação, o parâmetro a neutraliza. Se passar pelo parâmetro, o usuário do banco não pode apagar tabelas. Se apagar, há a cópia. É a tolerância a falhas do capítulo 28 aplicada a gente mal-intencionada.

## Quem é você: autenticação

**Senhas nunca são guardadas.** Nem criptografadas, porque o que se criptografa se decifra. Guarda-se um **resumo** lento e com **sal**, um valor sorteado para cada conta:

```python
import hashlib
import hmac
import os


def guardar(senha):
    sal = os.urandom(16)
    return sal, hashlib.scrypt(senha.encode(), salt=sal, n=2**14, r=8, p=1)


def conferir(senha, sal, resumo):
    tentativa = hashlib.scrypt(senha.encode(), salt=sal, n=2**14, r=8, p=1)
    return hmac.compare_digest(tentativa, resumo)  # demora igual, acerte ou erre


beto, carla = guardar("queijo123"), guardar("queijo123")
print("mesma senha, resumos iguais?", beto[1] == carla[1])
print("senha certa: ", conferir("queijo123", *beto))
print("senha errada:", conferir("queijo124", *beto))
```

Saída:

```text
mesma senha, resumos iguais? False
senha certa:  True
senha errada: False
```

- **Lento** de propósito: quem roubar a tabela consegue testar poucas senhas por segundo.
- **Com sal**: duas senhas iguais têm resumos diferentes, e tabelas prontas não servem.

Na vida real, use uma biblioteca mantida para isso, ou um serviço de identidade. Autenticação é um assunto *genérico* (capítulo 16) e perigoso de reinventar. Some a ela um **segundo fator** para quem tem poder, limite de tentativas e a mesma mensagem para "usuário não existe" e "senha errada".

Depois de entrar, o cliente recebe uma prova para as próximas requisições:

| | Sessão no servidor | Ficha assinada (como JWT) |
|---|---|---|
| O que o cliente guarda | Um código sorteado | Os dados e uma assinatura |
| A cada requisição | Consulta o armazenamento | Só confere a assinatura |
| Cancelar antes do prazo | Apagar a sessão | Difícil: vale até vencer |
| Boa para | Sites e o monólito | Vários programas que não compartilham banco |

Assinada **não é secreta**: qualquer um lê o conteúdo. Dê prazo curto e nunca ponha ali o que não poderia estar na tela.

## O que você pode: autorização

Há duas perguntas, e o esquecimento mais comum é a segunda:

1. **Papel:** produtores podem alterar preços?
2. **Posse:** este produtor pode alterar *este* preço?

```py
def alterar_preco(quem, produto_id, centavos):
    exigir(quem.papel == "produtor")                       # papel
    r = banco.execute(
        "UPDATE produtos SET preco_centavos = ? WHERE id = ? AND produtor_id = ?",
        (centavos, produto_id, quem.id),                   # posse, dentro do comando
    )
    if r.rowcount == 0:
        raise NaoEncontrado()                              # e não "proibido"
```

Pôr a posse *dentro* do `WHERE` evita que alguém esqueça o `if`. E responder "não encontrado" evita confirmar que o produto existe.

**Negue por padrão.** Uma rota nova sem regra declarada deve ser recusada, não liberada. O esquecimento vira um defeito visível, e não um vazamento silencioso.

## Segredos

Senha do banco, chave da operadora, chave de assinatura. Regras:

- **Nunca no código**, nem em um repositório "privado". O histórico guarda para sempre.
- Entregues ao programa na partida, por um **cofre de segredos** ou pelo ambiente de execução.
- **Um por programa e por finalidade.** Se vazar, sabe-se de onde, e troca-se um só.
- **Trocáveis sem parar o sistema.** Aceite a chave nova *e* a antiga por um período. São os passos compatíveis do capítulo 7.

E a criptografia, onde entra? **Em trânsito**, sempre: HTTPS para fora e também entre servidores. **Em repouso**, nos discos e nas cópias, contra o roubo do disco. Ela não protege contra quem entrou pela aplicação, porque para a aplicação o dado chega decifrado.

## Privacidade: o dado que você não tem não vaza

Segurança protege dados de quem não deveria vê-los. **Privacidade** pergunta se *nós* deveríamos tê-los. No Brasil, a **LGPD** (Lei nº 13.709, de 2018) exige finalidade definida, coleta do necessário e respeito a direitos como acesso, correção e eliminação. O texto a seguir é orientação de projeto, não jurídica.

Traduzido em arquitetura:

| Princípio | Pergunta | Na Feirinha |
|---|---|---|
| **Finalidade** | Para que coletamos isto? | O CPF vai na nota; não serve para sorteio |
| **Necessidade** | Dá para não coletar? | A data de nascimento para "pontos em dobro" precisa só de dia e mês |
| **Retenção** | Até quando? | Endereço de entrega: apagado do cadastro quando a conta é encerrada |
| **Acesso** | Quem precisa ver? | O entregador vê o endereço *hoje*, não o histórico |
| **Eliminação** | Sabemos onde está tudo? | Banco, cópias, armazém, registros, planilhas |

A última linha é a que derruba projetos. Não se elimina o que não se sabe onde está. Mantenha um **inventário** de onde vive cada dado pessoal, e note que cada cópia (cache, réplica, armazém) entra na lista.

Eliminar também não é sempre apagar a linha: a venda precisa ficar por razões fiscais. Troque os dados pessoais por um código sem volta e preserve o fato.

E o **cartão**: a melhor decisão é *não tocá-lo*. O número vai do navegador direto à operadora, que devolve uma **ficha** (*token*) que só serve para a Feirinha. O que não passa por aqui não pode vazar daqui.

## Situação-problema: a senha no lugar errado

> **A cena.** Um parceiro relata que achou, em uma mensagem de erro que recebemos e encaminhamos a ele, o e-mail e parte do cartão de um cliente. Investigando, a equipe acha 14 meses de registros com dados pessoais. E, no histórico do código, a senha do banco de produção, de quando "era só para testar".

**O que acontece.** Ninguém invadiu nada. Os dados saíram pela porta dos fundos: mensagens de erro, registros, histórico. São lugares com *muitos* leitores e *nenhum* controle.

**A teoria.** Dado sensível se espalha por caminhos de apoio, que ninguém considera parte do sistema. A proteção precisa estar **no ponto por onde todos passam**, e não na memória de quem escreve cada linha de log.

**A solução**, primeiro a urgência:

1. **Trocar a senha agora.** Apagá-la do código não adianta: considere-a pública desde o dia em que entrou.
2. **Verificar o uso indevido** nos registros de acesso do banco.
3. **Avaliar a comunicação** aos titulares e à autoridade, com apoio jurídico. Há prazos.

E depois a prevenção, com um filtro único na saída:

```python
import re

FILTROS = [
    (re.compile(r"\b(?:\d[ -]?){12}(\d{4})\b"), r"[cartão final \1]"),
    (re.compile(r"\b[\w.+-]+@[\w-]+\.[\w.]+\b"), "[e-mail]"),
    (re.compile(r"\b\d{3}\.\d{3}\.\d{3}-\d{2}\b"), "[cpf]"),
    (re.compile(r"(?i)(senha|token|chave)=\S+"), r"\1=[oculto]"),
]


def limpar(texto):
    for padrao, troca in FILTROS:
        texto = padrao.sub(troca, texto)
    return texto


for linha in (
    "recusado: 4111 1111 1111 1234 de beto@exemplo.com",
    "nota emitida para 123.456.789-09, pedido 512",
    "conectando com senha=queijo123 em banco:5432",
):
    print(limpar(linha))
```

Saída:

```text
recusado: [cartão final 1234] de [e-mail]
nota emitida para [cpf], pedido 512
conectando com senha=[oculto] em banco:5432
```

O pedido 512 e a porta 5432 ficaram: o registro continua útil. O filtro é a **última** rede, e deixa passar formatos que não conhece. A primeira é registrar identificadores em vez de dados: `cliente 87`, não o e-mail.

Complete com uma verificação automática que recusa código contendo segredos, antes que entrem no histórico.

**O que custa.** Investigar casos fica um pouco mais difícil sem os dados à vista. É uma troca que vale: quem investiga pode consultar o banco, com permissão *e* registro de acesso.

## O elo de fora

Boa parte do código que roda não foi escrita por vocês. Mantenha a lista das dependências, atualize-as com regularidade e receba avisos de falhas conhecidas. O mesmo para parceiros: cada um com sua credencial, com o mínimo de permissões e com como desligá-la em um minuto.

```text
Decisão:  negar por padrão; posse verificada no comando; senhas com
          resumo lento; cartão nunca passa por nós; filtro único de logs.
Porquê:   vazar dados de clientes é o erro mais caro que podemos cometer,
          e o esquecimento é a causa mais provável.
Custo:    toda rota nova exige declarar a regra; investigar fica mais lento.
```

## Resumo

- Segurança atravessa o projeto. Marque as fronteiras de confiança no desenho.
- Pergunte o que pode dar errado, com STRIDE, e trate primeiro o grave e fácil.
- Várias barreiras independentes, porque cada uma falha.
- Senha: resumo lento com sal, e de preferência por uma solução pronta.
- Autorização tem papel *e* posse. Negue por padrão.
- Segredo fora do código, um por uso, trocável sem parar.
- Colete menos, guarde por menos tempo, saiba onde está.
- Vazamentos saem pelos fundos: erros, registros, histórico, cópias.

## Para praticar

1. O endereço `/recibos/10234.pdf` mostra o recibo sem pedir login, "mas ninguém sabe o número". E se trocássemos por um código sorteado de 128 bits?
2. A Ana quer guardar o CPF de todos "porque pode ser útil para o marketing". O que você responde?
3. Um serviço interno aceita qualquer chamada, "porque está na rede privada". Qual é o risco?

<details>
<summary>Respostas comentadas</summary>

1. Números seguidos se percorrem em minutos. O código sorteado impede adivinhar, mas o endereço ainda pode ser encaminhado, ficar no histórico e nos registros. Serve como complemento, com prazo de validade. A proteção é verificar a posse.
2. Que não há finalidade, e o dado vira só risco: mais a proteger e mais a explicar se vazar. Colete quando a nota exigir, para isso.
3. Basta uma peça comprometida, ou um erro de configuração, para tudo ficar aberto. Rede privada é *uma* barreira. Cada chamada deve dizer quem a faz e ser autorizada, ideia conhecida como *confiança zero*.

</details>

## O problema que fica

Descobrimos na investigação que parceiros já se ligam à Feirinha: restaurantes, um aplicativo de receitas, a contabilidade. Cada um de um jeito, um deles lendo tabelas direto. Falta uma porta oficial, com regras claras do que se oferece e do que se promete manter.

**Fontes:** complemento, de conhecimento geral da área. STRIDE foi criado na Microsoft por Loren Kohnfelder e Praerit Garg; as quatro perguntas são de Adam Shostack. Segurança como característica de arquitetura: *Fundamentals*, cap. 4. Para a LGPD, consulte o texto da lei e orientação jurídica.

---
[← 38. Operação em produção](38-operacao-em-producao.md) · [Sumário](SUMARIO.md) · Próximo: [40. APIs e integração →](40-apis-e-integracao.md)
