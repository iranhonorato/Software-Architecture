# 3. Frontend: a parte que o cliente vê

> **Vem do capítulo 2:** cliente, servidor, requisição, JSON e a divisão em três partes.
> **Ao final você saberá:** do que um frontend é feito, onde a tela pode ser montada, como lidar com espera e erro, e por que o backend nunca deve confiar nele.

## Três linguagens, três papéis

- **HTML** é a estrutura: aqui há um título, ali um botão.
- **CSS** é a aparência: o botão é verde e fica à direita.
- **JavaScript** é o comportamento: ao clicar, adicione à cesta.

```html
<article class="produto">
  <h2>Queijo da Serra</h2>
  <p>R$ 45,00</p>
  <button data-id="7">Adicionar à cesta</button>
</article>
```

Usar o elemento certo (`<button>` para botão, `<h2>` para título) não é preciosismo. É o que permite a uma pessoa cega usar o site com leitor de tela e a qualquer pessoa navegar pelo teclado.

## A tela é uma função do estado

Quando a tela cresce, atualizar pedaço por pedaço vira confusão: a cesta mostra 3 itens no topo e 2 no rodapé. A ideia que organiza os frontends modernos (React, Vue e outros) é simples:

> **tela = f(estado)**

*Estado* são os dados que a tela precisa saber neste momento. Você muda o estado e a tela é recalculada a partir dele. Não há duas verdades para sincronizar.

O estado mais esquecido é o da **espera**. Buscar dados leva tempo e pode falhar, então toda tela que busca algo tem pelo menos quatro situações:

```javascript
function telaDeProdutos(estado) {
  if (estado.situacao === "carregando") return "Buscando produtos...";
  if (estado.situacao === "erro") return "Não conseguimos carregar. [Tentar de novo]";
  if (estado.produtos.length === 0) return "Nenhum produto nesta categoria.";
  return estado.produtos.map((p) => `- ${p.nome}`).join("\n");
}

console.log(telaDeProdutos({ situacao: "carregando" }));
console.log(telaDeProdutos({ situacao: "erro" }));
console.log(telaDeProdutos({ situacao: "pronto", produtos: [] }));
console.log(telaDeProdutos({ situacao: "pronto", produtos: [{ nome: "Mel" }, { nome: "Pão" }] }));
```

Saída:

```text
Buscando produtos...
Não conseguimos carregar. [Tentar de novo]
Nenhum produto nesta categoria.
- Mel
- Pão
```

Quem programa testa com internet boa e dados cheios, e vê só o quarto caso. O cliente no ônibus vê os outros três.

## Onde a tela é montada?

O HTML precisa ser montado em algum lugar. Há três opções principais:

| Estratégia | Quem monta | Bom para | Custo |
|---|---|---|---|
| **Estática** | Pronta antes, igual para todos | "Sobre nós", blog | Não serve para conteúdo pessoal |
| **No servidor** (SSR) | O servidor, a cada pedido | Página de produto: aparece rápido e o buscador lê bem | Mais trabalho para o servidor |
| **No cliente** (CSR/SPA) | O navegador, com JavaScript e JSON | Painel do produtor: muita interação | Primeira abertura mais lenta, sobretudo em celular simples |

Não é preciso escolher uma só. Na Feirinha: "Sobre" é estática, a vitrine é montada no servidor e o painel do produtor, no cliente. A pergunta-guia vem do capítulo 1: *o que importa mais nesta página?*

## Regra de ouro: não confie no cliente

O frontend roda no aparelho do cliente. Ele pode abrir as ferramentas do navegador e alterar qualquer coisa, ou nem usar o navegador e enviar requisições à mão. Imagine o frontend mandando isto:

```json
{"produto_id": 7, "quantidade": 1, "preco_centavos": 4500}
```

Alguém troca `4500` por `1`. Se o backend acreditar, vendeu queijo por um centavo. O certo é enviar somente a *intenção*:

```json
{"produto_id": 7, "quantidade": 1}
```

O preço o backend busca no banco dele. E a validação, onde fica? Nos dois lugares, com objetivos diferentes:

- **No frontend é gentileza:** avisa na hora que falta um dígito no CEP.
- **No backend é segurança:** é a única que vale.

O mesmo cuidado existe na direção contrária. Se um produtor cadastra um produto com nome `<script>roubar()</script>` e a tela insere isso como HTML, o código roda no navegador de outros clientes. Esse ataque se chama **XSS**. A defesa é tratar dados como *texto*, nunca como HTML. Os frameworks modernos já fazem isso por padrão, até alguém desligar.

## Esconder a demora, sem mentir

Uma ida ao servidor leva dezenas ou centenas de milissegundos. Uma técnica é a **interface otimista**: ao clicar em "favoritar", o coração fica vermelho *antes* da resposta. Se o servidor recusar, volta atrás.

