# 29. Capacidade e custos: quanto é preciso, quando e a que preço

> **Vem do capítulo 28:** pico de 200 requisições por segundo, um servidor que aguenta 100, percentis e disponibilidade. **Do capítulo 3:** alternativas e critérios.
> **Ao final você saberá:** deixar a folga certa, prever quando a capacidade acaba, calcular o custo por pedido e comparar opções somando infraestrutura, trabalho e crescimento.

## Capacidade não é 100%

O capítulo 28 avisou que não se planeja usar 100% de uma máquina. Quanto, então? Uma aproximação da teoria das filas mostra o porquê. Com uma fila simples, o tempo de resposta é, em média, *tempo de serviço ÷ (1 − uso)*:

```python
SERVICO_MS = 50

for uso in (0.30, 0.50, 0.70, 0.80, 0.90, 0.95, 0.99):
    resposta = SERVICO_MS / (1 - uso)
    print(f"uso {uso:.0%}: {resposta:>5.0f} ms  {'#' * round(resposta / 100)}")
```

Saída:

```text
uso 30%:    71 ms  #
uso 50%:   100 ms  #
uso 70%:   167 ms  ##
uso 80%:   250 ms  ###
uso 90%:   500 ms  #####
uso 95%:  1000 ms  ##########
uso 99%:  5000 ms  ##################################################
```

De 50% para 70%, quase não se nota. De 90% para 99%, o tempo se multiplica por dez, com o *mesmo* trabalho por requisição. É uma simplificação (um atendente, chegadas ao acaso), mas a forma da curva vale para quase tudo: servidores, bancos, filas de padaria.

Por isso se define uma **meta de uso**, comumente entre 60% e 70% no pico. O resto é **folga**, e ela tem função: absorver rajadas, a perda de uma máquina e o tempo até você reagir.

## Quando acaba?

Descobrir no sábado que a capacidade acabou é tarde. Basta uma conta, refeita todo mês:

```python
def meses_ate_o_limite(pico_atual, crescimento_mensal, capacidade, meta_de_uso=0.7):
    limite, pico, meses = capacidade * meta_de_uso, pico_atual, 0
    while pico <= limite:
        pico *= 1 + crescimento_mensal
        meses += 1
    return meses


for nome, capacidade in (("300 req/s", 300), ("600 req/s", 600), ("1200 req/s", 1200)):
    linha = [meses_ate_o_limite(200, c, capacidade) for c in (0.03, 0.08, 0.20)]
    print(f"{nome:>10}: crescendo 3%, 8% e 20% ao mês -> dura {linha} meses")
```

Saída:

```text
 300 req/s: crescendo 3%, 8% e 20% ao mês -> dura [2, 1, 1] meses
 600 req/s: crescendo 3%, 8% e 20% ao mês -> dura [26, 10, 5] meses
1200 req/s: crescendo 3%, 8% e 20% ao mês -> dura [49, 19, 8] meses
```

Duas lições. **Dobrar a capacidade não dobra o tempo**: quem cresce 20% ao mês ganha só três ou quatro meses a cada vez. E a taxa de crescimento importa mais que a precisão das outras parcelas.

Compare o resultado com o **tempo de reação**. Se contratar e configurar leva dois meses e a capacidade dura três, comece agora.

Nem tudo acaba junto. Faça a conta para cada recurso: processador, memória, disco, conexões com o banco, e também a franquia do serviço de e-mail.

## O preço de verdade

"O servidor custa R$ 400" é a menor parte da história. O **custo total** inclui:

| Parcela | Exemplos | Como costuma ser esquecida |
|---|---|---|
| **Infraestrutura** | Máquinas, banco, armazenamento | Só ela aparece na fatura |
| **Tráfego e uso** | Dados que saem, chamadas, registros guardados | Cresce sem ninguém decidir |
| **Construção** | Horas para fazer e migrar | "Já pagamos os salários" |
| **Operação** | Atualizar, vigiar, atender de madrugada | Invisível até alguém pedir demissão |
| **Falha** | Vendas perdidas, reembolsos, confiança | Só se nota depois |
| **Oportunidade** | O que não foi feito no lugar | Nunca se nota |

Para sistemas pequenos e médios, **horas de gente costumam pesar mais que máquinas**. É a razão pela qual a máquina maior, "um desperdício", muitas vezes é a opção barata.

### Custo por unidade

Gastar mais por mês pode ser ótimo ou péssimo. O número que esclarece é o **custo por pedido**: se a fatura dobrou e as vendas triplicaram, está melhorando. Escolha uma unidade que a Ana entenda e acompanhe-a como se acompanha a latência.

## Comparando as opções da Feirinha

O pico é de 200 req/s e o servidor aguenta 100. São quatro mil pedidos por dia, uns 120 mil por mês. As alternativas, com valores fictícios:

```python
HORA = 120  # reais por hora de trabalho
PEDIDOS_POR_MES = 120_000

OPCOES = {
    # nome: (req/s, infraestrutura/mês, horas para construir, horas/mês para operar)
    "não fazer nada": (100, 400, 0, 5),
    "otimizar o que é lento": (170, 400, 60, 5),
    "uma máquina maior": (240, 1_100, 6, 5),
    "três servidores": (300, 1_900, 50, 12),
    "dividir em serviços": (500, 5_500, 900, 90),
}


def custo_em_12_meses(infra, construir, operar):
    return infra * 12 + (construir + operar * 12) * HORA


for nome, (capacidade, infra, construir, operar) in OPCOES.items():
    total = custo_em_12_meses(infra, construir, operar)
    por_pedido = total * 100 / (PEDIDOS_POR_MES * 12)
    atende = "atende" if capacidade >= 200 else "não atende"
    print(f"{nome:<23} {atende:<10} R$ {total / 1000:>4.0f} mil no ano; {por_pedido:>4.1f} centavos por pedido")
```

