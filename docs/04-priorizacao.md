# Priorização

Na pesquisa, todas as funções receberam voto de todas as ONGs (4 de 4). Por isso, a ordem não podia vir da preferência declarada. Usei dois métodos:

- **RICE**, para comparar as funcionalidades pelo impacto no problema principal (devolução).
- **MoSCoW**, para fechar o que entra no MVP.

## RICE

**Fórmula:** (Alcance × Impacto × Confiança) ÷ Esforço

| Critério | Como foi estimado |
| --- | --- |
| **Alcance** | Pessoas impactadas por trimestre em um piloto com 3 ONGs de uma cidade (hipótese: 300 pessoas interessadas em adotar e 3 ONGs com 15 voluntários) |
| **Impacto** | 3 = enorme, 2 = alto, 1 = médio, 0,5 = baixo, 0,25 = mínimo, olhando principalmente para a redução de devoluções |
| **Confiança** | 100% = evidência forte da pesquisa, 80% = evidência parcial, 50% = hipótese |
| **Esforço** | Pessoa-semana para uma pessoa desenvolvendo |

> Os números são estimativas para comparar uma função com a outra, não previsões.

| # | Funcionalidade | Alcance | Impacto | Confiança | Esforço | **RICE** |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 1 | Formulário 2: responsabilidade, visto pela ONG | 300 | 3 | 100% | 1,5 | **600** |
| 2 | Contato pelo WhatsApp com interesse registrado | 300 | 2 | 100% | 1 | **600** |
| 3 | Formulário 1: preferências | 300 | 2 | 80% | 1,5 | **320** |
| 4 | Feed por compatibilidade com motivos do match | 300 | 3 | 80% | 3 | **240** |
| 5 | Cadastro de animal + ficha técnica (FORM.PET) | 300 | 2 | 100% | 2,5 | **240** |
| 6 | Lista de interessados para a ONG | 200 | 2 | 100% | 2 | **200** |
| 7 | Filtro de animais especiais, doentes e idosos | 150 | 1 | 80% | 1 | **120** |
| 8 | Doações (Pix e itens) | 300 | 0,5 | 80% | 1 | **120** |
| 9 | Refazer formulários e recalcular o feed | 100 | 1 | 50% | 1 | **50** |
| 10 | Perdidos e encontrados | 200 | 0,25 | 50% | 2 | **12,5** |
| 11 | Campanhas e eventos | 200 | 0,25 | 50% | 2 | **12,5** |

### Leitura

- **Os formulários e o WhatsApp vêm na frente.** São baratos e atacam diretamente as duas causas da devolução. O WhatsApp tem confiança alta porque as ONGs já trabalham por lá.
- **O feed por compatibilidade é o coração do produto, mas é caro.** Ele fica no MVP, porém numa primeira versão com regras simples, e os pesos são ajustados depois.
- **Doação tem pouco impacto na devolução, mas é uma dor real das ONGs** (dinheiro apareceu em 2 de 5). Entra logo depois do MVP, porque é barata e ajuda a ONG a querer ficar no app.
- **Perdidos e campanhas são úteis para a comunidade, mas não mexem no problema principal.** Ficam para depois.

## MoSCoW (escopo do MVP)

### Must have: sem isso, o MVP não testa a hipótese
- Cadastro, login, recuperação de senha e escolha de papel
- Perfil de quem adota
- Formulário 1 (preferências) e Formulário 2 (responsabilidade)
- Perfil da ONG
- Cadastro do animal e ficha técnica
- Feed por compatibilidade, com "Quero adotar" e "Não tenho interesse"
- Perfil do animal e botão de WhatsApp com interesse registrado
- Lista de interessados para a ONG
- Marcar como adotado
- Regras de acesso e privacidade dos dados (LGPD)

### Should have: logo depois do MVP
- Filtro de animais especiais, com doença crônica ou idosos
- Tela de doações (Pix e itens)
- Editar perfil e refazer os formulários

### Could have: se houver tempo e sinal de uso
- Campanhas e eventos
- Perdidos e encontrados
- Acompanhamento depois da adoção (mensagem em 7 e 30 dias)

### Won't have (agora)
- Pagamentos dentro do app
- Chat próprio (o WhatsApp resolve)
- App nativo nas lojas
- Ranking de ONGs ou avaliação de quem adota
- Outras cidades antes de validar o piloto
