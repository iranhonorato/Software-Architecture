# Da feira à nuvem

### Arquitetura de software explicada passo a passo

Este livro acompanha um único sistema, a **Feirinha**, uma loja online de produtores locais. Ele começa em um servidor e cresce até virar um sistema distribuído. Cada capítulo resolve um problema deixado pelo anterior e termina com o problema seguinte.

Para quem é: pessoas que programam um pouco e querem entender como sistemas inteiros são construídos.

## Por onde começar

- **[Sumário e guia de leitura](docs/SUMARIO.md):** a ordem dos 27 capítulos, rotas por objetivo e o índice de situações-problema.
- **[Capítulo 1](docs/01-o-que-e-arquitetura.md):** se preferir ir direto.
- **[Glossário](docs/glossario.md):** para consulta.

| Parte | Capítulos | Assunto |
|---|---|---|
| I – As peças | 1 a 5 | Requisição, frontend, backend, banco |
| II – O banco de dados por dentro | 6 a 12 | Modelagem, SQL, transações, índices, planos, recuperação |
| III – Crescer sem cair | 13 a 21 | Monólito, escala, cache, réplicas, partições, consistência, análise |
| IV – Dividir para continuar | 22 a 27 | Falhas de rede, eventos, serviços, sagas, decisões |

## Sobre as fontes

O livro se baseia em seis obras, reorganizadas e explicadas com palavras e exemplos próprios.

Arquitetura:

- Mark Richards e Neal Ford, *Fundamentals of Software Architecture* (O'Reilly, 2020)
- Neal Ford, Mark Richards, Pramod Sadalage e Zhamak Dehghani, *Software Architecture: The Hard Parts* (O'Reilly)
- Alex Xu, *System Design Interview – An Insider's Guide* (2ª edição)

Bancos de dados:

- Hector Garcia-Molina, Jeffrey D. Ullman e Jennifer Widom, *Database Systems: The Complete Book*
- Vanderson Silva, *Banco de Dados* (IFES / e-Tec Brasil, 2011)
- Celso Henrique Poderoso de Oliveira, *SQL: Curso Prático* (Novatec, 2002)

As três últimas são anteriores a boa parte dos produtos atuais. Os fundamentos continuam válidos; o que mudou desde então, e temas pouco cobertos pelas seis (frontend, recuperação de desastres, a maior parte das situações-problema), foi complementado com conhecimento geral da área. O final de cada capítulo indica o que veio de onde. A Feirinha e seus números são fictícios.
