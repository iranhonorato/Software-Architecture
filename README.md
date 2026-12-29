# Arquitetura e Engenharia de Software

### Arquitetura de software explicada passo a passo

Este livro acompanha um único sistema, a **Feirinha**, uma loja online de produtores locais. Ele começa em um servidor e cresce até virar um sistema distribuído. Cada capítulo resolve um problema deixado pelo anterior e termina com o problema seguinte.

Para quem é: pessoas que programam um pouco e querem entender como sistemas inteiros são construídos.

## Por onde começar

- **[Sumário e guia de leitura](docs/SUMARIO.md):** a ordem dos 51 capítulos, rotas por objetivo e o índice de situações-problema.
- **[Capítulo 1](docs/01-o-que-e-arquitetura.md):** se preferir ir direto.
- **[Glossário](docs/glossario.md):** para consulta.

| Parte | Capítulos | Assunto |
|---|---|---|
| I – Antes de construir | 1 a 3 | Requisitos, atributos de qualidade, trade-offs, ADRs |
| II – As peças | 4 a 7 | Requisição, frontend, backend, banco |
| III – O banco de dados por dentro | 8 a 14 | Modelagem, SQL, transações, índices, planos, recuperação |
| IV – O código por dentro | 15 a 27 | Monólito, domínio, módulos, princípios de design, design patterns, estilos de uma unidade só, documentação |
| V – Crescer sem cair | 28 a 37 | Medição, custos, escala, cache, réplicas, partições, consistência, análise, o monólito no limite |
| VI – Preparar a distribuição | 38 a 42 | Operação, segurança e privacidade, APIs, testes e contratos, falhas de rede |
| VII – Dividir para continuar | 43 a 51 | Eventos, serviços, migração, sagas, estilos distribuídos, como escolher |

Crescer, aqui, não é sinônimo de adotar microsserviços: a Parte V inteira acontece sem dividir o programa.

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

Os capítulos 18 a 25, sobre design patterns, não vêm dessas seis obras. Seguem os nomes e definições dos catálogos clássicos da área (*Design Patterns*, de Gamma, Helm, Johnson e Vlissides, e *Patterns of Enterprise Application Architecture*, de Martin Fowler), explicados a partir de conhecimento geral. O mesmo vale para a maior parte dos capítulos 2, 3, 16, 27, 29, 38 a 41 e 45 (requisitos, decisões, domínio, documentação, custos, operação, segurança, APIs, testes e migração).

As três de bancos de dados são anteriores a boa parte dos produtos atuais. Os fundamentos continuam válidos; o que mudou desde então, e temas pouco cobertos pelas seis (frontend, recuperação de desastres, a maior parte das situações-problema), foi complementado com conhecimento geral da área. O final de cada capítulo indica o que veio de onde. A Feirinha e seus números são fictícios.
