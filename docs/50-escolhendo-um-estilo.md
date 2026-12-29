# 50. Escolhendo um estilo de arquitetura

> **Vem dos capítulos 15, 17 e 26:** estilos de uma unidade só. **Dos capítulos 37, 44, 48 e 49:** o monólito no limite e os estilos distribuídos. **Do capítulo 1:** escolha poucas características, normalmente três.
> **Ao final você saberá:** partir das características para o estilo, comparar opções sem se enganar com a soma de pontos, combinar estilos no mesmo sistema e voltar atrás quando a escolha não serviu.

## A pergunta certa

"Qual é a melhor arquitetura?" não tem resposta. Estas têm:

1. **Quais são as três características** que mais importam aqui (capítulo 1)?
2. **Elas valem para o sistema inteiro**, ou partes diferentes pedem coisas diferentes?
3. **O que precisa ser gravado junto?**
4. **Quantas equipes** vão trabalhar nisto, e com que experiência?
5. **O que já existe** e não vai sumir?

A segunda decide mais que as outras. Se um conjunto só atende a tudo, um **quantum** (capítulo 44) basta, e uma unidade também. Se não, há motivo para distribuir, e só *onde* a diferença está.

## Um caminho de decisão

```text
As fronteiras do negócio já estão claras?
 ├─ não ──────────────> monólito modular, e aprenda as fronteiras
 └─ sim
     Um só conjunto de características serve a tudo?
      ├─ sim ─────────> monólito modular (com papéis, se preciso)
      └─ não
          As partes precisam gravar juntas?
           ├─ sim, quase todas ──> baseada em serviços, banco comum
           └─ não, poucas
               Há equipes para operar cada parte?
                ├─ não ──> monólito + 1 ou 2 serviços extraídos
                └─ sim ──> microsserviços, só onde houver diferença

Acrescente, onde o problema tiver essa forma:
   transformar dados ........ pipeline
   muitas variações ......... microkernel
   muitos reagem a um fato .. eventos
   pico extremo, colisão ok . espaço
   tarefa rara, avulsa ...... função sob demanda
```

É um mapa de conversa, não um algoritmo. Se a resposta incomodar, descubra qual pergunta foi respondida depressa demais.

## Comparando

| Estilo | Simples | Barato | Muda fácil | Escala | Falha isolada | Transação |
|---|---|---|---|---|---|---|
| Camadas | ●●● | ●●● | ● | ● | ● | ●●● |
| Monólito modular | ●● | ●●● | ●● | ● | ● | ●●● |
| Pipeline | ●●● | ●●● | ●● | ● | ● | ●● |
| Microkernel | ●● | ●●● | ●● | ● | ●● | ●●● |
| Baseada em serviços | ●● | ●● | ●● | ●● | ●● | ●●● |
| Orientada a eventos | ● | ●● | ●● | ●●● | ●●● | ● |
| Baseada em espaço | ● | ● | ●● | ●●● | ●● | ● |
| Microsserviços | ● | ● | ●●● | ●●● | ●●● | ● |

É uma avaliação qualitativa: três pontos é mais favorável. "Escala" fala do estilo em si; um monólito com cópias, cache e réplicas chega bem mais longe que o ponto sugere.

Leia as **colunas**, não as linhas. As duas primeiras e a última andam juntas, e contra as do meio. Nenhum estilo tem três pontos em tudo. Se algum tivesse, seria a primeira lei do capítulo 1 desmentida.

### Por que não somar os pontos

A tentação é dar notas, somar e declarar o vencedor. Veja o que acontece na Feirinha:

