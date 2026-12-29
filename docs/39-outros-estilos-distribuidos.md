# 39. Outros estilos distribuídos: serviços, SOA, espaço e funções

> **Vem do capítulo 35:** o espectro do monólito aos microsserviços. **Dos capítulos 26 a 29:** cache, réplicas e colisões entre cópias. **Dos capítulos 33 a 38:** o preço da rede, dos dados separados e dos eventos.
> **Ao final você saberá:** o que caracteriza cada um dos estilos distribuídos mais citados, de que dor cada um nasceu, o que cobra e qual sinal indica que não é para você.

Um jeito honesto de ler este capítulo: para cada estilo, procure primeiro **o que ele sacrifica**.

## Baseada em serviços

O meio-termo que o capítulo 35 apresentou: de 4 a 12 serviços grandes, cada um um domínio inteiro, em geral sobre um **banco compartilhado**.

```text
      [ interface do usuário ]
        |        |         |
   [Pedidos] [Catálogo] [Repasses]     cada um é um pequeno monólito modular
        └────────┼─────────┘
              [banco]
```

- **Ganha:** implantação separada, com transações ACID dentro de cada serviço e junções ainda possíveis.
- **Sacrifica:** independência dos dados. Mudar uma tabela pode exigir coordenar vários serviços.
- **Cuidado:** um pacote comum com todas as tabelas obriga todos a republicar a cada mudança. Divida-o por domínio, com dono, como no capítulo 14.
- **Não é para você se:** as partes precisam de bancos ou garantias muito diferentes.

É a primeira parada natural depois do monólito modular e, muitas vezes, a última.

## Microsserviços

O termo se popularizou com um artigo de James Lewis e Martin Fowler, de 2014. "Micro" é a parte menos útil do nome: não se trata de tamanho, e sim de **independência**. O que caracteriza o estilo:

- cada serviço é um **contexto delimitado** (capítulo 35), com seus próprios dados;
- cada equipe publica o seu **sem combinar com as outras**;
- a comunicação é simples; a inteligência fica nas pontas, e não no meio;
- cada um falha, escala e escolhe tecnologia por conta própria.

O segundo item é o teste. Se publicar o serviço A exige avisar a equipe de B, você tem os custos sem o benefício.

### Repetir ou compartilhar?

Aqui um hábito se inverte. Dentro de um programa, código repetido é defeito (capítulo 15). Entre microsserviços, código **compartilhado** é acoplamento: mudar a biblioteca comum obriga trinta serviços a atualizar.

| O que é | Faça |
|---|---|
| Técnico e estável (log, prazos, segurança) | Biblioteca com versões, ou *sidecar* (capítulo 35) |
| Regra de negócio usada por muitos | Um serviço dono, que os outros consultam ou ouvem |
| Parecido, mas de assuntos diferentes | Repita. São conhecimentos distintos |

### A conta que chega

- 30 serviços: 30 publicações, 30 painéis, 30 conjuntos de alarmes, alguém de plantão.
- Testar o todo exige ambiente ou contratos bem verificados.
- Mover uma fronteira errada vira projeto de meses.
- Tudo o que os capítulos 33 a 38 ensinaram deixa de ser opcional.

**Não é para você se:** há menos equipes que serviços, ou se as fronteiras ainda mudam.

## SOA: o antepassado

No início dos anos 2000, grandes empresas tinham dezenas de sistemas que não se falavam. A **arquitetura orientada a serviços** (SOA) propôs quebrá-los em serviços *reutilizáveis*, em camadas, ligados por um barramento central que traduzia, roteava e orquestrava: o **ESB** (*enterprise service bus*).

```text
 [Processos de negócio]
          |
 ═══════ barramento central (rotas, traduções, regras) ═══════
    |            |             |             |
 [Cliente]   [Produto]     [Endereço]    [Impressão]
```

A promessa era o **reúso**: um só serviço de Cliente para a empresa toda. O resultado foi uma lição cara:

- **Reúso é acoplamento.** O serviço de Cliente atendia a todos, e por isso qualquer mudança dependia de todos.
- **Divisão técnica.** Um campo novo atravessava processo, serviço, barramento e tabela, cada um com sua equipe. É o defeito das camadas, agora com rede.
- **O meio ficou esperto demais.** As regras foram parar no barramento, que ninguém dominava.

