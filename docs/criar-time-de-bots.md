# Passo a passo: criar um time de bots

> Padrão único para criar (ou completar) um time de bots da Checkstore. Siga na ordem e marque o checklist do fim. Decisão do Kariston (2026-12-08): **todo time de bots nasce com os seus arquivos no `aiagents`**, inclusive o arquivo de arquitetura, para termos uma memória física do projeto.
>
> **Este repositório é público.** Nunca coloque senhas, tokens, senhas de preview, chaves de API, `machineId` nem outras credenciais em nenhum arquivo.

## 1. Papéis do time

| Papel | Bot | Quando existe | O que faz | Instrução base |
|---|---|---|---|---|
| Gerente | `Gerente - <Cliente>` | sempre | Monitora o Jira do projeto ("Para fazer", atribuídas ao Kariston) e envia cada tarefa nova ao Mestre. Não atua em código. | `roles/gerente.md` |
| Designer | `Designer - <Cliente>` | `designer: sim` | Com Figma, traduz o arquivo em "Diretrizes de design"; sem Figma, analisa o tema e propõe um visual coeso. Entrega ao Mestre, nunca direto ao Dev. | `roles/designer.md` |
| Dev | `Dev - <Cliente>` | sempre | Implementa no repositório do projeto, abre o PR, move o Jira para Code Review e pede a revisão. Atualiza a arquitetura num PR separado no `aiagents`. | `roles/dev.md` |
| Revisor | `Revisor - <Cliente>` | `revisor: bot` | Revisa o diff, testa no preview, confere critérios de aceite, diretrizes e arquitetura. Nunca faz merge. | `roles/revisor.md` |

Agentes compartilhados (não são criados por time): **Mestre**, **Especialista Shopify** e **Reportador de Horas** (ver `shared/agentes-compartilhados.md`).

### Variantes já usadas

- **Tema** (ex.: Tema - Race Tech): Gerente, Designer, Dev e Revisor.
- **App com revisão no GitHub** (ex.: App - Mueller e Hercules): Gerente, Designer e Dev. Com `revisor: github` **não** se cria bot Revisor; o Dev pede review a `revisor_github`, e quem faz o deploy está em `deploy`.
- **POC com app e tema** (ex.: POC - Flamengo): um Gerente e um Designer, e um par Dev + Revisor por frente (`Dev - <Cliente> Tema`, `Revisor - <Cliente> Tema`, `Dev - <Cliente> App`, `Revisor - <Cliente> App`). No `registry.json`, os papéis viram `dev_tema`, `revisor_tema`, `dev_app`, `revisor_app`, e `review.pairs` diz qual Revisor revisa qual Dev.
- **Sem projeto Jira próprio** (ex.: POCs): o Gerente não tem filtro de monitoramento; acompanha as tarefas que o Mestre indicar (ex.: tarefas `CKS-…`) e registra isso em `jira_note` no `registry.json`.

## 2. Fluxo de uma tarefa (vale para todo time)

```
Gerente ─▶ Mestre (refina, lê a arquitetura, consulta o Especialista)
              │
              ▼
         Kariston valida ("apta a iniciar") ─── sem aprovação, nada segue
              │
              ├─▶ Designer (só se houver impacto visual e designer: sim) ─▶ Diretrizes ─▶ Mestre
              │                                    (sem Figma: Kariston aprova as diretrizes)
              ▼
             Dev ─▶ PR no repositório do projeto + Jira em Code Review
              │      (+ PR separado no aiagents se a arquitetura mudou)
              ▼
         Revisor (bot) ou revisor_github ─▶ resultado ao Mestre
              │
              ▼
         Kariston faz o merge (sempre manual) ─▶ Dev move o Jira para Q/A
```

Detalhes em `shared/workflow.md`. Regras fixas: merge só pelo Kariston; deploy só por quem está em `deploy` e só quando o Kariston pedir; nada de credenciais em repositório ou mensagem entre bots.

## 3. Arquivos obrigatórios de um time

