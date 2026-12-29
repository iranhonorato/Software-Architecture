# 38. Operação em produção: enxergar, publicar e responder

> **Vem do capítulo 28:** métricas, logs, rastros, SLO e percentis. **Dos capítulos 30 e 37:** implantação gradual, papéis e chaves de lançamento. **Do capítulo 32:** RPO, RTO e a volta planejada.
> **Ao final você saberá:** reconstruir o caminho de uma requisição, usar um orçamento de erros para decidir o ritmo, criar alarmes que merecem acordar alguém, escolher como publicar e voltar atrás, e conduzir um incidente.

## O sistema só existe quando roda

Até aqui, projetamos. Em produção, as perguntas mudam: *está funcionando agora? desde quando não está? o que mudou? como desfaço?* Se a arquitetura não ajuda a responder, está incompleta.

Isso vale para o monólito e fica **indispensável** quando houver vários programas. Por isso o tema vem antes: quem não consegue operar um sistema não deve ter dez.

## Observabilidade: perguntas que você não previu

**Monitorar** é vigiar o que já se sabe que pode falhar. **Observabilidade** é a capacidade de responder a perguntas *novas* sobre o sistema sem publicar código para isso. "Por que só os pedidos da Feira do Lago, feitos pelo celular, estão lentos?"

Os três sinais do capítulo 28 se completam:

| Sinal | Responde | Limite |
|---|---|---|
| **Métrica** | Quanto? Desde quando? | Não diz *quem* nem por quê |
| **Log** | O que houve neste caso? | Muitos dados, difícil de somar |
| **Rastro** | Por onde passou e onde demorou? | Costuma guardar só uma amostra |

O caminho típico: a métrica *avisa*, o rastro *localiza*, o log *explica*.

### Logs que se podem perguntar

`"erro ao processar"` não ajuda ninguém. Um log útil é **estruturado** (campos, e não frases) e carrega um **identificador de correlação**: um código criado na entrada da requisição e repetido em tudo o que ela provoca, inclusive nas tarefas do capítulo 37.

```python
import json

LINHAS = """
{"ms": 0,    "id": "r-81", "papel": "site",    "evento": "POST /pedidos", "feira": "lago"}
{"ms": 3,    "id": "r-82", "papel": "site",    "evento": "GET /produtos"}
{"ms": 12,   "id": "r-81", "papel": "site",    "evento": "estoque reservado"}
{"ms": 15,   "id": "r-82", "papel": "site",    "evento": "resposta 200"}
{"ms": 1930, "id": "r-81", "papel": "site",    "evento": "taxa da feira calculada"}
{"ms": 1941, "id": "r-81", "papel": "site",    "evento": "resposta 201"}
{"ms": 2300, "id": "r-81", "papel": "tarefas", "evento": "e-mail enviado"}
"""

registros = [json.loads(linha) for linha in LINHAS.strip().splitlines()]


def historia(id):
    anterior = None
    for r in (r for r in registros if r["id"] == id):
        espera = 0 if anterior is None else r["ms"] - anterior
        marca = "  <-- aqui" if espera > 1000 else ""
        print(f"+{espera:>5} ms  {r['papel']:<8} {r['evento']}{marca}")
        anterior = r["ms"]


historia("r-81")
```

Saída:

```text
+    0 ms  site     POST /pedidos
+   12 ms  site     estoque reservado
+ 1918 ms  site     taxa da feira calculada  <-- aqui
+   11 ms  site     resposta 201
+  359 ms  tarefas  e-mail enviado
```

Sete linhas misturadas viraram uma história, atravessando dois papéis. E o culpado aparece sozinho: a regra própria da Feira do Lago.

Três cuidados: **nunca** registre senhas, cartões ou dados pessoais (capítulo 39); defina por quanto tempo guardar, porque registro custa (capítulo 29); e registre o que o sistema *decidiu*, não cada linha por onde passou.

## O orçamento de erros

O SLO do capítulo 28 pode virar uma ferramenta de decisão. Se o objetivo é 99,9%, então 0,1% de falha está *autorizado*. Isso é um **orçamento de erros**, e pode ser gasto:

