# Arquitetura: Tema - Ordo Studios

> Mantido pelo Dev no mesmo ciclo do PR do projeto (PR separado no `aiagents`) quando a mudança afetar a arquitetura. Fatos verificados no repositório `checkstore/ordo` (`origin/master` em `aff058c`, levantamento em 13/11/2026), nas tarefas do Jira PAR e nas confirmações do Kariston no mesmo dia. O que não se sabe: `não informado`.

## Visão geral

- Loja da Ordo Studios (marca ligada a Ordem Paranormal): domínio `ordostudios.com`. Domínio myshopify: `ordem-paranormal.myshopify.com`. Modelo aparente: B2C. Plano Shopify: **Grow** (Kariston, 08/12/2026).
- Tema publicado, conectado à branch `master`. Pelos commits do Shopify bot ("Update from Shopify for theme ordo/master"), o nome do tema no admin parece ser `ordo/master`. Base **Volume 7.0.0** (Staylime, tema comprado na loja Shopify). Id numérico: não informado.
- É a loja de **produção**. Não há loja de desenvolvimento. Qualquer merge ou push na `master` vai direto para a loja ao vivo.

## Stack e repositório

- **Repositório:** `checkstore/ordo` (local `~/projects/ordo`)
- **Branch base:** `master` (única branch no remoto; não está protegida). O tema publicado está conectado à `master`: o merge publica o tema na loja ao vivo. Fluxo: branch `feat/PAR-<n>-<slug>` ou `fix/PAR-<n>-<slug>`, PR contra `master`, review do bot Revisor, merge manual do Kariston. O Dev nunca dá push na `master`.
- **Preview:** nunca no tema publicado. Usar um tema não publicado (cópia/duplicado) conectado à branch da feature, ou `shopify theme push --unpublished` / `shopify theme dev`.
- **Base:** tema **Volume 7.0.0** (Staylime), Online Store 2.0. Confirmado em `config/settings_schema.json` (`theme_name`, `theme_version`, `theme_author`) e no `data-version` de `theme-editor.js` em `layout/theme.liquid`. Documentação: https://staylime.com/docs/volume-themes
- **Estrutura:** `assets/` (50), `blocks/` (1), `config/`, `layout/` (`theme.liquid`, `password.liquid`), `locales/` (12), `sections/` (94), `snippets/` (109), `templates/` (29). Não há README, `shopify.theme.toml`, `package.json` nem workflows do GitHub. O `.gitignore` ignora artefatos comuns, `*.shopify`, `*.toml`, `.shopify` e `.cursorrules`.
- **Histórico Git:** repositório criado em 19/08/2026 com "initial commit" de DennerMoraes. Daí até 13/11/2026, a `master` recebeu só commits do Shopify bot ("Update from Shopify for theme ordo/master"), feitos no editor por ORDO STUDIOS, Mayara Silveira e Sidekick ServiceApp. Não há PRs. A partir desta data, vale o fluxo dos bots (branch separada, PR, review). Head no levantamento: `aff058c`.

## Integrações

- Loader do **RD Station** hardcoded no final de `layout/theme.liquid` (script `d335luupugsy2.cloudfront.net/js/loader-scripts/...-loader.js`), fora de qualquer setting do tema.
- Segundo as respostas do cliente na PAR-68 (03/12/2026), a loja usa só o RD Station e os e-mails padrão da Shopify; Reportana não estava em uso.
- Fora isso, `layout/theme.liquid` não instala GTM nem outros scripts de terceiros além de `content_for_header` (por onde entram pixels e apps da Shopify). Não há ocorrências de "cookie", "GTM-" ou "googletagmanager" no tema.

## Apps instalados e extensões

- Não informado no repositório. O pop-up de aceite de cookies (PAR-65, concluída) não aparece no código do tema (não há a palavra "cookie"); pode ser de um app ou do banner de privacidade da Shopify, e não da section `popup` do Volume.
- Existe o block gerado `blocks/ai_gen_block_1b77384.liquid` (padrão de bloco criado por IA/Sidekick).

## Dados

- Metafields, metaobjects e segmentos: não informado neste levantamento.

