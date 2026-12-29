# 41. Estratégia de testes e contratos

> **Vem das seções "Como testar" dos capítulos 6, 9, 10, 17, 18, 24 e 31.** **Do capítulo 40:** contratos entre programas. **Do capítulo 38:** publicar aos poucos e observar.
> **Ao final você saberá:** distribuir o esforço entre tipos de teste, usar dublês sem se enganar, verificar contratos dos dois lados sem subir tudo junto e decidir o que não vale a pena testar.

## Para que servem

Um teste responde a uma pergunta: *"posso mudar isto?"* Encontrar defeitos é um efeito colateral bem-vindo. O valor principal é a **coragem para alterar**, a característica que a Ana pôs em segundo lugar no capítulo 1.

Já testamos ao longo do caminho, em pedaços:

| Onde | O que se verificou |
|---|---|
| Capítulo 6 | A regra, sem HTTP nem banco |
| Capítulo 9 | A consulta, com um banco de verdade |
| Capítulo 10 | A disputa, com muitos ao mesmo tempo |
| Capítulo 17 | As fronteiras entre módulos |
| Capítulo 18 | O código fácil de testar recebe o que precisa |
| Capítulo 24 | O repositório falso e o real, com os mesmos testes |
| Capítulo 31 | O tempo, com um relógio controlado |

Falta a estratégia: *quanto* de cada um, e o que muda quando há mais de um programa.

## Os tipos

| Tipo | O que exercita | Velocidade | Quando falha, você sabe |
|---|---|---|---|
| **Unidade** | Uma regra, isolada | Milissegundos | Exatamente onde |
| **Integração** | O seu código com uma peça real: banco, fila | Décimos de segundo a segundos | Qual ligação |
| **Contrato** | O combinado entre dois programas | Rápido, sem subir os dois | Qual promessa |
| **Ponta a ponta** | O sistema inteiro, como o cliente | Segundos a minutos | Que *algo* quebrou |

A imagem clássica é a **pirâmide**: muitos de unidade na base, menos de integração, poucos de ponta a ponta no topo. O motivo é econômico. Quanto mais alto, mais lento, mais caro de manter e mais sujeito a falhar por acaso.

```text
          /  ponta a ponta  \        poucos: os caminhos que dão dinheiro
         /  contrato          \      um por promessa
        /  integração           \    cada ligação com o mundo real
       /  unidade                 \  cada regra e cada caso estranho
```

Não é lei. Um módulo que só grava e lê tem pouca regra e muita consulta, e merece mais integração que unidade. A pergunta certa é: **onde mora o risco deste código?**

## Dublês, e como eles mentem

Um **dublê** substitui uma peça real no teste. O repositório em memória do capítulo 6 é um. Os tipos mais comuns:

- **Falso** (*fake*): funciona de verdade, de forma simplificada.
- **Resposta pronta** (*stub*): devolve sempre o que você mandou.
- **Espião** (*mock*): confere se foi chamado, e como.

Prefira os falsos e as respostas prontas. O espião verifica *como* o código faz, e não *o que* ele obtém. Reorganize o código sem mudar o resultado, e o teste quebra. Ele deixou de dar coragem e passou a tirá-la.

O perigo maior, porém, é outro.

## Situação-problema: tudo verde, produção quebrada

> **A cena.** Todos os testes passam. Publica-se. Nenhum cartão é aceito. Os testes usavam uma operadora falsa que devolvia `{"aprovado": true}`. A verdadeira, desde a semana passada, devolve `{"situacao": "aprovado"}`.

**O que acontece.** O dublê é uma *cópia* do comportamento de alguém, e as cópias envelhecem. O teste verificou que nosso código concorda com a *nossa imaginação* sobre a operadora.

**A teoria.** Um dublê só vale enquanto se comporta como o original. Logo, é preciso testar o dublê: **o mesmo conjunto de verificações roda contra o falso e contra o verdadeiro**. E, entre dois programas nossos, a promessa pode ser verificada dos dois lados sem subir os dois juntos.

**A solução** é o **teste de contrato guiado pelo consumidor**. Quem consome escreve o que *usa*. Quem fornece roda essas expectativas antes de publicar:

```python
# Escrito por cada consumidor, e guardado onde o fornecedor alcance
CONTRATOS = {
    "app de receitas": {"pedido": "GET /v1/produtos/7", "espera": {"nome": str, "preco_centavos": int}},
    "contabilidade": {"pedido": "GET /v1/produtos/7", "espera": {"id": int, "produtor": str}},
}


def versao_atual(pedido):
    return {"id": 7, "nome": "Queijo", "preco_centavos": 4500, "produtor": "Sítio Serra", "peso": 700}


def versao_proposta(pedido):  # "renomeei produtor e tirei peso, que ninguém usa"
    return {"id": 7, "nome": "Queijo", "preco_centavos": 4500, "vendedor": "Sítio Serra"}


def verificar(fornecedor):
    tudo_certo = True
    for consumidor, contrato in CONTRATOS.items():
        resposta = fornecedor(contrato["pedido"])
        for campo, tipo in contrato["espera"].items():
            if not isinstance(resposta.get(campo), tipo):
                print(f"  quebra '{consumidor}': falta {campo} ({tipo.__name__})")
                tudo_certo = False
    print("  pode publicar" if tudo_certo else "  NÃO publique")


for fornecedor in (versao_atual, versao_proposta):
    print(fornecedor.__name__)
    verificar(fornecedor)
```

Saída:

```text
versao_atual
  pode publicar
versao_proposta
  quebra 'contabilidade': falta produtor (str)
  NÃO publique
```

