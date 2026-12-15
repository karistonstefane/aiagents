# Projeto: Tema - Nuora

## Identificação

- **Nome do time:** Tema - Nuora
- **Cliente:** Nuora Cosméticos
- **Bots:** `Tema - Nuora · Gerente`, `· Dev`, `· Designer`, `· Revisor` (ids no `registry.json`)

## Loja(s)

- **Loja:** `nuora-cosmetic.myshopify.com`
- **Domínio:** `nuora.com.br`
- **Tema publicado e conectado à `master`:** "[CS] Check V5 - Não despublicar" (Horizon 3.3.1, id 150255403050), conforme 15/12/2026.
- **Cópia não conectada:** "[CS] Check V5 - PARA LANÇAMENTO" (id 150342336554). Os ajustes dela estão no [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) (aberto em 15/12/2026; o merge é do Kariston).
- Anteriores: "[CS] Check V3" (#150333259818), publicado em 25/11/2026 (NU-67). O id 146770460714 ("[CS] Check V1" de 06/11/2026) não existe mais.

## Repositório

- **Local:** `~/projects/nuoracosmetic` (`C:\Users\Kariston\projects\nuoracosmetic`)
- **GitHub:** `checkstore/nuoracosmetic`
- **Branch base:** `master` (conectada ao tema publicado "[CS] Check V5 - Não despublicar": merge nela publica direto na loja; quem faz é o Kariston)

## Revisão

- **revisor:** `bot`
- **revisor_github:** —
- **deploy:** Kariston (o merge na `master` publica o tema conectado, que é o publicado)

## Design

- **designer:** `sim`
- **figma:** não informado

Tarefas com impacto visual/UI passam pelo Designer depois da validação do Kariston e antes do Dev. Sem Figma, o Designer segue o padrão existente do tema.

## Arquitetura

- **Arquivo:** [`projects/tema-nuora.arquitetura.md`](./tema-nuora.arquitetura.md). Leia antes de refinar, desenhar ou implementar; o Dev atualiza no mesmo ciclo do PR quando a mudança afetar a arquitetura.

## Jira

- **Projeto / prefixo:** `NU`
- **Filtro do Gerente:** `project = NU AND status = "Para fazer" AND assignee = "Kariston Stefane"`

## Contatos

- Mayara: Gerente de Projetos (GP)

## Convenções

- Branch: `feature/NU-<n>-<slug>` (ex.: `feature/NU-67-gtm-password-page`).
- PR contra `master`, com roteiro de teste e link do preview.

## Regras específicas

- Tema baseado no Horizon: preferir blocos/seções nativos e manter compatibilidade com atualizações do tema base.
- GTM `GTM-KMGQRKMN` instalado também na página de senha (NU-67).

## Pendências conhecidas

- Nenhuma registrada.
