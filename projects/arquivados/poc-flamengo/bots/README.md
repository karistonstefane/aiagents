# Bots do time POC - Flamengo (arquivado)

Instruções e perfis copiados em **2026-12-08**, antes da exclusão dos bots, para recriá-los iguais. Os ids abaixo são dos bots **originais** e deixam de valer depois da exclusão.

| Papel | Nome do bot | Id original | Instrução | Aparência |
|---|---|---|---|---|
| Gerente | Gerente - Flamengo | `07845685-b0fc-4e14-9172-6fbcbffad9e4` | [`gerente.md`](./gerente.md) | blob |
| Designer | Designer - Flamengo | `caa5c1be-e8ab-4af5-87f4-e0b712573873` | [`designer.md`](./designer.md) | star |
| Dev de tema | Dev - Flamengo Tema | `47eef875-24b3-46c8-8e51-301dbedf27ae` | [`dev-tema.md`](./dev-tema.md) | tablet, green |
| Dev de app | Dev - Flamengo App | `bbedd8ad-7494-47c1-adb1-7e88b0124d11` | [`dev-app.md`](./dev-app.md) | não informado |
| Revisor de tema | Revisor - Flamengo Tema | `fc583d6b-0845-4adf-a958-002623d0bcef` | [`revisor-tema.md`](./revisor-tema.md) | wedge, orange |
| Revisor de app | Revisor - Flamengo App | `86495b45-1108-4b8d-acd7-4cfd38afd6eb` | [`revisor-app.md`](./revisor-app.md) | não informado |

A descrição completa de cada perfil está em [`perfis.json`](./perfis.json).

## Atenção antes de recriar

- **As instruções são da versão de 2026-11-24**, quando a POC era um repositório único `checkstore/poc-flamengo` com `app/` e `theme/`, e as tarefas iam na `CKS-2623`. Em 2026-11-25 o repositório foi separado em `checkstore/poc-flamengo-tema` e `checkstore/poc-flamengo-app` (em `C:\Users\Kariston\projects\flamengo-poc\`), e a tarefa da POC passou a ser a `CKS-2638`. Antes de recriar, atualize nas instruções e nas descrições a parte de repositório e Jira, conforme [`../poc-flamengo.md`](../poc-flamengo.md).
- As descrições apontam para `/home/box/aiagents-bots/poc-flamengo/<papel>.md`. Ao recriar, guarde as instruções nesse caminho (ou ajuste o caminho na descrição).
- Os ids dos colegas citados nas instruções e nas descrições mudam com a recriação.
