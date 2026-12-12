# PRD: MiAu

| | |
| --- | --- |
| **Produto** | MiAu, app de adoção responsável |
| **Responsável** | Vitória Tumelero |
| **Status** | MVP em desenvolvimento |
| **Plataforma** | Web mobile-first (Next.js + Firebase) |
| **Última revisão** | dezembro de 2026 |

## 1. Contexto

ONGs de proteção animal reportam a devolução de animais adotados como um dos seus maiores problemas. A pesquisa com ONGs da Serra Gaúcha ([detalhes](01-pesquisa-com-usuarios.md)) mostrou duas causas que se somam:

1. **Escolha pela aparência e por impulso.** A pessoa escolhe pela foto e descobre depois que o comportamento, a energia ou os cuidados do animal não cabem na rotina dela.
2. **Falta de preparo e responsabilidade.** Moradia que não permite animais, falta de dinheiro para veterinário, nenhuma paciência com o período de adaptação.

Hoje as ONGs tentam resolver isso com conversas e termos de adoção manuais, pelo WhatsApp, o que ocupa o tempo de voluntários que já estão sobrecarregados.

## 2. Objetivo

Diminuir a devolução de animais adotados por meio de ONGs, ajudando quem quer adotar a escolher um animal compatível com a própria vida e ajudando a ONG a conhecer essa pessoa antes de entregar o animal.

### Objetivos secundários
- Dar visibilidade a animais com menor chance de adoção (adultos, idosos, doentes crônicos, com deficiência).
- Abrir um canal de doações (Pix e itens) para as ONGs.
- Centralizar campanhas, eventos e animais perdidos da região.

### Fora do objetivo
- Substituir a decisão da ONG. O app recomenda, a ONG aprova.
- Processar pagamentos. O app só mostra a chave Pix.
- Venda de animais ou anúncios de criadores.

## 3. Usuários