```python
CARACTERISTICAS = ("simples", "barato", "muda", "escala", "falha", "transacao")
NOTAS = {
    "monólito modular": (2, 3, 2, 1, 1, 3),
    "baseada em serviços": (2, 2, 2, 2, 2, 3),
    "orientada a eventos": (1, 2, 2, 3, 3, 1),
    "microsserviços": (1, 1, 3, 3, 3, 1),
}


def avaliar(pesos, exigencias=None):
    pontos = {}
    for estilo, valores in NOTAS.items():
        notas = dict(zip(CARACTERISTICAS, valores))
        if any(notas[c] < minimo for c, minimo in (exigencias or {}).items()):
            continue
        pontos[estilo] = sum(notas[c] * pesos.get(c, 0) for c in CARACTERISTICAS)
    return sorted(pontos.items(), key=lambda par: -par[1])


iguais = dict.fromkeys(CARACTERISTICAS, 1)
print("pesos iguais:      ", avaliar(iguais))
escala = {"escala": 3, "falha": 2, "transacao": 1}
print("pensando no pico:  ", avaliar(escala))
print("com uma exigência: ", avaliar(escala, exigencias={"transacao": 3}))
```

Saída:

```text
pesos iguais:       [('baseada em serviços', 13), ('monólito modular', 12), ('orientada a eventos', 12), ('microsserviços', 12)]
pensando no pico:   [('orientada a eventos', 16), ('microsserviços', 16), ('baseada em serviços', 13), ('monólito modular', 8)]
com uma exigência:  [('baseada em serviços', 13), ('monólito modular', 8)]
```

Três formas de perguntar, três resultados. Com pesos iguais, quase todos empatam: a soma apaga as diferenças. Com peso no pico, os distribuídos vencem, e a regra "nunca vender o mesmo assento duas vezes" desaparece na média. Só a **exigência**, que elimina antes de comparar, respeita o que não é negociável.

Primeiro elimine por exigências, depois pese as duas ou três características que importam. E desconfie se o vencedor já era o favorito de quem escolheu os pesos.

## Um sistema, vários estilos

A Feirinha de hoje não cabe em um nome só:

| Parte | Característica que manda | Estilo |
|---|---|---|
| Pedidos e estoque | Consistência | Monólito modular, um banco |
| Regras por feira | Extensão | Microkernel, dentro do anterior |
| Planilhas dos restaurantes | Clareza das etapas | Pipeline, dentro do anterior |
| Pagamentos | Segurança | Serviço separado |
| Pontos, e-mail, busca | Desacoplamento | Reação a eventos |
| Mapa do Festival | Elasticidade | Dados em memória, com o banco como juiz |
| Extrato mensal | Custo | Papel de tarefas do monólito |

Repare na última linha: função sob demanda também serviria, e a peça que já existe venceu. **Cada estilo a mais é algo a aprender, vigiar e consertar às 3h da manhã.** Um sistema com sete estilos e cinco pessoas tem um problema novo.

## A estrutura das equipes

Em 1967, Melvin Conway observou que os sistemas tendem a copiar a estrutura de comunicação das organizações que os constroem. É a **lei de Conway**. Três equipes escrevendo um compilador tendem a produzir um compilador de três etapas.

Consequências práticas:

- Uma equipe de interface, uma de regras e uma de banco produzirão *camadas*, qualquer que seja o desenho aprovado.
- Microsserviços com uma equipe só viram um monólito distribuído: não há fronteira entre pessoas que sustente a fronteira entre programas.
- Quer dividir por domínio? Comece dividindo *as equipes* por domínio.

## Situação-problema: catorze serviços, cinco pessoas

> **A cena.** Outra empresa, parecida com a Feirinha, começou com 14 microsserviços "para já nascer escalável". Tem 300 clientes e cinco pessoas programando. Um campo novo no cadastro passa por seis repositórios e leva duas semanas. A proposta na mesa: contratar mais gente.

**O que acontece.** A arquitetura foi escolhida para uma característica que o sistema não precisa (escala) e cobra o preço na de que mais precisa (mudar rápido).

**A teoria.** É o monólito distribuído do capítulo 44, e a saída também está lá: **juntar**. Parece um retrocesso só para quem lê os estilos como degraus. Eles são respostas a contextos, e o contexto real nunca foi o imaginado. Há precedente público: em 2023, uma equipe do Amazon Prime Video contou que reuniu em um só processo uma ferramenta de monitoramento feita de componentes distribuídos e reduziu em cerca de 90% o custo de infraestrutura dela. Não prova que monólitos são melhores. Prova que *aquela* parte não precisava ser distribuída.

**A solução**, com o cuidado de qualquer migração:

