# Roadmap

O roadmap é organizado por fase e por resultado esperado, não por data fixa. Cada fase só avança quando o critério de saída é atingido.

```
 Agora                  Próximo                    Depois                     Futuro
 ─────────────────────  ─────────────────────────  ─────────────────────────  ─────────────────────
 MVP de adoção          Piloto com ONGs             Apoio às ONGs              Escala
 compatível             parceiras                   e comunidade
```

## Fase 0: Descoberta (concluída, 2023)

- Pesquisa com 5 ONGs da Serra Gaúcha
- Protótipo no-code validado: 3 de 3 deram nota 5 de utilidade
- Definição das perguntas de compatibilidade e de responsabilidade

## Fase 1: MVP de adoção compatível (agora)

**Objetivo:** ter o fluxo completo de quem adota e da ONG funcionando de ponta a ponta.

| Fluxo | Entregas |
| --- | --- |
| Base | Arquitetura, identidade visual, Firebase, cadastro, login, boas-vindas |
| ONG | Perfil da ONG, painel, cadastro do animal, ficha técnica, editar e marcar como adotado, lista de interessados |
| Quem adota | Perfil, Formulário 1, Formulário 2 |
| Coração do produto | Algoritmo de compatibilidade testado, feed com selo e motivos, perfil do animal, WhatsApp com interesse registrado |
| Qualidade | Revisões semanais de ponta a ponta, regras de segurança, LGPD |

**Critério de saída:** uma ONG consegue cadastrar 10 animais e uma pessoa consegue ir do cadastro ao WhatsApp em menos de 10 minutos, sem ajuda.

## Fase 2: Piloto (próximo)

**Objetivo:** testar a hipótese com uso real.

- Onboarding de 2 ou 3 ONGs parceiras de uma cidade
- Dados de demonstração e treinamento rápido para voluntários
- Coleta da linha de base: devoluções dos últimos 12 meses em cada ONG
- Instrumentação dos eventos do funil (ver [Métricas](06-metricas-de-sucesso.md))
- Entrevistas com quem adotou pelo app, aos 30 e 90 dias
- Ajuste dos pesos do algoritmo com os primeiros dados

**Critério de saída:** pelo menos 30 adoções concluídas pelo app e 90 dias de acompanhamento da primeira coorte.

## Fase 3: Apoio às ONGs e comunidade (depois)

- Filtro e destaque de animais especiais, com doença crônica e idosos
- Tela de doações (Pix e itens físicos)
- Refazer formulários e recalcular o feed
- Campanhas e eventos
- Perdidos e encontrados
- Acompanhamento automático depois da adoção (7 e 30 dias)

**Critério de saída:** as ONGs do piloto continuam usando o app por conta própria por 3 meses seguidos.

## Fase 4: Escala (futuro)

- Outras cidades da Serra Gaúcha
- Requisitos mínimos definidos pela ONG para cada animal
- Painel de indicadores para cada ONG (tempo até a adoção, devoluções)
- Avaliar o app nas lojas (PWA ou nativo), conforme o uso

## O que pode mudar o roadmap

| Sinal | Decisão |
| --- | --- |
| Muita gente abandona os formulários | Encurtar, dividir em etapas, perguntar só o essencial antes do feed |
| ONGs não atualizam os animais | Priorizar lembretes e um cadastro ainda mais rápido antes da Fase 3 |
| Devolução não cai na coorte do app | Reforçar a triagem de responsabilidade e o acompanhamento depois da adoção, em vez de investir mais no match |
| Doações movimentam as ONGs | Antecipar a tela de doações |
