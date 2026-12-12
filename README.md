# MiAu: case de produto

<img src="assets/logomiau.png" alt="Logo do MiAu" width="96" align="right">

MiAu é um app que conecta ONGs de proteção animal a pessoas que querem adotar. A ideia central é cruzar o estilo de vida de quem adota com as necessidades reais de cada animal, para que menos animais voltem para o abrigo depois da adoção.

Este repositório não tem código. Ele reúne o trabalho de produto por trás do app: a pesquisa com as ONGs, quem são os usuários, o que precisa ser construído, em que ordem e como saber se funcionou.

O app está sendo desenvolvido em [vitoriatumelero/appmiau](https://github.com/vitoriatumelero/appmiau).

## O problema em uma frase

ONGs gastam meses cuidando de um animal, entregam para adoção e recebem ele de volta dias ou anos depois, quase sempre porque a pessoa não sabia (ou não perguntou) como era a rotina e o comportamento do animal.

## Como o case está organizado

| Documento | O que tem |
| --- | --- |
| [Pesquisa com usuários](docs/01-pesquisa-com-usuarios.md) | Como a pesquisa foi feita com ONGs da Serra Gaúcha, o que elas disseram e os principais aprendizados |
| [Personas](docs/02-personas.md) | Três personas construídas a partir da pesquisa: a ONG, quem adota e o ativista |
| [PRD](docs/03-prd.md) | Objetivo, escopo, requisitos funcionais e não funcionais, regras do algoritmo de compatibilidade |
| [Priorização](docs/04-priorizacao.md) | RICE para as funcionalidades e MoSCoW para fechar o escopo do MVP |
| [Roadmap](docs/05-roadmap.md) | Fases do produto, do MVP até a expansão |
| [Métricas de sucesso](docs/06-metricas-de-sucesso.md) | North Star, métricas de apoio, guardrails e como medir |
| [Decisões e aprendizados](docs/07-decisoes-e-aprendizados.md) | O que mudou no caminho e por quê |

## Linha do tempo

- **Abr–ago 2023:** pesquisa com ONGs de Caxias do Sul e região, três rodadas de formulário e conversas por WhatsApp e Instagram.
- **2023:** protótipo no-code (Adalo) validado com as ONGs e apresentado na 11ª Mostra Científica e Tecnológica do CETEC UCS.
- **2023:** primeira tentativa de app com código, em Python + Kivy, interrompida.
- **Dez 2026:** retomada do produto, agora com Next.js + Firebase, e esta documentação.

## Meu papel

O projeto nasceu como trabalho de pesquisa em grupo, com Amanda Nayane Rosa Collaziol e Laura Pierezan Vicenzi, orientado pelo professor Gustavo Rubbo Siqueira. Participei da pesquisa com as ONGs, da definição das funções e do protótipo. Hoje conduzo sozinha a retomada: a revisão do produto, estes documentos e o desenvolvimento do app.

## Limites deste case

A pesquisa foi pequena: 5 ONGs participaram em alguma etapa, e as rodadas de formulário tiveram entre 3 e 4 respostas. Ela serve para entender o problema e validar a direção, não para tirar conclusões estatísticas. Os números de RICE e as metas de métricas são estimativas e estão marcados como hipóteses onde aparecem.