## Sections, blocks e snippets principais

- Header/footer/overlay: `sections/header-group.json`, `sections/footer-group.json`, `sections/overlay-group.json`. Sections correspondentes: `header.liquid`, `footer.liquid`, `menu-drawer.liquid`, `announcement-bar.liquid`.
- Pop-ups do tema (Volume, não necessariamente o de cookies): `sections/popup.liquid`, `sections/exit-popup.liquid`, `sections/age-verification.liquid`; snippet `snippets/popup.liquid`.
- Produto: `sections/main-product.liquid`, `sections/quick-view.liquid`, `sections/featured-product.liquid`. Templates além do padrão: `product.preorder`, `product.quick-view`, `product.simple-product`, `product.stretched-product`, `product.two-columns-product`.
- Coleção: `sections/main-collection-product-grid.liquid`, `sections/collection-banner.liquid`, `sections/collection-banner-vertical.liquid`. Template além do padrão: `collection.parent-collection-2`.
- Páginas institucionais (citadas em PAR-37): `page.about`, `page.contact`, `page.faq`, além de `page.stockists`.
- Outros templates: `index`, `cart`, `search`, `blog`, `article`, `list-collections`, `404`, `password`, `gift_card.liquid` e os de `customers/`.
- Locales: `en.default` (idioma padrão dos arquivos), `pt-BR`, `de`, `es`, `fr`, `it`. Todos têm schema, inclusive `pt-BR.schema.json`.

## Decisões de arquitetura

| Data | Decisão | Motivo | Tarefa Jira |
|---|---|---|---|
| 2026-11-13 | O tema publicado da loja de produção está conectado à `master`. Qualquer merge ou push nela vai para `ordostudios.com`. O Dev trabalha só em branches e PRs; o merge é só do Kariston. Preview em tema não publicado (`shopify theme push --unpublished` / `theme dev` / cópia conectada à branch). | Confirmação do Kariston. | |
| 2026-11-13 | Sem Figma: tema comprado (Volume 7.0.0, Staylime); o Designer mantém o padrão visual dele. | Confirmação do Kariston. | |
| 2026-11-13 | Revisor do time é bot. GP do cliente: Mayara Silveira. | Confirmação do Kariston. | |
| 2026-12-03 | A loja não é Shopify Plus. | Resposta do cliente (GP) na tarefa. | PAR-68 |

## Armadilhas conhecidas

- A `master` está conectada ao tema publicado da **loja de produção**. Push ou merge nela atualiza `ordostudios.com` na hora. Não há loja de dev. A `master` também recebe commits automáticos do Shopify bot (editor da loja). Merge ou rebase precisa de cuidado para não sobrescrever mudanças do editor ou da loja.
- `settings_data.json`, `config/` e templates JSON podem sobrescrever a configuração da loja se forem commitados sem intenção.
- Até 13/11/2026 o trabalho vinha direto pelo editor Shopify na `master`, sem PRs. O fluxo oficial passa a ser branch + PR + review do bot Revisor, com merge manual do Kariston.
- A branch `master` **não está protegida** no GitHub: um push acidental é suficiente para ir ao ar.
- O pop-up de cookies pode não estar no tema. Conferir se é app/banner de privacidade antes de editar `popup.liquid`.
- O loader do RD Station no final de `theme.liquid` é hardcoded e entra na avaliação de performance (PAR-55, GTmetrix, está no Backlog).

## Histórico de mudanças relevantes

| Data | Mudança | Tarefa / PR |
|---|---|---|
| 2026-08-19 | "initial commit" de DennerMoraes; repositório `checkstore/ordo` criado. | |
| 2026-08-19 a 2026-11-13 | Syncs contínuos do Shopify bot na `master` (editor: ORDO STUDIOS, Mayara Silveira, Sidekick). Sem PRs. | |
| 2026-11-13 | Temas na loja: publicado `ordo/master` (id 148453195853, ligado à branch `master`); preview `ordo/PAR-65-preview` (id 186656129101, não publicado, criado para a PAR-65). | PAR-65 |
| 2026-12-08 | PAR-65 (fonte do pop-up de aceite de cookies) concluída. | PAR-65 |