| Persona | Papel | Detalhe |
| --- | --- | --- |
| ONG | Cadastra animais, avalia interessados, recebe doações | [Cláudia](02-personas.md#1-cláudia-voluntária-que-coordena-uma-ong) |
| Quem adota | Responde os formulários, vê animais compatíveis, demonstra interesse | [Lucas](02-personas.md#2-lucas-quer-adotar-pela-primeira-vez) |
| Comunidade | Publica perdidos e encontrados, acompanha campanhas | [Marta](02-personas.md#3-marta-ativista-independente) |

## 4. Histórias de usuário

**Quem adota**
- Como pessoa que quer adotar, quero responder uma vez sobre minha rotina e minhas preferências para ver primeiro os animais que combinam comigo.
- Como pessoa que quer adotar, quero entender por que um animal combina comigo para decidir com mais segurança.
- Como pessoa que quer adotar, quero falar com a ONG pelo WhatsApp com um clique quando me interessar por um animal.
- Como pessoa que quer adotar, quero dispensar animais que não me interessam para não vê-los de novo.

**ONG**
- Como ONG, quero cadastrar um animal com foto, personalidade e saúde pelo celular em poucos minutos.
- Como ONG, quero ver quem se interessou por cada animal, com as respostas de responsabilidade, antes de responder a mensagem.
- Como ONG, quero marcar um animal como adotado para ele sair da vitrine.
- Como ONG, quero mostrar minha chave Pix e o endereço para doações.

**Comunidade**
- Como pessoa da comunidade, quero publicar um animal perdido ou encontrado com foto e bairro.
- Como pessoa da comunidade, quero ver as campanhas e feiras de adoção da região.

## 5. Requisitos funcionais

### 5.1 Conta e entrada
| ID | Requisito | Prioridade |
| --- | --- | --- |
| RF01 | Cadastro com nome, e-mail válido e senha (mínimo de 6 caracteres) | Must |
| RF02 | Login, recuperação de senha por e-mail e sessão persistente | Must |
| RF03 | Tela de boas-vindas que explica o app em 5 passos e pede o papel: "Quero adotar" ou "Cuido de ONG" | Must |
| RF04 | Quem já tem perfil vai direto para a área dele | Must |

### 5.2 Quem adota
| ID | Requisito | Prioridade |
| --- | --- | --- |
| RF05 | Perfil com nome, foto, WhatsApp e bio, visível só para as ONGs | Must |
| RF06 | Formulário 1, preferências: castrado e vacinado, sem doença, sem alergia, ativo e brincalhão, porte (P/M/G com detalhe), pouco pelo, fase de vida (filhote ativo ou adulto/idoso calmo), aceita animal especial ou idoso | Must |
| RF07 | Opção "é só preferência, não é necessidade", que transforma os filtros rígidos em pontuação | Must |
| RF08 | Formulário 2, responsabilidade: aluguel e permissão do proprietário, mudança, condição financeira, segurança da casa (portão, telas), paciência com adaptação, crianças pequenas ou idosos em casa, motivo que faria devolver | Must |
| RF09 | Feed de animais ordenado por compatibilidade, com selo de afinidade e os motivos do match | Must |
| RF10 | Ações "Quero adotar" (abre o perfil) e "Não tenho interesse" (esconde o animal, de forma persistente) | Must |
| RF11 | Perfil do animal com foto, idade, porte, personalidade, saúde e dados da ONG | Must |
| RF12 | Botão "Me interessei" que abre o WhatsApp da ONG com mensagem pronta e registra o interesse | Must |
| RF13 | Filtro rápido para animais especiais, com doença crônica ou idosos | Should |
| RF14 | Editar perfil e refazer os formulários, com o feed recalculado | Should |

### 5.3 ONG
| ID | Requisito | Prioridade |
| --- | --- | --- |
| RF15 | Perfil da ONG: nome, WhatsApp, redes sociais, endereço para doações, chave Pix e logo | Must |
| RF16 | Painel com a lista dos animais da ONG e atalhos | Must |
| RF17 | Cadastro do animal: nome, foto, espécie, porte, faixa etária, nível de energia, pelagem e descrição | Must |
| RF18 | Ficha técnica (FORM.PET): castração, vacinas, doenças, alergias, remédios, SRD, deficiência e observações | Must |
| RF19 | Editar animal e marcar como adotado | Must |
| RF20 | Lista de interessados por animal, com perfil e resumo do formulário de responsabilidade | Must |

### 5.4 Módulos de apoio
| ID | Requisito | Prioridade |
| --- | --- | --- |
| RF21 | Doações: lista de ONGs com botão de copiar o Pix e endereço e horário para entrega de itens | Should |
| RF22 | Campanhas e eventos publicados pelas ONGs | Could |
| RF23 | Mural de perdidos e encontrados com foto, bairro, descrição e contato | Could |

## 6. Algoritmo de compatibilidade

O cálculo roda em um módulo isolado e testado (`matching.ts`), em duas etapas:

1. **Restrições.** Se quem adota marcou um item como necessidade (por exemplo, "precisa já ser castrado"), animais que não atendem ficam de fora do feed.
2. **Pontuação.** Itens marcados como "só preferência" e os demais sinais somam pontos ponderados. O resultado vira um percentual de 0 a 100% e um selo (por exemplo, "Combina muito").

| Sinal | Do lado de quem adota | Do lado do animal | Peso inicial (hipótese) |
| --- | --- | --- | --- |
| Energia | Quer ativo ou calmo / tempo para passear | Nível de energia | Alto |
| Fase de vida | Filhote ou adulto/idoso | Faixa etária | Alto |
| Porte | P, M ou G | Porte | Médio |
| Saúde | Aceita doença, alergia, remédio | Ficha técnica | Médio |
| Pelagem | Aceita soltar pelo | Tipo de pelagem | Baixo |
| Especial | Aceita deficiência ou idoso | Deficiência, idade | Bônus quando aceita |
| Casa | Crianças pequenas ou idosos | Personalidade descrita pela ONG | Médio |

Regras de produto:
- O feed sempre mostra **por que** combina ("vocês dois gostam de passear"), não só um número.
- O formulário 2 **não** entra na nota. Ele serve para a ONG avaliar a pessoa, e não para esconder animais dela.
- Os pesos são hipóteses e serão ajustados com dados de adoções concluídas (ver [Métricas](06-metricas-de-sucesso.md)).

## 7. Requisitos não funcionais

| Tema | Requisito |
| --- | --- |
| Uso no celular | Layout pensado primeiro para telas de 360px |
| Acessibilidade | Contraste AA, foco visível, rótulos em todos os campos |
| Privacidade (LGPD) | Telefone e respostas de quem adota visíveis só para as ONGs com as quais a pessoa demonstrou interesse; consentimento no cadastro; exclusão de conta |
| Segurança | Regras do Firestore por papel (quem adota/ONG); a ONG só edita os próprios animais; validação de WhatsApp e entradas |
| Desempenho | Feed carregando em menos de 2 s numa conexão 4G |
| Tom | Português acolhedor, sem julgar quem quer adotar |

## 8. Fluxo principal

```
Cadastro → Boas-vindas → "Quero adotar"
  → Perfil → Formulário 1 (preferências) → Formulário 2 (responsabilidade)
  → Feed por compatibilidade → Perfil do animal → "Me interessei"
  → WhatsApp da ONG (mensagem pronta) + interesse registrado
  → ONG vê o interessado com o resumo do formulário → decide a adoção
```

## 9. Riscos e premissas

| Risco | Mitigação |
| --- | --- |
| ONGs não atualizam os cadastros e o feed fica desatualizado | Cadastro rápido pelo celular, lembrete para marcar como adotado |
| Formulários longos fazem a pessoa desistir | Dividir em etapas com barra de progresso, medir o abandono por etapa |
| Quem adota responde o que "parece certo" | O formulário 2 é revisado por uma pessoa da ONG, não serve como filtro automático |
| A compatibilidade não reduz devoluções (contraponto de uma ONG) | Medir devoluções por coorte e manter a triagem de responsabilidade como pilar |
| Poucas ONGs no início deixam o feed vazio | Lançar com 2 ou 3 ONGs parceiras de uma única cidade |

## 10. Perguntas em aberto

- A ONG deve poder definir requisitos mínimos por animal (por exemplo, "só para casa com quintal")?
- Mostrar o percentual de compatibilidade ou só o selo? Um número baixo pode afastar animais especiais.
- Vale ter um acompanhamento depois da adoção (mensagem em 7 e 30 dias)?
