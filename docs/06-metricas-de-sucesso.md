# Métricas de sucesso

## North Star

**Adoções que continuam ativas 90 dias depois**

É o resultado que importa para a ONG e para o animal: um lar que ficou. Uma adoção conta quando a ONG marca o animal como adotado pelo app e, 90 dias depois, ele não voltou.

Por que 90 dias: a literatura e as ONGs relatam devoluções nos primeiros dias (adaptação) e também depois de meses. Noventa dias pegam o período de adaptação sem atrasar demais a leitura do resultado.

## Métrica de resultado principal

**Taxa de devolução em 90 dias** = animais devolvidos em até 90 dias ÷ adoções concluídas no período

| | Valor |
| --- | --- |
| Linha de base | Ainda não existe dado local. A referência externa é de cerca de 1 em cada 3 adotados devolvidos em algum momento (Pets in Town, estimativa não oficial). A linha de base real virá do histórico de 12 meses das ONGs do piloto. |
| Meta do piloto (hipótese) | Taxa de devolução em 90 dias das adoções pelo app **pelo menos 30% menor** que a linha de base das mesmas ONGs |

## Métricas de apoio (funil)

| Etapa | Métrica | Meta do piloto (hipótese) |
| --- | --- | --- |
| Ativação | % de cadastros de quem adota que terminam os dois formulários | ≥ 60% |
| Relevância | % de visualizações do feed que levam a um "Quero adotar" | ≥ 15% |
| Interesse | Interesses (WhatsApp) por semana, por ONG | ≥ 5 |
| Qualidade do match | % de interesses em animais com compatibilidade alta | ≥ 70% |
| Conversão | % de interesses que viram adoção | acompanhar, sem meta no início |
| Animais esquecidos | % das adoções que são de adultos, idosos, doentes ou com deficiência | crescer em relação à linha de base |
| Tempo até a adoção | Mediana de dias entre o cadastro do animal e a adoção | cair em relação à linha de base |

## Métricas do lado da ONG

| Métrica | Por que importa | Meta (hipótese) |
| --- | --- | --- |
| ONGs ativas por mês (pelo menos 1 animal atualizado) | Sem a ONG alimentando o app, o feed morre | 100% das ONGs do piloto |
| Tempo para cadastrar um animal | Voluntários têm pouco tempo | < 5 minutos |
| Animais adotados marcados no app em até 7 dias | O feed não pode mostrar animal que já foi adotado | ≥ 90% |
| Satisfação da ONG (1 a 5) | Ver se o app economiza tempo de triagem | ≥ 4 |

## Guardrails (não podem piorar)

- **Abandono dos formulários:** se passar de 50%, as perguntas estão afastando gente boa.
- **Adoções totais por ONG:** o app não pode diminuir o número de adoções por filtrar demais.
- **Reclamações de privacidade:** zero vazamento de telefone ou respostas para quem não deveria ver.
- **Animais especiais no feed:** a pontuação não pode esconder sistematicamente esses animais.

## Como medir

| Evento | Quando é registrado |
| --- | --- |
| `signup_completed` | Conta criada, com o papel escolhido |
| `form1_completed` / `form2_completed` | Cada formulário enviado |
| `feed_viewed` | Feed aberto, com a quantidade de animais exibidos |
| `pet_dismissed` | "Não tenho interesse" |
| `pet_opened` | "Quero adotar" |
| `interest_sent` | "Me interessei", com a compatibilidade do momento |
| `pet_adopted` | ONG marca como adotado, ligado ao interesse |
| `pet_returned` | ONG registra a devolução, com o motivo |

O evento `pet_returned` não existe na versão atual do app e precisa entrar antes do piloto, com motivos padronizados (comportamento, moradia, dinheiro, saúde, família, outro). Sem ele não dá para medir a North Star.

## Ritmo de acompanhamento

- **Semanal:** funil (ativação, interesse, adoções) e saúde das ONGs.
- **Mensal:** devoluções por coorte, animais esquecidos, conversa com as ONGs.
- **Aos 90 dias da primeira coorte:** leitura da hipótese principal e decisão sobre a Fase 3 (ver [Roadmap](05-roadmap.md)).