Quase tudo em microsserviços é resposta a isso: domínio em vez de técnica, repetição em vez de reúso, pontas inteligentes em vez de meio inteligente. A ideia sobrevive, com proveito, na **integração** de sistemas antigos que não se pode alterar.

## Baseada em espaço

**A dor.** No pico, o banco central é o gargalo, e as escritas não esperam.

**A ideia.** Tirar o banco do caminho da requisição. Cada **unidade de processamento** tem o código *e* os dados na memória. As unidades se mantêm iguais trocando atualizações entre si, e o banco recebe as mudanças **depois**, por uma fila:

```text
            [balanceador]
            /     |     \
   [unidade 1] [unidade 2] [unidade 3]     código + dados em memória
         └── replicam entre si ──┘
                    |
                [ fila ] ──> [gravador] ──> [banco]
```

- **Ganha:** elasticidade extrema. Pico? Mais unidades. Elas nem consultam o banco.
- **Sacrifica:** consistência. Duas unidades podem alterar o mesmo dado antes de se avisarem. É a **colisão**, o conflito de dois principais do capítulo 27, agora como modo normal de operação.

*Fundamentals* traz uma fórmula para estimá-la: `unidades × (escritas² ÷ linhas) × atraso da cópia`. Aplicada à venda do Festival:

```python
def colisoes_por_segundo(unidades, escritas_por_segundo, linhas, atraso_segundos):
    return unidades * escritas_por_segundo**2 / linhas * atraso_segundos


casos = {
    "procura espalhada (50 mil assentos)": 50_000,
    "todos querem a frente (500 assentos)": 500,
}
for nome, linhas in casos.items():
    taxa = colisoes_por_segundo(6, 170, linhas, 0.1)
    print(f"{nome}: {taxa:.2f} por segundo, {taxa * 60:.0f} por minuto")
```

Saída:

```text
procura espalhada (50 mil assentos): 0.35 por segundo, 21 por minuto
todos querem a frente (500 assentos): 34.68 por segundo, 2081 por minuto
```

A fórmula supõe escritas espalhadas por igual, e a segunda linha mostra por que isso importa: com a procura concentrada, são *cem vezes* mais colisões. Vinte e uma por minuto já seria ruim para lugares marcados; duas mil é impensável.

**Serve para:** cestas, sessões, lances, placares, posição de entregadores. **Não é para você se:** a regra é "nunca vender duas vezes". Para a Feirinha, a boa mistura é o *mapa* em memória e a *reserva* no banco, como no capítulo 30.

## Funções sob demanda (*serverless*)

**A dor.** Pagar e cuidar de servidores que passam a maior parte do tempo parados.

**A ideia.** Você entrega uma função; o provedor a executa quando há um evento, cria quantas cópias precisar e cobra **pelo uso**. Há servidores, claro. Só não são seus.

- **Ganha:** nada a manter, custo zero quando parado, elasticidade automática.
- **Sacrifica:** controle. Tempo de execução limitado, **partida a frio** (a primeira chamada depois de um período parado demora mais), nenhuma memória entre chamadas, dependência do fornecedor.

**Serve para:** reduzir fotos, tarefas agendadas, avisos recebidos de parceiros, tráfego raro ou imprevisível. **Não é para você se:** a carga é alta e constante (aí o servidor próprio costuma sair mais barato) ou se cada milissegundo conta.

## Situação-problema: a elasticidade que derrubou o banco

> **A cena.** A consulta de ingressos foi movida para funções sob demanda. "Escala sozinha!" Às 10h do Festival, o provedor cria 2.000 cópias em um minuto. O banco aceita 500 conexões. Cai a consulta e, junto, *tudo* o que usa o mesmo banco.

**O que acontece.** Um servidor comum atende muitas requisições com um conjunto de 20 conexões reaproveitadas (capítulo 27). Cada cópia de função atende uma por vez e abre *a sua*:

```python
import math


def conexoes(requisicoes_simultaneas, por_processo, conexoes_por_processo):
    return math.ceil(requisicoes_simultaneas / por_processo) * conexoes_por_processo


LIMITE = 500
for simultaneas in (100, 2000):
    servidores = conexoes(simultaneas, por_processo=200, conexoes_por_processo=20)
    funcoes = conexoes(simultaneas, por_processo=1, conexoes_por_processo=1)
    for nome, total in (("servidores", servidores), ("funções", funcoes)):
        print(f"{simultaneas:>4} simultâneas, {nome:<10}: {total:>4} conexões",
              "" if total <= LIMITE else "<- o banco recusa")
```

