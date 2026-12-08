---
produto: "devstudio-factory-actions-proof"
repositorio: "rafaexcf/devstudio-factory-actions-proof"
molde: nenhum
nivel: 1
merge_publica: a_confirmar
etapa_atual: idear
situacao: em_andamento
aguardando: null
atualizado: 2026-12-08
---

# Estado na fábrica

Este arquivo diz em que ponto da esteira o produto está e quanta autonomia os agentes têm nele.
O cabeçalho acima é lido por máquinas: mantenha os nomes dos campos e use só os valores previstos
em `docs/ARQUITETURA.md` do repositório da fábrica. Toda receita lê este arquivo antes de
trabalhar e o atualiza ao terminar, no mesmo commit do trabalho.

## Nível e publicação

| Campo | Valor | Evidência | Confirmado por | Data |
|---|---|---|---|---|
| Nível | 1 | Sugestão do agente aceita pelo dono (`docs/niveis-sugeridos-2026-12-06.md` da Fábrica: README: só jobs sintéticos, sem código, segredo ou deploy), na entrevista de 2026-12-08 no Claude Code, registrada em `rafael/autonomia.md` do SecondBrain (seção "Respostas de Rafael", PR rafaexcf/SecondBrain#81) | Rafael (dono) | 2026-12-08 |
| Merge publica sozinho | a confirmar | A tabela de níveis diz "não", mas há sinal de hospedagem (Leituras do GitHub em 2026-12-08 na `pilot`: check-runs github-actions; workflow com gatilho automático receipt-proof.yml (push)). Pela regra "Quando mesclar não publica", fica a confirmar até o dono decidir | — | — |

Nível: `1` Laboratório (sem usuários reais), `2` No ar (tem usuários; sem dinheiro real nem dado
sensível), `3` Crítico (pagamento real, dado de saúde, financeiro ou de governo, ou cliente com
contrato). Enquanto estiver `a confirmar`, o produto é tratado como nível 3. Quem confirma ou
muda o nível é o dono; produto criado pela fábrica nasce `a confirmar`, o agente sugere o nível
com a evidência e o dono confirma (baixar o nível é decisão dele: o merge só passa com a
aprovação registrada).

"Merge publica sozinho" diz se mesclar na branch principal já põe a versão em produção (`sim`
ou `não`). Enquanto estiver `a confirmar`, vale `sim`: o merge é tratado como publicação. Em
produto que já existia, `não` só entra com uma das provas de "Quando mesclar não publica" (regras
comuns da fábrica); não achar `vercel.json` não é prova.

## Etapas

| # | Etapa | Situação | Início | Fim | Evidência |
|---|---|---|---|---|---|
| 1 | Idear | não iniciada | — | — | — |
| 2 | PRD | não iniciada | — | — | — |
| 3 | Especificar | não iniciada | — | — | — |
| 4 | Construir | não iniciada | — | — | — |
| 5 | Publicar | não iniciada | — | — | — |
| 6 | Lançar | não iniciada | — | — | — |

Situações possíveis: `não iniciada`, `em andamento`, `aguardando aprovação`, `bloqueada`,
`concluída` (feita pela fábrica, com os arquivos da etapa no repositório) e `dispensada` (não se
aplica, ou veio pronta de antes da fábrica; o motivo ou a evidência vai na última coluna). A
linha da etapa atual tem de combinar com o campo `situacao` do cabeçalho.

## Portões

| Portão | Decisão | Quem | Data | Onde foi dada |
|---|---|---|---|---|
| P1 Ideia e plano de negócio | pendente | — | — | — |
| P2 Publicação em produção | pendente | — | — | — |
| P3 Gastar e postar | pendente | — | — | — |

Decisões possíveis: `pendente`, `aprovado`, `aprovado com mudanças`, `recusado`, `dispensado`
(P1 e P2 de produto que já existia, ou já estava no ar, quando entrou na fábrica) e, só para o
P2, `automático` (rodada de publicação liberada pela política, nos níveis 1 e 2, com o recibo na
última coluna). A primeira publicação de um produto é sempre do dono: `automático` só vale
depois de uma linha P2 `aprovado` ou `aprovado com mudanças` com o dono como quem, lida da
branch principal (`dispensado` não conta como já publicado). P2 e P3 se repetem:
acrescente uma linha por rodada de publicação e por lote de posts ou anúncios.

## Histórico

<!-- Uma linha por acontecimento, do mais recente para o mais antigo: data, o que aconteceu, link. -->
- 2026-12-08: o arquivo entra só para registrar o nível 1 confirmado pelo dono (PR `agente/claude-code/nivel-fabrica`). O resto do padrão da fábrica (AGENTS.md com o bloco comum, `scripts/verificar`) vem com o roteiro `padronizar`.