Funciona bem para o coração. Para "pagamento aprovado", não: não se comemora uma cobrança que pode falhar. É o trade-off entre velocidade percebida e verdade, que reaparecerá com o nome de *consistência*.

## Situação-problema: o assento verde que já foi vendido

> **A cena.** Beto abre o mapa do Festival às 10h00. O A12 está verde. Ele pensa por 40 segundos e clica. Só que o A12 foi vendido às 10h00min05s.

**O que acontece.** A tela é uma *fotografia*. Desde o instante em que saiu do servidor, ela envelhece. Atualizar a cada 5 segundos, ou receber avisos do servidor por uma conexão aberta (**WebSocket**), diminui a janela, mas não a fecha: sempre há um intervalo entre a mudança e a tela.

**A teoria.** Tudo o que o cliente vê é um **palpite sobre o passado**. Por isso a ação dele não pode ser "marque como vendido", e sim "*tente* reservar". Quem responde se deu certo é o servidor.

**A solução.** Tratar a recusa como caminho normal, não como erro raro. Com 500 pessoas no mesmo assento, 499 passarão por ele:

```javascript
function aoResponder(codigo, corpo) {
  if (codigo === 201) return `Reservado! Pague em até ${corpo.segundos_restantes}s.`;
  if (codigo === 409) return `O ${corpo.assento} acabou de sair. Livres perto: ${corpo.sugestoes.join(", ")}`;
  if (codigo === 429 || codigo === 503) return "Muita gente agora. Tentando de novo em instantes...";
  return "Não sabemos se deu certo. Consultando sua reserva...";
}

console.log(aoResponder(201, { segundos_restantes: 600 }));
console.log(aoResponder(409, { assento: "A12", sugestoes: ["A14", "B12"] }));
console.log(aoResponder(503, {}));
console.log(aoResponder(undefined, {}));
```

Saída:

```text
Reservado! Pague em até 600s.
O A12 acabou de sair. Livres perto: A14, B12
Muita gente agora. Tentando de novo em instantes...
Não sabemos se deu certo. Consultando sua reserva...
```

Dois detalhes importantes:

- **O último caso não é "falhou".** Se a resposta não veio, a tela *consulta* o servidor antes de afirmar qualquer coisa. É a incerteza do exercício 1 do capítulo 2.
- **O cronômetro é decoração.** Mostre `segundos_restantes` vindos do servidor, já que o relógio do aparelho pode estar errado. Mesmo assim, quem decide se a reserva venceu é o backend.

## O contrato

Frontend e backend combinam um formato: endereços, campos, códigos. Esse combinado é um **contrato**. Mudar um contrato quebra quem depende dele, com uma assimetria útil:

- **Acrescentar** um campo costuma ser seguro: quem não conhece, ignora.
- **Remover ou renomear** quebra.

E há um agravante: o aplicativo de celular instalado há seis meses continua por aí, usando o contrato antigo. Você não consegue atualizar o aparelho dos outros à força. Na prática: primeiro acrescente o novo, espere os antigos migrarem, só depois remova.

## Resumo

- A tela é calculada a partir do estado; trate carregando, erro e vazio, além do caso feliz.
- Tela estática, montada no servidor ou no cliente: escolha por página.
- O cliente é território alheio. Receba intenções, não decisões.
- Validação no frontend é gentileza, no backend é segurança.
- A tela é uma fotografia do passado: a ação é sempre uma tentativa, e a recusa é um caminho normal.
- Contratos: acrescentar é seguro, remover quebra.

## Para praticar

1. O botão "Excluir produto" só aparece para administradores. O sistema está protegido?
2. Beto clica duas vezes rápido em "Comprar". Desabilitar o botão após o primeiro clique resolve?

<details>
<summary>Respostas comentadas</summary>

1. Não. Esconder o botão não impede ninguém de enviar `DELETE /produtos/7` à mão. O backend precisa verificar a permissão.
2. Melhora, e vale fazer, mas não resolve: a página pode ser recarregada ou a rede pode reenviar. A garantia precisa estar no backend (capítulo 30).

</details>

## O problema que fica

Dissemos várias vezes "o backend verifica", "o backend decide". Está na hora de ver como se organiza quem toma as decisões.

**Fontes:** este capítulo é em sua maior parte complemento, pois as obras de base tratam pouco de frontend. Contratos: *The Hard Parts*, cap. 13. Frontends em arquiteturas distribuídas: *Fundamentals*, cap. 17 (retomado no capítulo 24 daqui).

---
[← 2. A viagem de uma requisição](02-a-viagem-de-uma-requisicao.md) · [Sumário](SUMARIO.md) · Próximo: [4. Backend →](04-backend.md)