| # | Arquivo | Template | Conteúdo |
|---|---|---|---|
| 1 | `projects/<slug>.md` | `templates/project.md` | Identificação, loja, repositório, Revisão, Design, Arquitetura, Jira (filtro e tarefas de reunião), contatos, convenções, regras específicas, pendências. Entra na instrução dos bots. |
| 2 | `projects/<slug>.arquitetura.md` | `templates/arquitetura.md` | Visão geral, stack, integrações, apps/extensões, dados, módulos, decisões, armadilhas, histórico. Lido sob demanda (não entra na instrução). |
| 3 | Entrada em `registry.json` | `templates/registry-entrada.json` | Nome, arquivos, Jira, `review`, `design`, `architecture` e os ids dos bots. |
| 4 | Linha no `README.md` | — | Arquivos na árvore de **Estrutura** e uma linha na tabela de **Times**. |

Também existe, fora do repositório (no computador do Mestre), a instrução composta de cada bot. Ela é gerada a partir dos arquivos acima e segue `templates/instrucao-bot.md`; não é versionada aqui.

`<slug>` segue `<tipo>-<cliente>` em minúsculas, sem acento e com hífen: `tema-race-tech`, `app-mueller-hercules`, `poc-elettromec`.

## 4. Passo a passo

### 4.1 Levantar os dados (Mestre com o Kariston)

Antes de escrever qualquer arquivo, confirme com o Kariston (perguntas fechadas, de confirmação):

- nome do time e tipo (Tema, App, POC);
- loja(s) `*.myshopify.com`, domínio, tema base ou stack, plano (Plus ou não);
- repositório GitHub, pasta local em `C:\Users\Kariston\projects\<pasta>` e branch base;
- projeto Jira (prefixo) e filtro do Gerente, ou as tarefas a acompanhar se não houver projeto; tarefas de reuniões externas e internas;
- Revisão: `revisor: bot | github`, `revisor_github`, `deploy`;
- Design: `designer: sim | não`, `figma`;
- contatos (GP, cliente);
- regras específicas já decididas.

O que não for confirmado fica como `A CONFIRMAR` (arquivo do projeto) ou `não informado` (arquitetura). Não invente.

### 4.2 Criar os arquivos no `aiagents`

1. Parta da `main` atualizada e crie a branch `docs/<slug>-novo-time`.
2. Copie `templates/project.md` para `projects/<slug>.md` e preencha.
3. Copie `templates/arquitetura.md` para `projects/<slug>.arquitetura.md` com o que já se sabe do repositório (leia o repositório: base, estrutura, apps, metafields). Registre na tabela de decisões as decisões do Kariston que já existem.
4. Acrescente a entrada do time **no fim** de `projects` em `registry.json`, a partir de `templates/registry-entrada.json`. Ids em `null` até os bots existirem. Com `revisor: github`, sem `bots.revisor`; com `designer: não`, sem `bots.designer`. Confira que o JSON continua válido (`python -m json.tool registry.json`).
5. Atualize o `README.md`: árvore de **Estrutura** e tabela de **Times**.
6. Abra o PR no `aiagents` com o modelo de `templates/pr-novo-time.md`. **Não faça merge**: o merge é do Kariston.

### 4.3 Criar os bots (Mestre, depois do merge)

1. Para cada papel, componha a instrução na ordem do README (`shared/workflow.md` → `shared/idioma-e-tom.md` → `shared/agentes-compartilhados.md` → `roles/<papel>.md` → `projects/<slug>.md`), seguindo `templates/instrucao-bot.md`. Guarde em `/home/box/aiagents-bots/<slug>/<papel>.md`.
2. Crie os bots com os nomes `<Papel> - <Cliente>`. A descrição do perfil segue o modelo de `templates/instrucao-bot.md` e aponta para o arquivo da instrução completa.
3. Guarde os ids em `/home/box/aiagents-bots/<slug>/ids.json` e preencha os ids no `registry.json` num **PR de acompanhamento** no `aiagents` (ou no mesmo PR, se os bots forem criados antes do merge).
4. Faça o teste de ponta a ponta: o Gerente lê o Jira; o Dev localiza o repositório local; o Revisor acessa um PR (ou o Dev confirma que consegue pedir review ao `revisor_github`); o Designer lê o Figma ou o tema.
5. O Gerente só começa a monitorar o Jira (e rotinas) quando o Mestre liberar.