```python
SLO = 0.999
REQUISICOES_NO_MES = 4_000_000 * 30
ORCAMENTO = round(REQUISICOES_NO_MES * (1 - SLO))


def situacao(dia, falhas):
    gasto = falhas / ORCAMENTO
    ritmo = gasto / (dia / 30)  # 1,0 = no ritmo de terminar exatamente no fim do mês
    if gasto >= 1:
        acao = "pare de lançar; só correções"
    elif ritmo > 2:
        acao = "investigue agora"
    else:
        acao = "siga lançando"
    print(f"dia {dia:>2}: {gasto:>4.0%} do orçamento, ritmo {ritmo:.1f}x -> {acao}")


print(f"orçamento do mês: {ORCAMENTO:,} falhas".replace(",", "."))
situacao(dia=10, falhas=20_000)
situacao(dia=12, falhas=110_000)
situacao(dia=20, falhas=125_000)
```

Saída:

```text
orçamento do mês: 120.000 falhas
dia 10:  17% do orçamento, ritmo 0.5x -> siga lançando
dia 12:  92% do orçamento, ritmo 2.3x -> investigue agora
dia 20: 104% do orçamento, ritmo 1.6x -> pare de lançar; só correções
```

O orçamento encerra uma briga antiga. Quem quer lançar e quem quer estabilidade param de discutir opinião e olham o mesmo número. Sobrou? Arrisque mais. Acabou? Conserte. E se *sempre* sobra tudo, talvez o objetivo esteja frouxo ou a equipe, cautelosa demais.

## Alarmes que merecem acordar alguém

Um alarme é um pedido para que uma pessoa *aja agora*. Se ninguém precisa agir, é relatório.

- **Alerte sobre sintomas, não causas.** "Pedidos por minuto caíram pela metade" importa sempre. "Processador em 85%" pode ser um sábado saudável.
- **Todo alarme aponta para um roteiro** (*runbook*): o que verificar, o que é seguro fazer, a quem chamar.
- **Dois níveis bastam.** Urgente toca o telefone. O resto espera a manhã.
- **Alarme ignorado três vezes** deve ser consertado ou apagado.

A última regra parece perigosa e é o contrário. Quem recebe 80 avisos por dia não lê nenhum, e o que importa chega entre eles. É a **fadiga de alarmes**.

## Publicar com rede de segurança

| Forma | Como | Volta | Custo |
|---|---|---|---|
| **Parar e trocar** | Desliga, atualiza, liga | Repetir ao contrário | Site fora do ar |
| **Gradual** (capítulo 30) | Um servidor por vez | Gradual também: minutos | Duas versões convivem |
| **Azul e verde** | Dois ambientes completos; troca-se o tráfego de uma vez | Instantânea | O dobro de máquinas, por um tempo |
| **Canário** | 1% do tráfego primeiro; compara-se com o resto | Rápida, e poucos afetados | Exige boas métricas e volume |
| **Chave de lançamento** (capítulo 37) | O código já está lá, desligado | Instantânea | Um `if` a remover |

O nome *canário* vem das minas de carvão, onde o pássaro acusava o gás antes das pessoas. Ele só funciona se alguém **compara**: taxa de erros e p95 da versão nova contra a antiga, *no mesmo período*.

### Voltar ou avançar?

Quando a versão nova falha, há dois caminhos: **voltar** à anterior (*rollback*) ou publicar uma correção (*roll forward*). A regra de bolso é **volte primeiro, entenda depois**. Corrigir com pressa, de madrugada, costuma acrescentar um segundo defeito.

Só dá para voltar se foi planejado. O código volta em minutos; o banco, não. Mudança de tabela vai em passos compatíveis (capítulo 7), de modo que a versão *anterior* continue funcionando com a estrutura nova. Teste: a versão de ontem roda com o banco de hoje?

## Situação-problema: 10h07, o site parou

> **A cena.** Sábado, 10h07. Os pedidos caem a zero. Cinco pessoas entram na conversa. Uma reinicia os servidores, outra desfaz a última publicação, uma terceira aumenta o limite de conexões. Às 10h31 volta. Ninguém sabe por quê, e às 11h15 cai de novo.

**O que acontece.** Cinco mudanças ao mesmo tempo, sem coordenação. O alívio foi coincidência ou efeito de uma delas, e o aprendizado se perdeu. Alguém ainda pode ter piorado as coisas, e a Ana soube por um cliente.

**A teoria.** Em um incidente há dois objetivos, em ordem: **parar o dano** e, só depois, **achar a causa**. E há três trabalhos que uma pessoa só não faz bem ao mesmo tempo: decidir, mexer e avisar.