1. **Meça o que anda junto.** Quais serviços são publicados sempre na mesma leva? Quais se chamam o tempo todo?
2. **Agrupe por domínio.** Catorze talvez virem três.
3. **Junte primeiro o código**, em módulos com portas (capítulo 17), ainda com bancos separados. A chamada pela rede vira chamada de função. Nada muda para quem usa.
4. **Depois os dados**, um por vez: copiar, comparar, trocar quem escreve, manter a cópia inversa até ter confiança. É a tabela do capítulo 45 no sentido contrário.
5. **Só então simplifique**: sagas voltam a ser transações, e eventos internos voltam a ser chamadas.
6. **Deixe de fora** o que tem motivo próprio, como pagamentos.

**O que custa.** Semanas sem novidade visível, a implantação em bloco de volta, e a conversa difícil com quem defendeu o desenho original. Ajuda lembrar que a decisão se julga pelo que se sabia na época. O que não ajuda é o argumento "já investimos tanto". O que já foi gasto não volta em nenhuma das opções.

## Armadilhas ao escolher

- **Currículo.** Escolher o que se quer aprender, e não o que o problema pede.
- **Empresa famosa.** Ela tem outra escala, outra equipe, e o artigo não conta o que deu errado.
- **Futuro imaginado.** "Quando tivermos um milhão de usuários." Com 300, a pergunta é como chegar a 3.000.
- **Tudo ou nada.** Um estilo para o sistema inteiro, por elegância.
- **Só o desenho.** Setas e caixas não mostram quem acorda de madrugada. Pergunte.

## Resumo

- Vá das características ao estilo. A pergunta decisiva é se um só conjunto serve a tudo.
- Elimine por exigência antes de pesar; nunca some tudo por igual.
- Sistemas reais combinam estilos. Cada um a mais tem custo de operação.
- O sistema copia a organização: desenhe as equipes junto.
- Estilos não são degraus. Juntar de volta é uma decisão legítima.
- Na dúvida, monólito modular: é o que deixa mais opções abertas.

## Para praticar

1. Um hospital quer um sistema de prontuários para uma unidade, com auditoria rigorosa e uma equipe de quatro pessoas. Que estilo você proporia, e que ideia do capítulo 48 aproveitaria?
2. Uma plataforma de apostas ao vivo recebe picos de 200 mil lances por segundo em poucos eventos. Que características mandam, e que estilos entram na conversa?
3. Dois arquitetos discordam entre "baseada em serviços" e "microsserviços" há três semanas. Como destravar?

<details>
<summary>Respostas comentadas</summary>

1. Monólito modular, com portas e adaptadores no prontuário. Consistência, segurança e auditoria mandam, e quatro pessoas não operam um sistema distribuído. Do capítulo 48, *event sourcing* só no histórico clínico: "quem mudou o quê, e quando" é parte do requisito.
2. Elasticidade e latência, com consistência no fechamento de cada aposta. Espaço ou particionamento por evento esportivo para receber os lances, com um único dono por evento, o que elimina a colisão; eventos para o que vem depois; e um banco transacional para o dinheiro.
3. As duas têm a mesma primeira etapa: separar por domínio. Façam essa. Extraiam *um* serviço, com o banco ainda comum, e meçam. A diferença entre as opções está em separar os dados, e essa decisão pode esperar por evidência.

</details>

## O problema que fica

Terminamos a parte técnica. A Feirinha saiu de um servidor para um sistema distribuído, uma decisão de cada vez, e sabemos dar nome a cada forma que ela tomou. Falta juntar tudo: como decidir bem, registrar o porquê e impedir que as boas decisões se desfaçam com o tempo?

**Fontes:** *Fundamentals*, caps. 4, 5, 9 e 18 (características e escolha do estilo); *The Hard Parts*, caps. 1 e 2. As notas da tabela são avaliação própria. A lei de Conway vem de "How Do Committees Invent?", de Melvin Conway. O caso do Prime Video foi publicado pela própria equipe em 2023.

---
[← 49. Outros estilos distribuídos](49-outros-estilos-distribuidos.md) · [Sumário](SUMARIO.md) · Próximo: [51. Decidindo →](51-decidindo.md)
