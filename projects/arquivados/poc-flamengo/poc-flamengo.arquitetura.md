# Arquitetura: POC - Flamengo

> Mantido pelo Dev (PR separado no `aiagents`) quando a mudança afetar a arquitetura. **Time arquivado em 2026-12-08** (inativo desde 2026-11-26), então este arquivo é o registro final do que foi decidido e construído. Fatos de decisões do Kariston e dos repositórios. O que não se sabe: `não informado`. Sem credenciais.

## Visão geral

- POC Shopify da Checkstore para o Flamengo (loja da TOTVS RJ), com **tema** e **app**. Tarefa Jira `CKS-2638`, iniciada em 2026-11-24.
- Loja: `totvsrj-flamengo-dc-qdqdjscj.myshopify.com`. Domínio e plano: não informado.
- Em 2026-11-26 a Checkstore foi removida do projeto Flamengo e perdeu o acesso de administrador à loja. O Kariston manteve a titularidade do app no Partner (nome `poc-flamengo-app-2`) e dos repositórios do GitHub.

## Stack e repositório

- **Tema:** `checkstore/poc-flamengo-tema` (local `C:\Users\Kariston\projects\flamengo-poc\poc-flamengo-tema`), branch `master`, publicado pela integração GitHub da Shopify. Hoje a `master` tem `config/`, `layout/`, `locales/` e `templates/`. Tema base: não informado.
- **App:** `checkstore/poc-flamengo-app` (local `C:\Users\Kariston\projects\flamengo-poc\poc-flamengo-app`), branch `master`. App Shopify com `app/`, `extensions/`, `Dockerfile` e `docker-compose.yml` na raiz (framework exato: não informado), usando componentes Polaris e só metafields da loja (sem banco além da sessão). Deploy por Docker na infraestrutura CustomApps, com sessão em SQLite, porta do host `3015` mapeada para a `3000` do contêiner (a `3004` já estava ocupada), seguindo o documento de deploy com Docker mantido pelo Diego.
- **Histórico da estrutura:** até 2026-11-25 era um monorepo `checkstore/poc-flamengo` com `app/` e `theme/` (mantido intocado). Em 2026-11-25 foi separado em `poc-flamengo-app` e `poc-flamengo-tema`.
- **Branch de segurança:** na saída do projeto (2026-11-26) o commit "Remove extensions e functions do app (saída do projeto Flamengo)" tirou as extensões e Functions da `master` do app; o conteúdo completo ficou na branch `backup/poc-flamengo-completo`. Assim, um `shopify app deploy` pela `master` as removeria da loja.
- Pastas guardadas no PC do Kariston: `poc-flamengo-seed` e `poc-flamengo-pacotes`.

## Integrações

- não informado

## Apps instalados e extensões

- `poc-flamengo-app` (Partner `poc-flamengo-app-2`), com Functions e extensões na versão completa da branch `backup/poc-flamengo-completo`. O escopo previa Function de desconto por percentual, cart transform da personalização e extensão de conta do cliente; a lista do que foi de fato construído: não informado.

## Dados

Decididos em 2026-11-24 (escopo da POC):

- **Sócio torcedor:** metafield booleano do cliente `custom.socio_torcedor`.
- **Pontos:** acumulam depois dos descontos e sem o frete, com arredondamento para baixo, configurável por compra ou por valor gasto; só acumula, por enquanto.
- **Personalização:** quando o metafield do produto `custom.personalizacao` é verdadeiro, pede nome (até 10 caracteres contando espaços, sem hífen) e número (0 a 99), com acréscimo de R$ 30 via cart transform e pré-visualização ao vivo com `custom.imagem_costas` ou uma imagem do produto.
- **Agência (B2B):** a agência é uma company B2B; a extensão de conta do cliente cadastra os CPFs dos compradores dos pacotes de ingresso (rejeita CPF repetido no mesmo pedido; sem trava de data na POC). Pacotes de 10/20/30/40/50 ingressos, mesmo setor, só para a company, com percentual de desconto configurável por pacote e marcação por propriedade do carrinho `_pacote`.
- Demais metafields, metaobjects e price lists: não informado.

## Sections, blocks e snippets principais / módulos do app

Escopo decidido pelo Kariston (o que foi de fato entregue e os arquivos exatos: não informado):

- **Tema:** selo e preço comparativo do sócio no card do produto, no carrinho e no checkout; lembrete no carrinho ("compre mais R$ X para acumular mais X pontos"); dois templates de produto (padrão e `product.jogo`, com os setores como variantes).
- **App:** Function de desconto percentual configurável, cart transform da personalização e extensão de conta do cliente com os pontos e os CPFs.

## Decisões de arquitetura

| Data | Decisão | Motivo | Tarefa Jira |
|---|---|---|---|
| 2026-11-24 | Tema e app no mesmo repositório `checkstore/poc-flamengo`, em `theme/` e `app/` | Kariston: "vamos manter tudo dentro do mesmo repositório pois é uma poc apenas." | CKS-2638 |
| 2026-11-24 | Tarefas e horas da POC na `CKS-2638` e reuniões na `CKS-2623`, até existir projeto próprio | Decisão do Kariston | CKS-2638 |
| 2026-11-24 | Dois Devs e dois Revisores, um par por frente; contrato entre frentes combinado via Mestre | Kariston: "neste projeto preciso de 2 devs e 2 revisores, um para o app e outro para o tema." | CKS-2638 |
| 2026-11-24 | Online Store 2.0 em Liquid para o projeto completo (nada de Hydrogen/headless) | Decisão do Kariston na estimativa do projeto completo | CKS-2638 |
| 2026-11-25 | Repositório separado em `poc-flamengo-app` e `poc-flamengo-tema`; `poc-flamengo-seed` e `poc-flamengo-pacotes` guardadas; trabalho dentro de `projects\flamengo-poc\` | Decisão do Kariston | CKS-2638 |
| 2026-11-26 | Saída do projeto Flamengo: extensões e Functions saem da `master` do app, com backup em `backup/poc-flamengo-completo` | Evitar que um deploy remova as Functions da loja do cliente | CKS-2638 |

## Armadilhas conhecidas

- Um `shopify app deploy` pela `master` do app remove as extensões e Functions da loja. Restaurar a partir da branch de backup antes de qualquer deploy.
- Mudança de escopo do app vale para a loja da Flamengo, onde a Checkstore não tem mais acesso de administrador.
- A POC foi pensada para Online Store 2.0 em Liquid; o app guarda dados só em metafields da loja.

## Histórico de mudanças relevantes

| Data | Mudança | Tarefa / PR |
|---|---|---|
| 2026-11-24 | Início da POC em monorepo (`app/` e `theme/`) | CKS-2638 |
| 2026-11-25 | Separação em dois repositórios; app na raiz; porta `3015` e documentação de deploy | CKS-2638 / poc-flamengo-app#1 e #2 |
| 2026-11-26 | Saída do projeto: extensões e Functions removidas da `master` do app (backup em `backup/poc-flamengo-completo`) | CKS-2638 |
| 2026-12-08 | Time arquivado: arquivos movidos para `projects/arquivados/poc-flamengo/`, com as instruções e os perfis dos 6 bots; os bots são excluídos depois do merge. | — |