**A solução** é combinar antes:

1. **Declarar.** "É um incidente." Na dúvida, declare: cancelar é barato.
2. **Dividir papéis.** Quem **coordena** não mexe em nada: decide e mantém o quadro. Quem **opera** faz uma mudança por vez, anunciada. Quem **comunica** avisa a Ana e os clientes a cada 20 minutos, mesmo sem novidade.
3. **Perguntar "o que mudou?"** Publicações, chaves, configurações, uma campanha, um fornecedor. A maior parte dos incidentes começa com uma mudança.
4. **Mitigar** com o que é reversível: voltar a versão, desligar uma chave, tirar uma máquina, limitar a entrada.
5. **Anotar a hora de tudo.** A linha do tempo é a matéria-prima do passo seguinte.
6. **Encerrar** só depois de observar estabilidade.

### Depois: aprender sem culpar

Em poucos dias, escreve-se uma **revisão do incidente** (*postmortem*): impacto, linha do tempo, causas, o que ajudou, o que atrapalhou, ações com dono e prazo.

Ela é **sem culpados** por um motivo prático. Se quem apertou o botão for punido, na próxima vez ninguém contará que apertou. "O João apagou a tabela" encerra a investigação cedo demais. As perguntas úteis são: por que era *possível* apagar? por que parecia o certo? por que levou 24 minutos para notar?

**O que custa.** Ensaiar tira tempo de produto. Marque uma manhã por trimestre para simular uma queda em ambiente de teste. É melhor descobrir em uma terça tranquila que a senha do banco reserva venceu.

## Pronto para produção?

Uma lista curta, para usar antes de pôr algo novo no ar, seja um módulo, um papel ou, mais adiante, um serviço:

- [ ] Tem dono e quem atenda.
- [ ] Tem métricas de sintoma, um SLO e um alarme com roteiro.
- [ ] Os logs levam o identificador de correlação, sem dados sensíveis.
- [ ] Sabe-se voltar atrás, e isso foi *testado*.
- [ ] Sabe-se o que acontece se cada dependência sumir.
- [ ] A cópia de segurança foi restaurada ao menos uma vez.
- [ ] O custo tem etiqueta e alarme.

Multiplique essa lista por 15. É uma boa medida do que significa ter 15 serviços.

## Resumo

- Quem não consegue operar um programa não deve ter dez.
- Métrica avisa, rastro localiza, log explica. O identificador de correlação costura tudo.
- Orçamento de erros transforma "podemos lançar?" em uma conta.
- Alarme é para sintoma e pede ação. Aviso ignorado se conserta ou se apaga.
- Volte primeiro, entenda depois; e garanta que dá para voltar.
- No incidente: um coordena, um mexe, um avisa; uma mudança por vez.
- Revisão sem culpados, com ações e prazos.

## Para praticar

1. O canário recebeu 1% do tráfego por 10 minutos, com 3 erros em 40 requisições. A versão antiga teve 200 erros em 4.000. Promover?
2. Um alarme "disco em 80%" toca toda semana, e alguém apaga registros antigos à mão. O que fazer?

<details>
<summary>Respostas comentadas</summary>

1. Não. São 7,5% contra 5%, mas com 40 requisições a diferença pode ser acaso. Falta volume: espere mais ou aumente para 5%. E 5% de erros na versão *antiga* já é um incidente.
2. Automatizar a limpeza, com prazo de retenção definido. O alarme passa a tocar só se ela falhar. Trabalho manual e repetitivo que uma máquina pode fazer é o primeiro candidato a eliminar.

</details>

## O problema que fica

Agora enxergamos o sistema. E enxergar revela coisas incômodas: nos registros há 300 tentativas por minuto de entrar em contas alheias, um parceiro usando a senha de outro e um endereço de cliente onde não deveria estar. Quem mais está olhando para dentro da Feirinha?

**Fontes:** complemento, de conhecimento geral da área. Orçamento de erros, alarmes por sintoma e revisão sem culpados foram popularizados por *Site Reliability Engineering*, da equipe do Google. Características operacionais: *Fundamentals*, cap. 4.

---
[← 37. O monólito no limite](37-monolito-no-limite.md) · [Sumário](SUMARIO.md) · Próximo: [39. Segurança e privacidade →](39-seguranca-e-privacidade.md)