Saída:

```text
 100 simultâneas, servidores:   20 conexões
 100 simultâneas, funções   :  100 conexões
2000 simultâneas, servidores:  200 conexões
2000 simultâneas, funções   : 2000 conexões <- o banco recusa
```

**A teoria.** Uma parte elástica na frente de uma parte rígida não absorve o pico: **transmite-o**, e mais depressa. A fila de espera, que antes se formava nos servidores, passou a se formar no banco, onde dói em todos. O exercício dos 30 servidores, no capítulo 25, era a versão pequena deste caso.

**A solução**, combinando peças conhecidas:

1. **Teto** de cópias simultâneas para a função. Recusar cedo é melhor que derrubar todos.
2. **Intermediário de conexões** entre as funções e o banco, que multiplexa muitas em poucas.
3. **Cache** na frente: o mapa muda a cada segundo ou dois, não a cada consulta.
4. **Fila**, quando a resposta pode esperar.
5. **Separar o banco** da parte elástica do banco da venda. É o anteparo de novo.

**O que custa.** Com o teto, a elasticidade "infinita" ganha um limite, escolhido por você. Ele sempre existiu. Antes, era o banco que o escolhia.

## Lado a lado

| Estilo | Nasceu da dor de | Ganha | Sacrifica |
|---|---|---|---|
| Baseada em serviços | Publicar em bloco | Implantação separada, com ACID | Independência dos dados |
| Microsserviços | Muitas equipes no mesmo lugar | Autonomia | Simplicidade, transações |
| Orientada a eventos | Avisar muitos, absorver picos | Desacoplamento, escala | Clareza do fluxo |
| SOA | Integrar sistemas que não se falam | Integração | Agilidade |
| Baseada em espaço | Banco como gargalo no pico | Elasticidade | Consistência |
| Funções sob demanda | Servidores ociosos | Operação mínima | Controle, latência previsível |

## Resumo

- Baseada em serviços: poucos, grandes, com banco comum. Subestimada.
- Microsserviços são sobre independência, não tamanho. O teste é publicar sem combinar.
- SOA ensinou que reúso é acoplamento, e que o meio não deve ter regras.
- Baseada em espaço tira o banco do caminho e aceita colisões. Faça a conta antes.
- Funções eliminam servidores, não limites. O pico vai parar na peça mais rígida.
- Todo estilo nasceu de uma dor específica. Sem ela, sobra só o preço.

## Para praticar

1. Uma empresa tem 8 serviços, um banco só, e todos se chamam em cadeia para montar a página inicial. Alguém diz: "é porque ainda não temos microsserviços de verdade". Concorda?
2. O extrato mensal de repasses roda uma vez por mês, por 20 minutos, para 5.000 produtores. Que estilo combina?

<details>
<summary>Respostas comentadas</summary>

1. Não. O problema é a cadeia: um lento atrasa todos, e as disponibilidades se multiplicam (capítulo 24). Separar os bancos acrescentaria novos problemas sem tocar neste. Comece pela tela: um BFF que chame em paralelo, com cache, ou uma cópia pronta para leitura.
2. Funções sob demanda, uma por produtor, com um teto de simultâneas para não afogar o banco. São 20 minutos por mês, e um servidor ficaria parado no resto. O papel `tarefas` do monólito (capítulo 32) também resolve sem nenhuma peça nova; se ele já existe, é a melhor escolha.

</details>

## O problema que fica

São agora uma dúzia de estilos, cada um com ganhos e sacrifícios. A Ana pergunta com razão: "e o nosso, qual é?" E uma pessoa da equipe responde com o nome de uma empresa famosa.

**Fontes:** *Fundamentals*, caps. 13 (baseada em serviços), 15 (baseada em espaço e a fórmula de colisão), 16 (SOA) e 17 (microsserviços); *The Hard Parts*, cap. 8 (reúso). Funções sob demanda são complemento. Os números de conexões são ilustrativos.

---
[← 38. Arquitetura orientada a eventos](38-arquitetura-orientada-a-eventos.md) · [Sumário](SUMARIO.md) · Próximo: [40. Escolhendo um estilo →](40-escolhendo-um-estilo.md)
