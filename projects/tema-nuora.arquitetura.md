# Arquitetura: Tema - Nuora

> Mantido pelo Dev no mesmo ciclo do PR do projeto (PR complementar no `aiagents`) quando a mudança afetar a arquitetura. Fatos verificados no repositório `checkstore/nuoracosmetic` (`origin/master`) e nas decisões do Kariston. O que não se sabe: `não informado`.

## Visão geral

- Loja da Nuora Cosméticos: `nuora-cosmetic.myshopify.com`, domínio `nuora.com.br`. Modelo: não informado.
- Tema publicado e conectado à `master` (15/12/2026): **"[CS] Check V5 - Não despublicar"**, id **150255403050** (integração GitHub da Shopify). Merge na `master` publica direto na loja; quem faz é o Kariston. Em 15/12/2026 o tema ativo baixado era idêntico à `master`.
- O cliente duplicou esse tema como **"[CS] Check V5 - PARA LANÇAMENTO"**, id **150342336554**, que **não** está conectado ao GitHub (cópia feita entre 25/11 e 30/11/2026). Os ajustes dele estão no [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) (aberto em 15/12/2026; o merge é do Kariston), feito com merge de três vias (base `d13167a`). Até esse merge, a `master` e o tema ativo **não** têm esses ajustes.
- Histórico: em 25/11/2026 o publicado era o "[CS] Check V3" (#150333259818), sincronizado na `master` pelo PR #2 (NU-67). O id 146770460714 ("[CS] Check V1" em 06/11/2026) não existe mais. O "[CS] Check V1" #150218735658 segue na loja, despublicado.

## Stack e repositório

- **Repositório:** `checkstore/nuoracosmetic` (local `~/projects/nuoracosmetic`)
- **Branch base:** `master`
- **Base:** tema **Horizon 3.3.1** (Shopify).
- **Estrutura:** padrão Online Store 2.0 com theme blocks: `assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/`, `templates/`. Há também um `AGENTS.md` (guia de autoria do tema) vindo do tema publicado.

## Integrações

- **Google Tag Manager:** `GTM-KMGQRKMN`.
  - `layout/password.liquid`: snippet oficial (script no `<head>` após `{{ content_for_header }}` + `<noscript>` logo após `<body>`). Instalado no PR #1 e restaurado no PR #2 (o V3 publicado veio sem ele).
  - `layout/theme.liquid`: **não** contém o GTM (nem na `master` antiga nem no V3). Provavelmente carregado via app ou Customer Events nas demais páginas (não verificado).
- Demais: não informado.

## Apps instalados e extensões

- **Dondy WhatsApp:** app block `shopify://apps/dondy-whatsapp/blocks/app-block/...` ativo em `config/settings_data.json` (`current.blocks.8208493610395315515`). Foi gravado na `master` pelo editor em 30/11/2026 e preservado no merge de três vias do [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3).
- **Instafeed:** app block em `templates/index.json`. O theme check local acusa "does not exist" porque o bloco é do app, então é falso positivo.
- Demais: não informado.

## Dados

- Metafield de produto `custom.depoimentos`: lista de referências a **metaobjeto** com os campos `texto` e `autor`. O código lê `review.texto.value` e `review.autor.value` em `sections/nuora-depoimentos.liquid`. A section usa o metafield quando a opção `use_product_metafield` está ativa; se ele estiver vazio, cai nos blocks. A nota em estrelas não vem do metaobjeto: é fixa, pela setting `metafield_rating` da section. O handle do tipo de metaobjeto não aparece no código.
- Settings globais "Carrinho Nuora": `nuora_gift_msg_0..3` (ver nuora-cart-gifts).
- Demais: não informado.

## Sections, blocks e snippets principais

- Sections customizadas da Nuora (vindas do V3, PR #2): `sections/nuora-blog-grid.liquid`, `nuora-depoimentos.liquid`, `nuora-image-carousel.liquid`, `nuora-image-products.liquid`, `nuora-quiz-best-sellers.liquid`, `nuora-resultados-testes.liquid`, `nuora-seals-marquee.liquid`, `nuora-statement.liquid`, `nuora-video-banner.liquid`.
- Blocks customizados: `blocks/buy-now.liquid` (renderizado em `buy-buttons`) e `blocks/product-details-button.liquid`.
- Snippet `snippets/nuora-buttons.liquid` e asset `assets/nuora-brand.css`, ambos carregados em `layout/theme.liquid` para todas as páginas; asset `assets/nuora-symbol.svg`.
- **Carrinho com brinde progressivo (nuora-cart-gifts, [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3)):** `snippets/nuora-cart-gifts.liquid`, `assets/nuora-cart-gifts.css` e `assets/nuora-cart-gifts.js`. CSS e JS são carregados em `layout/theme.liquid`, e o snippet é renderizado em `snippets/cart-products.liquid` (gaveta e página do carrinho). A mensagem depende do total de **unidades de 30g** no carrinho: kits contam pelo número de potes (duo = 2, trio = 3) e os handles ficam fixos no snippet. A mensagem é só um aviso, nenhum item de brinde é adicionado. Os textos ficam no grupo "Carrinho Nuora" do `settings_schema.json` (`nuora_gift_msg_0` a `nuora_gift_msg_3`, de 0 até 3 ou mais unidades).
- O setting global "Fotos dos cards de produto" (`card_override_*`) foi **removido** no V5 de lançamento. A remoção está no [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) (aberto), junto com a lógica em `_product-card-gallery` e o CSS em `nuora-buttons`. O Kariston decidiu mantê-la removida (15/12/2026).
- `sections/nuora-depoimentos.liquid`: lê o metafield `custom.depoimentos` do produto (opção `use_product_metafield`).
- `sections/nuora-seals-marquee.liquid`: setting `layout` com a opção `grid` (grade fixa com colunas no desktop e no mobile, sem movimento), além do marquee. Na home está em grade com 5 colunas no desktop e 2 no mobile.
- `sections/nuora-statement.liquid`: estilo para subtítulos h2, h3 e h4 dentro do texto.
- `sections/footer-group.json`: section "Selo Reclame Aqui" (`section_ra_seal`), com o embed do selo verificado num bloco `custom-liquid`, e texto legal no copyright.
- Blocks gerados por IA no editor: `blocks/ai_gen_block_*` (4 arquivos; `ai_gen_block_4628687.liquid` foi removido no PR #2 por não existir no tema publicado e não ser referenciado).
- Templates específicos: `page.quiz`, `page.prescritores`, `page.solucoes`, `page.nuora-experience`, `page.bastidores`, `page.qrcode`, `page.produtos`, `page.contato`.

### Customizações em arquivos core do Horizon

Atenção ao atualizar o Horizon: estas mudanças precisam ser reaplicadas.

- `assets/product-form.js`: tempo do estado "adicionado" do botão de adicionar ao carrinho de 800 ms para 2000 ms.
- `blocks/buy-buttons.liquid`: renderiza o block `buy-now` (`content_for 'block', type: 'buy-now'`) antes do `add-to-cart`.
- `snippets/header-actions.liquid`: passa `in_drawer: true` ao `cart-summary` no carrinho lateral.
- `snippets/header-drawer.liquid`: `min-height` dos itens do menu lateral passa a usar a variável `--menu-drawer-item-min-height` (com o valor original como fallback).
- `blocks/_header-logo.liquid`: logo inverso ganha `filter: brightness(0) invert(1)` (logo branco no header transparente da home, sem arquivo de logo branco).
- Alterados no V5 de lançamento ([PR #3](https://github.com/checkstore/nuoracosmetic/pull/3)):
  - `snippets/slideshow-controls.liquid`: miniaturas com `display: block`, `width: 100%`, `height: auto` e `aspect-ratio: var(--aspect-ratio)`.
  - `blocks/_product-media-gallery.liquid`: `max` da largura da miniatura passa de 72 para 120.
  - `blocks/footer-copyright.liquid`: setting `legal_text` (razão social e CNPJ) exibido abaixo do copyright.
  - `blocks/image.liquid`: ponto focal com `focal_x` e `focal_y` (0 a 100%, via `object-position`).
  - `blocks/_product-card-gallery.liquid`: sem a lógica do `card_override_*`.
  - `blocks/_featured-product-information-carousel.liquid`: opção `first_media_only` ("Mostrar só a primeira foto"), que mostra só a foto destacada, sem controles de slideshow.
  - `snippets/cart-products.liquid`: renderiza `nuora-cart-gifts`.
- Outros arquivos core alterados pelo cliente (ver PR #2): `_announcement`, `_carousel-content`, `_featured-product-information-carousel`, `_header-menu`, `_product-card`, `_product-card-gallery`, `_product-list-text`, `group`, `product-title`, `text`, `carousel`, `featured-product-information`, `main-collection`, `product-list`, `add-to-cart-button`, `cart-products`, `cart-summary`, `divider`, `group` (snippet), `menu-font-styles`, `product-grid`, `text` (snippet).

## Decisões de arquitetura

| Data | Decisão | Motivo | Tarefa Jira |
|---|---|---|---|
| 2026-11-06 | GTM também na página de senha. | não informado | NU-67 |
| 2026-11-25 | O tema publicado pelo cliente ("[CS] Check V3", #150333259818) é a fonte da verdade; seu conteúdo foi sincronizado na `master` preservando as mudanças do cliente, e o GTM da página de senha foi restaurado. | O cliente duplicou um tema fora do GitHub e publicou sem o GTM na página de senha. | NU-67 |
| 2026-11-25 | Manter o V3 como mergeado no PR #2, aceitando a perda das edições feitas no editor do V1 conectado (#150218735658 / #150255403050, não confirmado) em `templates/page.faq.json` (commits `833caae` e `7e1e033`) e `templates/product.json` (commit `2ff1228`). | Decisão do Kariston: o V3 publicado é a fonte da verdade. | NU-67 |
| 2026-12-15 | Trazer para a `master` os ajustes do "[CS] Check V5 - PARA LANÇAMENTO" (#150342336554, não conectado) com merge de três vias por chave nos JSON (base `d13167a`). Mantidos os lados da `master` que mudaram depois da cópia (Dondy WhatsApp no `settings_data.json`, `templates/password.json`). Mantida a remoção do `card_override_*` feita no V5. | O cliente duplicou o tema ativo conectado e fez os ajustes de lançamento na cópia. A remoção do `card_override_*` foi decisão do Kariston (15/12/2026, 16:07). | — / [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) |
| 2026-12-15 | Manter o [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) fiel ao V5, sem alterar o código dos brindes (nuora-cart-gifts). Os pontos de melhoria ficam aceitos como estão, para um próximo ciclo (ver "Armadilhas conhecidas"). | Decisão do Kariston (15/12/2026, 16:14). | — / [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) |

## Armadilhas conhecidas

- A `master` está conectada ao tema **publicado** "[CS] Check V5 - Não despublicar" (#150255403050): merge na `master` vai direto para a loja.
- O cliente costuma duplicar o tema e editar a cópia, que fica fora do GitHub (foi assim com o V3 e com o "[CS] Check V5 - PARA LANÇAMENTO"). Para trazer esses ajustes, use merge de três vias com a base no commit da `master` do momento da cópia. Não sobrescreva os JSON (`settings_data`, `templates`, `sections/*.json`) às cegas.
- Aceito como está no V5 (decisão do Kariston de 15/12/2026, 16:14), para revisar no próximo ciclo:
  - Os handles dos produtos de 30g estão duplicados entre `snippets/nuora-cart-gifts.liquid` e `assets/nuora-cart-gifts.js`. Ao mudar produto ou kit, atualize os dois.
  - CSS sem uso: `.nuora-cart-clear*`, `.nuora-continue-shopping` e `.nuora-removing`.
  - O evento `nuora:cart-refresh` e o `window.NuoraCartGifts` existem, mas nada os chama.
  - O JS faz fetch de `/cart.js` a cada `pageshow` e a cada volta à aba (`visibilitychange`).
  - A nota em estrelas dos depoimentos por metafield é fixa (`metafield_rating` da section), não vem de cada depoimento.
  - O script do selo do Reclame Aqui é carregado de forma síncrona no `footer-group` (bloco `custom-liquid`).
- O editor do tema ativo grava commits na `master` (shopify[bot]) a qualquer momento: atualize os branches antes do merge.
- Tema baseado no Horizon: preferir blocos/seções nativos e manter compatibilidade com atualizações do tema base (ver "Customizações em arquivos core do Horizon").

## Histórico de mudanças relevantes

| Data | Mudança | Tarefa / PR |
|---|---|---|
| 2026-11-06 | GTM na página de senha. | NU-67 / PR #1 |
| 2026-11-25 | Sincroniza o tema publicado "[CS] Check V3" na `master` (9 seções `nuora-*`, blocks `buy-now` e `product-details-button`, `nuora-buttons`, `nuora-brand.css`, `nuora-symbol.svg`, remoção de `ai_gen_block_4628687`) e restaura o GTM-KMGQRKMN no `password.liquid`. O merge sobrescreveu as edições do V1 em `templates/page.faq.json` (`833caae`, `7e1e033`) e `templates/product.json` (`2ff1228`); o Kariston decidiu manter o V3 como mergeado. | NU-67 / [PR #2](https://github.com/checkstore/nuoracosmetic/pull/2) |
| 2026-12-15 | PR aberto para sincronizar o "[CS] Check V5 - PARA LANÇAMENTO" (#150342336554) na `master`, com merge de três vias (base `d13167a`): nuora-cart-gifts (snippet, css e js) e grupo "Carrinho Nuora" (`nuora_gift_msg_0..3`); remoção do `card_override_*` (mantida pelo Kariston); `custom.depoimentos` em `nuora-depoimentos`; `legal_text` no `footer-copyright`; ponto focal no bloco `image`; `first_media_only` no `_featured-product-information-carousel`; grade no `nuora-seals-marquee`; selo do Reclame Aqui no `footer-group`; core do Horizon alterado em `slideshow-controls`, `_product-media-gallery`, `footer-copyright`, `image` e `_product-card-gallery`; mantido o app block do Dondy WhatsApp no `settings_data`; mudanças globais: `product_card_carousel: false`, `show_second_image_on_hover: true` e fonte do menu no `header-group` (`type_font_primary_size`) de 1.125rem para 1rem. Tema publicado e conectado: "[CS] Check V5 - Não despublicar" (#150255403050). | — / [PR #3](https://github.com/checkstore/nuoracosmetic/pull/3) |