Repare no que *não* foi acusado: `peso` sumiu, e nenhum consumidor o usa. Era verdade. O contrato diz tanto **o que não pode mudar** quanto **o que está livre**. Sem ele, ninguém ousaria remover nada.

E a operadora, que não vai rodar nossos testes? Rode-os *nós*, todo dia, contra o ambiente de testes dela. Não impede a mudança, mas avisa antes dos clientes.

**O que custa.** Combinar onde ficam os contratos e quem os mantém. Eles conferem *forma*, e não significado: se `preco_centavos` passar a vir em reais, ainda é um inteiro. Inclua alguns valores de exemplo.

## Testar o que é difícil

| Dificuldade | Técnica |
|---|---|
| Tempo ("a reserva vence em 10 minutos") | Relógio recebido por parâmetro (capítulo 31) |
| Acaso | Semente fixa, ou sorteio por parâmetro |
| Disputa | Muitas execuções juntas e **uma invariante** no fim: "exatamente uma venda" |
| Falha no meio | Provocar a queda em *cada* passo e conferir o estado (o teste da queda, capítulo 6) |
| Muitas combinações | **Propriedades:** "para qualquer cesta, o total nunca é negativo", com entradas geradas |
| Código herdado sem testes | Caracterização (capítulo 25) |
| Mudança de tabela | Rodar a migração em uma cópia com volume real, com a versão antiga funcionando |
| Volume | Teste de carga com o pico projetado (capítulo 29) |

O item "falha no meio" será o mais usado daqui em diante. Em sistemas distribuídos, *quase toda* a dificuldade está nos caminhos em que algo falha pela metade.

## O teste que falha às vezes

Um teste que passa, falha e passa de novo sem que nada mude é **instável** (*flaky*). O dano não é o tempo perdido. É que a equipe aprende a clicar em "rodar de novo", e um dia o vermelho era de verdade.

As causas usuais: ordem entre testes (estado compartilhado, como o Singleton do capítulo 20), relógio real, espera por tempo fixo, dependência externa. A regra: **isole no mesmo dia; conserte ou apague na mesma semana.**

## E quando houver vários programas?

A tentação é um grande ambiente com tudo ligado, em que se testa cada mudança de ponta a ponta. Funciona com 2 programas. Com 10, está sempre quebrado por alguém, e todos esperam a vez. É a fila única de publicação do capítulo 37 de volta.

A alternativa:

1. cada programa se testa sozinho, com unidade e integração;
2. os **contratos** são verificados entre pares;
3. poucos testes de ponta a ponta, só nos caminhos vitais: comprar, pagar, cancelar;
4. o resto se verifica **em produção**, com segurança: canário, comparação e chaves (capítulo 38).

O quarto item não substitui os outros. Reconhece que nenhum ambiente de testes tem os dados, o volume e as surpresas do verdadeiro.

## O que não testar

- O que a linguagem, o banco ou a biblioteca já garantem.
- Detalhes internos que podem mudar sem afetar ninguém.
- Código que será apagado na semana que vem.

E cuidado com a meta de **cobertura**. Ela mostra o que *não* foi exercitado, e isso é útil. Não mostra se algo foi *verificado*: um teste sem nenhuma conferência cobre 100% das linhas por onde passa. Como meta, produz exatamente esse tipo de teste.

```text
Decisão:  unidade para regras; integração com banco real; contrato para
          cada consumidor da API; três caminhos de ponta a ponta.
Porquê:   o risco está em regras de repasse, em SQL e em promessas a
          parceiros; ambientes completos são lentos e instáveis.
Custo:    manter contratos; aceitar que algumas falhas só aparecem no
          canário.
```

## Resumo

- Testes existem para dar coragem de mudar.
- Muitos rápidos e específicos, poucos lentos e amplos. Ajuste pelo risco.
- O dublê envelhece: rode as mesmas verificações contra o real.
- Contrato guiado pelo consumidor mostra o que é promessa e o que está livre.
- Provoque a falha em cada passo e confira uma invariante.
- Teste instável ensina a ignorar o vermelho.
- Com vários programas, contratos em vez de um ambiente gigante.

## Para praticar

1. Um projeto tem 900 testes de ponta a ponta e 40 de unidade. A execução leva 3 horas e falha dia sim, dia não. Por onde começar?
2. Como testar que 500 pessoas não compram o mesmo assento, se o defeito só aparece "às vezes"?

<details>
<summary>Respostas comentadas</summary>

1. Não reescreva tudo. A cada falha verdadeira, crie o teste menor que a pegaria e apague o grande equivalente. Mantenha os que protegem compra, pagamento e cancelamento. Isole já os instáveis.
2. Force a disputa: muitas execuções liberadas juntas, repetidas várias vezes, e a invariante no fim. Melhor ainda, *controle a ordem*, fazendo as duas lerem antes de qualquer uma gravar, como no capítulo 10. Aí o defeito aparece sempre.

</details>

## O problema que fica

Temos portas, contratos e testes. Todos supõem que a chamada *chega* e que a resposta *volta*. Olhe quantas peças já conversam por rede: papéis, cache, réplicas, shards, busca, armazém, parceiros, a operadora. Desde o exercício 1 do capítulo 4 adiamos uma pergunta: *e quando a resposta não vem?*

**Fontes:** complemento. A pirâmide de testes é de Mike Cohn; os nomes dos dublês, de Gerard Meszaros (*xUnit Test Patterns*). Contratos guiados pelo consumidor: *The Hard Parts*, cap. 13. Testabilidade como característica: *Fundamentals*, caps. 4 e 6.

---
[← 40. APIs e integração](40-apis-e-integracao.md) · [Sumário](SUMARIO.md) · Próximo: [42. Falhas de rede →](42-falhas-de-rede.md)
