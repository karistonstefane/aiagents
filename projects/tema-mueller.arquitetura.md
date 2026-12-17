# Arquitetura: Tema - Mueller

> Mantido pelo Dev no mesmo ciclo do PR do projeto (PR complementar no `aiagents`) quando a mudança afetar a arquitetura. Fatos verificados no repositório `checkstore/mueller` (`origin/master`, commit `cf2987c`, 03/11/2026) e nas decisões do Kariston. O que não se sabe: `não informado`.

## Visão geral

- Loja **100% B2B** da Mueller: `totvsle-mueller.myshopify.com`, plano Shopify Plus. Domínio ainda não definido.
- Tema publicado: "[Check] Mueller", conectado à branch `master` (o merge publica o tema).
- Funcionalidades B2B do app compartilhado (cadastro de empresas, checkout, descontos) ficam no time **App - Mueller e Hercules** (`projects/app-mueller-hercules.arquitetura.md`).

## Stack e repositório

- **Repositório:** `checkstore/mueller` (local `~/projects/mueller`)
- **Branch base:** `master`
- **Base:** tema **Horizon 3.4.0** (Shopify), customizado.
- **Estrutura:** padrão de tema Online Store 2.0 com theme blocks: `assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/`, `templates/`.
- Há commits automáticos "Update from Shopify for theme [Check] Desenvolvimento" (edições feitas no admin/Personalizar sincronizadas pelo GitHub).

## Integrações

- Integração com SAP e demais regras B2B: feitas pelo app `app-b2b-connect`, não pelo tema.
- Outras integrações no tema: não informado.

## Apps instalados e extensões

- App `app-b2b-connect` (custom app da Checkstore), com app proxy em `/apps/b2b` e a theme app extension `b2b-company-registration`.
- Demais apps da loja: não informado.

## Dados

- Aprovação no SAP: metafield `checkstore.codigo_sap_destinatario` na **company location** (lido no tema via `customer.current_location.metafields.checkstore.codigo_sap_destinatario.value`). CNPJ/ID: `company_location.tax_registration_id` e `external_id` (nativos).
- Metafields de produto para variantes agrupadas: **cor**, **tensão** e **grupo de produto** (produtos separados agrupados como "variantes"). Namespace/keys exatos: não informado.
- Company locations / catálogos B2B: os preços vêm de catálogos/price lists B2B.

## Sections, blocks e snippets principais

- **B2B:** `sections/b2b-context`, `snippets/company-location-selector`, `snippets/login-required-cta`, `assets/customer-access-gate.js`, `sections/quick-order-list`.
- **Aprovação B2B no SAP (MUEL-284):** `snippets/customer-b2b-approval` (estado central: `guest`, `approved`, `pending_approval`, `incomplete_registration`; com `output: 'blocked'` imprime `true` nos estados bloqueados fora do editor), `sections/sap-approval-notice` (aviso abaixo do header, instância `sap_approval_notice` em `sections/header-group.json`, textos por estado e seletor de pré-visualização no editor) e a configuração global `require_sap_approval` (Restrições de login, default `true`). Os pontos de preço, compra, quick add, barra fixa, carrinho e `customer-access-gate.js` consultam o snippet.
- **Carrinhos salvos:** `sections/saved-carts`, `snippets/save-cart-button`, `snippets/saved-cart-json`, `snippets/saved-carts-*`, `assets/saved-carts.js`, template `page.carrinhos-salvos`.
- **Importação de pedidos:** template `page.importacao-de-pedidos`.
- **Leitura de código de barras:** `sections/barcode-lookup`, `snippets/barcode-scanner`, `assets/barcode-scanner.js`.
- **Variantes por metafield:** `blocks/metafield-variant-picker`, `blocks/_metafield-variant-option`, `snippets/metafield-variant-candidate|dimension|target`.
- **Downloads/suporte:** `sections/downloads-cards`, `blocks/_downloads-card`, templates `page.downloads`, `page.suporte`, `page.assistencia-tecnica`.
- Cadastro B2B: template `page.cadastro`.

## Decisões de arquitetura

| Data | Decisão | Motivo | Tarefa Jira |
|---|---|---|---|
| 2026-11-09 | Ao trocar só a cor no grupo de produtos, manter a tensão selecionada. | UX das centrífugas (ex.: continuar em 220 V ao trocar preto por branco). | MUEL-271 |
| 2026-12-17 | Cliente logado sem `codigo_sap_destinatario` na company location não vê preços, compra, quick add, barra fixa nem carrinho, e vê um aviso abaixo do header ("Complete seu cadastro" sem empresa/CNPJ; "Cadastro em aprovação" com empresa e CNPJ). A regra fica num snippet central (`customer-b2b-approval`) e é ligada/desligada pela configuração global `require_sap_approval` (default `true`; só `== false` desliga, para o default valer sem editar `settings_data.json`). No editor do tema a regra é ignorada. | Pedido da Mueller, aprovado pelo Kariston. O snippet central evita duplicar a lógica e serve à futura MUEL-286. | MUEL-284 |
| 2026-12-17 | `customer-access-gate.js` também bloqueia `/cart/add` e o checkout para o logado não aprovado, **sem redirecionar ao login** (evita loop): leva o foco ao aviso. O bloqueio é só no front. | O cliente já está logado. Bloqueio real (Validation Function ou catálogo) ficou fora do escopo do tema. | MUEL-284 |

## Armadilhas conhecidas

- O tema publicado está conectado à `master`: merge publica direto na loja.
- Edições no Personalizar geram commits na branch conectada; atualize a branch antes de começar.
- Novos pontos de preço/compra/carrinho precisam consultar `snippets/customer-b2b-approval` (`output: 'blocked'`) além das regras `require_login_to_*` do visitante. Em condições Liquid, não misture `and`/`or` na mesma linha (a avaliação é da direita para a esquerda): use variáveis auxiliares.

## Histórico de mudanças relevantes

| Data | Mudança | Tarefa / PR |
|---|---|---|
| 2026-11-09 | Seleção de cor mantém a tensão no grupo de produtos (merge pelo Kariston). | MUEL-271 / PR #34 |
| 2026-12-17 | Aviso e bloqueio de preços/compra/carrinho para cliente logado não aprovado no SAP (snippet `customer-b2b-approval`, section `sap-approval-notice`, configuração `require_sap_approval`). PR aberto, aguardando revisão e merge. | MUEL-284 / PR #38 |
