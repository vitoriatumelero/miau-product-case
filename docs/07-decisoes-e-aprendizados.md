# Decisões e aprendizados

## 1. Do "match" para "match + responsabilidade"

**Antes:** a hipótese era que a devolução vinha da incompatibilidade entre o estilo de vida e o animal. O app seria um filtro de preferências.

**O que mudou:** uma ONG discordou. Para ela, a devolução é questão de responsabilidade, e processos rápidos demais estimulam a adoção por impulso. As outras ONGs já faziam perguntas sobre moradia, dinheiro e mudança.

**Decisão:** o app passou a ter dois formulários com papéis diferentes. O primeiro (preferências) ordena o feed. O segundo (responsabilidade) não esconde animais; ele vai para a ONG avaliar a pessoa. O app também deixa de ser "rápido a qualquer custo". Algum atrito antes da adoção é intencional.

## 2. A ONG continua decidindo

**Opção descartada:** aprovação automática ou pontuação de quem adota.

**Decisão:** o MiAu aproxima e organiza, mas a ONG aprova. O contato acontece no WhatsApp, onde as ONGs já trabalham, em vez de um chat próprio. Isso reduz o esforço de adoção do app pelas ONGs e o custo de desenvolvimento.

## 3. "Preferência" é diferente de "necessidade"

**Problema:** filtros rígidos podem esvaziar o feed e esconder justamente os animais que mais precisam de lar.

**Decisão:** cada pessoa indica se os itens marcados são necessidade ou só preferência. Necessidade vira restrição, preferência vira pontuação. Animais especiais ganham bônus quando a pessoa diz que aceita.

## 4. Perguntas vindas do campo

Várias perguntas do app vieram direto das ONGs, não da literatura:

- "Tem paciência com o período de adaptação?", a partir do caso de uma cachorra ativa no lar temporário e quieta na casa nova, devolvida duas vezes.
- Crianças pequenas ou idosos em casa, filhote ativo ou adulto calmo, aceita animal especial ou idoso: vieram do feedback do protótipo.

## 5. Tecnologia: três tentativas

| Versão | Tecnologia | Por que mudou |
| --- | --- | --- |
| Protótipo (2023) | Adalo (no-code) | Rápido para validar, mas não permitia programar o algoritmo de compatibilidade |
| Primeira versão com código (2023) | Python + Kivy/KivyMD + Firebase | Ruim para um app que precisa rodar bem no celular de qualquer pessoa sem instalação; ficou parada |
| Retomada (2026) | Next.js + TypeScript + Firebase | Web mobile-first, sem instalação, fácil de compartilhar por link no Instagram das ONGs; o algoritmo fica num módulo testável |

**Aprendizado:** o protótipo no-code foi a decisão certa para a fase de descoberta. Validou a ideia com as ONGs em semanas, antes de qualquer código.

## 6. O que eu faria diferente

- **Falar com quem adota desde o início.** Toda a visão dessa pessoa veio das ONGs, e essa é a maior lacuna da pesquisa.
- **Pedir dados de devolução logo no começo.** Sem a linha de base, é impossível provar o impacto. Agora isso entra antes do piloto.
- **Forçar a priorização na pesquisa.** Pedir para as ONGs escolherem "todas as funções importantes" fez todas empatarem com 4 de 4. Teria sido melhor pedir para ordenar ou distribuir 100 pontos.