Saída:

```text
não fazer nada          não atende R$   12 mil no ano;  0.8 centavos por pedido
otimizar o que é lento  não atende R$   19 mil no ano;  1.3 centavos por pedido
uma máquina maior       atende     R$   21 mil no ano;  1.5 centavos por pedido
três servidores         atende     R$   46 mil no ano;  3.2 centavos por pedido
dividir em serviços     atende     R$  304 mil no ano; 21.1 centavos por pedido
```

Leia com o método do capítulo 3:

- As duas primeiras são eliminadas pela exigência. Mas *otimizar* não deve ser descartada: ela melhora todas as outras. Se a página mais acessada ficar duas vezes mais leve, cada opção abaixo rende o dobro.
- A **máquina maior** é a mais barata que atende. Não oferece redundância: se quebrar, para tudo.
- **Três servidores** custam mais e continuam no ar se um cair. Mas repare: no pico, o uso já é de 67%, e com uma máquina a menos chega a 100%. Só há folga de verdade se as páginas também ficarem mais leves.
- **Dividir em serviços** atende com sobra e custa mais de seis vezes a opção anterior. Quase tudo é *trabalho*, não máquina.

A última linha antecipa um mal-entendido comum: **crescer não é sinônimo de dividir em serviços**. Escala se resolve primeiro com o mesmo programa, mais bem medido, em máquinas maiores ou em mais cópias. Dividir resolve outros problemas, de organização e de independência, e só se paga quando eles existem. Toda esta parte do livro, até o capítulo 37, cresce *sem dividir*.

```text
Decisão:  otimizar as três páginas mais lentas e usar três servidores.
Porquê:   a meta de disponibilidade no sábado exige sobreviver à perda de
          uma máquina, e a maior sozinha não garante isso.
Custo:    cerca de R$ 53 mil no ano (46 dos servidores e 7 da otimização),
          mais que o dobro da máquina maior.
Rever:    quando o uso no pico passar de 70%, ou o custo por pedido subir
          por dois meses seguidos.
```

## Situação-problema: a fatura triplicou e as vendas, não

> **A cena.** A fatura da nuvem foi de R$ 2 mil para R$ 6 mil em três meses. As vendas cresceram 10%. Ninguém criou nada "grande".

**O que acontece.** Não houve uma decisão cara. Houve vinte pequenas: um ambiente de testes ligado dia e noite, registros guardados para sempre, fotos enviadas em tamanho original, uma máquina de um experimento de janeiro.

**A teoria.** Na nuvem, gastar é uma *configuração*: ninguém assina um pedido de compra. E a cobrança pelo uso faz o defeito virar despesa. Um laço que consulta mil vezes o que precisaria consultar uma não derruba mais o servidor. Ele aparece na fatura, um mês depois.

**A solução:**

1. **Etiquetar.** Cada recurso com dono e finalidade. O que não tem dono é candidato a desligar.
2. **Olhar por unidade.** O custo por pedido teria acusado no primeiro mês.
3. **Alarme de gasto**, diário, como qualquer outra métrica.
4. **Atacar as maiores parcelas.** Em geral: recursos ociosos, dados que saem, registros antigos, máquinas grandes demais.
5. **Prazo de validade** em tudo o que é temporário.

**O que custa.** Atenção regular de alguém, e o cuidado de não exagerar. Uma semana de trabalho para economizar R$ 50 por mês é prejuízo por anos. E cuidado ao cortar "gordura": a segunda máquina parece ociosa *justamente porque* nada quebrou.

## Resumo

- A demora explode perto de 100%. Planeje para 60% a 70% no pico.
- Projete quando acaba e compare com o tempo de reagir.
- Custo é infraestrutura, uso, trabalho, operação, falha e oportunidade.
- Acompanhe o custo por pedido, não só a fatura.
- Otimize e cresça com o mesmo programa antes de pensar em dividir.
- Na nuvem, descuido vira despesa: etiquete, dê alarme e prazo.

## Para praticar

1. O pico é 200 e cresce 8% ao mês. Um fornecedor oferece 40% de desconto em um contrato de três anos para 1.200 req/s. O que você pergunta antes de assinar?
2. A equipe quer trocar o serviço de e-mail pago (R$ 300 por mês) por um próprio, gratuito. Faça a conta.

<details>
<summary>Respostas comentadas</summary>

1. Se o crescimento vai durar: pela projeção, a capacidade serve por menos de dois anos, então ela sobra no começo e falta no fim. E quanto custa sair do contrato. Talvez valha contratar o que se usa *com certeza* e deixar o pico sob demanda.
2. Se construir levar 80 horas e manter, 5 por mês, a R$ 120 a hora são R$ 9.600 mais R$ 600 mensais. Já o segundo valor é o dobro do que se economiza. E envio de e-mail é genérico (capítulo 16): não diferencia a Feirinha.

</details>

## O problema que fica

A conta escolheu três servidores. Só que ela supôs, sem dizer, que três cópias do mesmo programa se comportam como uma três vezes maior. Será?

**Fontes:** *System Design Interview*, cap. 2 (estimativas). A relação entre uso e espera é o resultado clássico da fila M/M/1. Custo total, custo por unidade e a situação-problema são complemento. Todos os valores são fictícios.

---
[← 28. Medindo o sistema](28-medindo-o-sistema.md) · [Sumário](SUMARIO.md) · Próximo: [30. Escalando a aplicação →](30-escalando-a-aplicacao.md)
