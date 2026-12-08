# Projeto: POC - Flamengo

> **Time arquivado em 2026-12-08** (inativo desde 2026-11-26, quando a Checkstore saiu do projeto Flamengo e perdeu o acesso de administrador à loja). Os bots do time são excluídos depois do merge do arquivamento. As instruções e os perfis completos de cada bot estão em [`bots/`](./bots/), para recriá-los se for preciso (ver `projects/arquivados/README.md`).

## Identificação

- **Nome do time:** POC - Flamengo
- **Cliente:** Flamengo (POC Shopify organizada pelo Fernando Gordilho; loja da TOTVS RJ)
- **Tipo:** POC de **tema e app** Shopify, em **dois repositórios separados** (desde 2026-11-25)
- **Status:** arquivado (ver aviso acima)
- **Bots (6):** `Gerente - Flamengo`, `Designer - Flamengo`, `Dev - Flamengo Tema`, `Dev - Flamengo App`, `Revisor - Flamengo Tema` e `Revisor - Flamengo App` (ids no `registry.json`). Kariston: "neste projeto preciso de 2 devs e 2 revisores, um para o app e outro para o tema."

## Loja(s)

- **Loja:** `totvsrj-flamengo-dc-qdqdjscj.myshopify.com`
- **Domínio:** não informado
- **Tema publicado / base:** tema ligado à branch `master` de `checkstore/poc-flamengo-tema` pela integração GitHub da Shopify (até 2026-11-26). Nome e base do tema: não informado.
- **Plano:** não informado

## Repositório

Desde 2026-11-25 são **dois repositórios** (antes era um monorepo `checkstore/poc-flamengo` com `app/` e `theme/`, que ficou intocado):

| Frente | GitHub | Local (PC do Kariston) | Branch base |
|---|---|---|---|
| Tema | `checkstore/poc-flamengo-tema` | `C:\Users\Kariston\projects\flamengo-poc\poc-flamengo-tema` | `master` |
| App | `checkstore/poc-flamengo-app` | `C:\Users\Kariston\projects\flamengo-poc\poc-flamengo-app` | `master` |

- Trabalhe sempre dentro de `C:\Users\Kariston\projects\flamengo-poc\`. Não crie pastas ou arquivos soltos na raiz de `projects` (regra do Kariston de 2026-11-25).
- As pastas `poc-flamengo-seed` e `poc-flamengo-pacotes` ficam **guardadas** (decisão do Kariston de 2026-11-25); não use.
- O app fica na raiz de `poc-flamengo-app` (sem `--path app`).

## Revisão

- **revisor:** `bot` (dois bots: `Revisor - Flamengo Tema` revisa o `Dev - Flamengo Tema`; `Revisor - Flamengo App` revisa o `Dev - Flamengo App`)
- **revisor_github:** não se aplica
- **deploy:** Kariston (publicar tema ou `shopify app deploy` só com pedido explícito dele)

## Design

- **designer:** `sim`
- **figma:** não informado

O Designer cobre as duas frentes: no tema, o padrão visual da vitrine; no app, a UI do admin (Shopify **Polaris** / **App Home**) e de extensões de storefront e checkout.

## Arquitetura

- **Arquivo:** [`projects/arquivados/poc-flamengo/poc-flamengo.arquitetura.md`](./poc-flamengo.arquitetura.md).

## Jira

- **Projeto / prefixo:** sem projeto próprio. Tarefa da POC: `CKS-2638` (iniciada em 2026-11-24).
- **Filtro do Gerente:** não há (sem projeto próprio). O Gerente só acompanha o que o Mestre enviar.
- **Reuniões:** `CKS-2623` (ex.: "Flamengo – Alinhamento POC", 2026-11-23).

## Contatos

- Fernando Gordilho: organizador da POC e envia o material de escopo ao Kariston (papel formal: não informado)
- Demais contatos: não informado

## Convenções

- Branch: `feat/CKS-2638-<slug>` ou `fix/CKS-2638-<slug>`. Commits com a chave do Jira.
- PR contra `master`, com roteiro de teste, preview em **tema não publicado** (tema) e passos de teste em ambiente de desenvolvimento (app).

## Regras específicas

- **Dois repositórios, duas frentes:** cada Dev mexe só no seu. O Mestre classifica cada tarefa como Tema, App ou mista; nas mistas, os Devs combinam o contrato entre as frentes (metafields, formato do dado, app proxy, app embed/blocos, eventos) por meio do Mestre antes de implementar, e cada Revisor revisa a sua frente.
- **Validação antes do PR:** Dev Tema roda `validate_theme`; Dev App roda `validate` nos trechos de GraphQL, Functions, extensões e TOML, mais lint, testes e build.
- **Preview do tema:** nunca no tema publicado.
- **App:** `shopify app dev` só na loja da POC. **Nunca** `shopify app deploy` sem pedido explícito do Kariston. Hoje a `master` do app **não tem** as extensões e Functions (removidas na saída do projeto): um deploy a partir dela as removeria da loja.
- Nunca commitar `.env`, tokens ou credenciais da loja.

## Pendências conhecidas

- Time arquivado; nada a fazer sem pedido do Kariston.
- O app continuava instalado na loja da Flamengo em 2026-11-27 (sem desinstalação no Partner Dashboard). Estado atual: não informado.
- Backup do tema antes da saída: não informado.
- Escopo detalhado, tema base, Figma e contatos do cliente: não informado (o escopo decidido está na arquitetura).