### 4.4 Manter

- Mudou algo no `aiagents` (merge na `main`)? O Mestre recompõe a instrução dos bots afetados e registra o commit em `synced_commit` no `registry.json` (ver **Sincronização** no README).
- A arquitetura é atualizada pelo Dev, no mesmo ciclo do PR de desenvolvimento, num PR separado no `aiagents`.
- Time encerrado (ex.: POC que acabou): registre o encerramento em **Pendências conhecidas** do arquivo do projeto e no **Histórico** da arquitetura. Se o Kariston decidir que o time não volta, arquive (4.5).

### 4.5 Arquivar um time

Arquivar = guardar tudo o que é preciso para recriar os bots iguais e depois excluí-los. Detalhes em `projects/arquivados/README.md`.

1. Confirme com o Kariston que o time será arquivado.
2. Num PR no `aiagents` (branch `docs/arquivar-<slug>`):
   - mova `projects/<slug>.md` e `projects/<slug>.arquitetura.md` para `projects/arquivados/<slug>/` (`git mv`) e marque os dois como arquivados, com a data;
   - copie a instrução completa de cada bot (`/home/box/aiagents-bots/<slug>/<papel>.md`) para `projects/arquivados/<slug>/bots/<papel>.md`;
   - grave em `projects/arquivados/<slug>/bots/perfis.json` o nome, a descrição e a aparência de cada bot, e liste nome e id em `bots/README.md`, com o que estiver desatualizado nas instruções;
   - no `registry.json`: `status: "arquivado"`, `archived_at`, `archive_dir` e os novos caminhos de `file` e `architecture`; os ids ficam como registro;
   - no README: tire o time da tabela de **Times**, inclua em **Times arquivados** e atualize a árvore; inclua o time na tabela de `projects/arquivados/README.md`.
3. Antes de abrir o PR, confira que não há credenciais, tokens, senhas, machineId nem e-mails de cliente nos arquivos copiados (o repositório é público).
4. **Não faça merge e não exclua bots.** Depois do merge, o Kariston exclui os bots do time (o Mestre informa a lista com nome e id).

## 5. Regra do PR separado no `aiagents`

- **Toda** mudança no `aiagents` (time novo, arquitetura, regra, ids) vai num PR próprio neste repositório.
- Esse PR **nunca é citado** em PR de desenvolvimento nem em tarefa do Jira: nada de comentário, nota na descrição ou link (regra do Kariston de 2026-11-24). Os links do PR do projeto e do PR do `aiagents` vão só ao Mestre.
- O PR do `aiagents` pode citar o PR de desenvolvimento e a tarefa (o contrário não).
- Só vale o que está na `main`. Branches e PRs abertos não são aplicados aos bots.
- Merge sempre manual, pelo Kariston.

## 6. Checklist do time novo

- [ ] Dados confirmados com o Kariston (4.1)
- [ ] `projects/<slug>.md`
- [ ] `projects/<slug>.arquitetura.md`
- [ ] Entrada em `registry.json` (JSON válido, `architecture` preenchido)
- [ ] `README.md`: árvore de Estrutura e tabela de Times
- [ ] PR no `aiagents` aberto, sem citação em PR ou tarefa de desenvolvimento
- [ ] Merge pelo Kariston
- [ ] Instruções compostas em `/home/box/aiagents-bots/<slug>/`
- [ ] Bots criados com os nomes padrão; ids em `ids.json`
- [ ] Ids preenchidos no `registry.json` (PR de acompanhamento)
- [ ] Teste de ponta a ponta feito
- [ ] Gerente liberado para monitorar o Jira
