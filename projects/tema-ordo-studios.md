# Projeto: Tema - Ordo Studios

## Identificação

- **Nome do time:** Tema - Ordo Studios
- **Cliente:** Ordo Studios (projeto Jira: Ordem Paranormal)
- **Bots:** `Gerente - Ordo Studios`, `Designer - Ordo Studios`, `Dev - Ordo Studios` e `Revisor - Ordo Studios` (ids no `registry.json`)

## Loja(s)

- **Loja:** `ordem-paranormal.myshopify.com` (domínio público `ordostudios.com`), só produção.
- **Domínio:** `ordostudios.com`
- **Tema publicado / base:** conectado à branch `master`. Pelos commits do Shopify bot, o nome do tema no admin parece ser `ordo/master` (Volume 7.0.0, Staylime). Id numérico: não informado. É a **loja de produção**: qualquer merge ou push na `master` vai para a loja ao vivo. Não há loja de desenvolvimento.
- **Plano:** **não é Shopify Plus** (resposta do cliente na PAR-68, 03/12/2026)

## Repositório

- **Local:** `~/projects/ordo` (`C:\Users\Kariston\projects\ordo`)
- **GitHub:** `checkstore/ordo`
- **Branch base:** `master` (única branch no remoto; o tema publicado está conectado à `master`: o merge publica o tema na loja ao vivo). A `master` também recebe commits automáticos do Shopify bot

## Revisão

- **revisor:** `bot`
- **revisor_github:** não se aplica
- **deploy:** Kariston (o merge na `master` publica o tema na loja de produção)

## Design

- **designer:** `sim`
- **figma:** não há

Tarefas com impacto visual/UI passam pelo Designer depois da validação do Kariston e antes do Dev. Não há Figma: é um tema comprado da loja Shopify (Volume 7.0.0, Staylime). O Designer deve apenas manter o padrão visual do tema.

## Arquitetura

- **Arquivo:** [`projects/tema-ordo-studios.arquitetura.md`](./tema-ordo-studios.arquitetura.md). Leia antes de refinar, desenhar ou implementar; o Dev atualiza no mesmo ciclo do PR quando a mudança afetar a arquitetura.

## Jira

- **Projeto / prefixo:** `PAR` (nome: Ordem Paranormal)
- **Filtro do Gerente:** `project = PAR AND status = "Para fazer" AND assignee = "Kariston Stefane"`
- **Reuniões externas:** `PAR-2` (título no Jira: "Reuniões Internas/Externas")
- **Reuniões internas:** não informado (as internas da Checkstore em geral vão na `CKS-2623`)

## Contatos

- Mayara Silveira: Gerente de Projetos (GP)
- Também no Jira: Marina Calinowski (lead do projeto PAR); Enrique (reporter do épico PAR-64 e da PAR-65)

## Convenções

- Branch: `feat/PAR-<n>-<slug>` ou `fix/PAR-<n>-<slug>`. PR contra `master`, com roteiro de teste e link do preview em **tema não publicado**. Review do bot Revisor; merge manual do Kariston. O merge na `master` publica o tema na loja ao vivo.
- Commits pequenos, com a chave do Jira na mensagem. Até 13/11/2026 o histórico era quase só syncs do Shopify bot ("Update from Shopify for theme ordo/master") e o "initial commit" de DennerMoraes (19/08/2026), sem PRs. A partir de agora, incluir a chave e nunca commitar direto na `master`.

## Regras específicas

- Tema baseado no **Volume 7.0.0** (Staylime), comprado na loja Shopify: preferir blocos/seções nativos e manter o padrão visual e a compatibilidade com atualizações do tema base. Não há Figma.
- **Crítico:** a `master` está conectada ao tema publicado da loja de produção (`ordostudios.com`). Qualquer merge ou push na `master` vai direto para a loja ao vivo. O Dev **nunca** dá push na `master`. O merge é só do Kariston. A `master` também recebe atualizações automáticas do editor Shopify (ORDO STUDIOS, Mayara Silveira e Sidekick). Cuidado ao rebase/merge para não sobrescrever mudanças do editor ou da loja.
- **Preview:** nunca no tema publicado. Usar um tema não publicado (cópia/duplicado) conectado à branch da feature, ou `shopify theme push --unpublished` / `shopify theme dev`.
- Locales: `en.default` (idioma padrão dos arquivos), `pt-BR`, `de`, `es`, `fr`, `it` — todos com schema (incluindo `pt-BR.schema.json`).
- Há um loader do RD Station hardcoded no final de `layout/theme.liquid`.

## Pendências conhecidas

- Confirmar no admin o nome do tema publicado (levantamento de 13/11/2026: `ordo/master`, id `148453195853`).
- Tema de preview não publicado: existia `ordo/PAR-65-preview` (id `186656129101`, criado em 13/11/2026 para a PAR-65). Para as próximas tarefas, criar um preview novo antes do PR, para o Revisor e o Kariston testarem sem afetar a loja ao vivo.
- PAR-65 (fonte do pop-up de aceite de cookies): estado atual não informado (levantamento de 13/11/2026: em **Para fazer**). A palavra "cookie" não aparece no tema: o pop-up pode ser de um app ou do banner de privacidade da Shopify, e não da section `popup` do Volume.
- PAR-68 (orçamento de pentest): tratada com a GP, fora do código do tema.
