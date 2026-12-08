# Arquitetura: POC - Elettromec

> Mantido pelo Dev (PR separado no `aiagents`) quando a mudança afetar a arquitetura. Fatos das decisões do Kariston (2026-12-01 a 2026-12-07), do repositório `checkstore/elettromec` e da dev store. O que não se sabe: `não informado`. Sem credenciais.

## Visão geral

- POC de e-commerce **Outlet** do Grupo Elettromec, em loja de desenvolvimento `elettromec-z0ddhr6g.myshopify.com` (**não é produção**), contexto Shopify Plus, modelo **B2C** (clientes não são companies). Jira `CKS-2640`, `CKS-2646` e `CKS-2647`.
- Loja fechada: só entra quem foi convidado e aprovado. Apresentação da POC ao Grupo Elettromec em 2026-12-03, 16:30, no Teams.
- Escopo fechado em 2026-12-02. Nativo: parceiros convidados marcados por tag no admin, segmentos de clientes como "clusters", coleções, formulário de conta com Flow de aprovação, login, histórico de pedidos, newsletter e layout do tema. Desenvolvimento (itens inicialmente combinados): loja fechada, laudo na página do produto, limite de compra por cluster e preço por cluster. **Fora:** preço por nível de defeito do guia do Gordilho (nem como demonstração). **Descartado:** Function Studio e app com Functions (a dev store não troca de plano de app).

## Stack e repositório

- **Repositório:** `checkstore/elettromec` (local `C:\Users\Kariston\projects\poc-elettromec`), branch `main`.
- **Base:** tema Shopify com `assets/`, `blocks/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/` e `templates/`, mais `AGENTS.md` e `DESIGN.md` na raiz. Nome e versão do tema base: não informado.
- A `main` recebe commits automáticos do Shopify bot ("Update from Shopify for theme elettromec/main"). Cuidado ao fazer merge ou rebase.
- **Shopify CLI:** consultas e mutações na dev store com `shopify store execute` (mutações exigem `--allow-mutations`; escopos extras são autorizados pelo Kariston no navegador).

## Integrações

- Integrações externas: não informado. O Flow de solicitação de acesso envia e-mail ao Kariston; o **Shopify Inbox** foi instalado pelo Kariston (2026-12-07).

## Apps instalados e extensões

- **Shopify Forms:** formulário de cadastro "Solicitação de cadastro" (id `1288847`), com tags de envio como `shopify-forms-1288847` e `aprovacao-pendente`. Não mapeia `outlet.status` nem `outlet.cluster`.
- **Shopify Flow:** "Outlet - Solicitação de acesso" (e-mail ao Kariston com o link do cliente, para ele mudar o metafield de aprovação).
- **Shopify Inbox:** chat exibido só para clientes logados e aprovados, com a mesma regra de aprovação do portão do Outlet (visitantes e pendentes não veem, nem nas páginas de login e cadastro).
- Sem app próprio nem Functions.

## Dados

- **Segmentos** por **tag** (o filtro por metafield no editor de segmentos deu "Invalid syntax"): `Outlet - Funcionário`, `Outlet - Família` e `Outlet - Amigo` (antes `Outlet - Parceiro`). Os ids dos segmentos são consultados na loja antes de qualquer mutação.
- **Descontos automáticos** por segmento, criados pela Admin API (`discountAutomaticBasicCreate` com `context.customerSegments`, porque a interface do admin não expõe o limite por segmento): Funcionário 30%, Família 20%, Amigo 10% (o antigo Parceiro, que manteve os 10%), nos 5 produtos da loja, sem data final e sem combinar com outros descontos. Os descontos por código foram excluídos. A interface do admin não mostra a elegibilidade por segmento: conferir pela API.
- **Metafields no namespace `outlet`:** cliente `status`, `cluster`, `consumo_periodo`, `cargo`, `telefone`; produto `elegivel`; loja `regras_cluster`, `desconto_cluster`, `max_pedido`, `max_variante`, `max_periodo`.
- **Laudo técnico:** metaobject "Laudo técnico" ligado a cada produto (decisão de 2026-12-07; substitui a ideia do metafield de variante `custom.laudo_tecnico`, que ficou sem decisão). O laudo é montado em HTML na hora, sem dados do cliente, CPF, nota fiscal nem outros dados internos do PDF; mostra a classificação do dano, usa as fotos do próprio produto, usa um texto de garantia padrão para os 5 produtos, mantém "Baixar PDF" e "Imprimir", não tem vídeo de teste de funcionamento e os 5 laudos têm conteúdo fictício.
- **Limite de compra:** o mesmo para todos os clusters, **3 compras em 30 dias** (decisão de 2026-12-07); na POC, todo pedido conta, exceto os cancelados e os não autorizados (regra completa: não informado). Como o limite é aplicado na loja: não informado. Antes disso, o Kariston tinha configurado no checkout, só para a demonstração, 1 unidade por SKU por pedido.
- **Clientes de teste:** um por segmento (Funcionário, Família e Amigo), com e-mails de teste.

## Sections, blocks e snippets principais / módulos do app

- **Portão do Outlet:** snippet `outlet-gate.liquid`, baseado em `outlet.status` do cliente. Cliente aprovado logado na página de cadastro vai direto para a home; pendente vai direto para a página de "aguardando aprovação"; visitante anônimo vê o formulário. O contador antes do redirecionamento do anônimo para o cadastro subiu de 4 s para 8 s; pendente redireciona sem contador.
- **Cabeçalho restrito** (visitante não logado ou não aprovado): usa o mesmo logo do cabeçalho padrão da loja.
- **Cards de produto:** o selo de desconto soma de forma simples o percentual promocional e o do cluster (50% + 15% = 65%, sem composição); o snippet de preço mostra três preços para quem tem cluster (comparativo original, preço e preço com desconto do cluster) e os dois de sempre para quem não tem.
- **Laudo:** modal na página do produto, alimentado pelo metaobject (ver Dados).

## Decisões de arquitetura

| Data | Decisão | Motivo | Tarefa Jira |
|---|---|---|---|
| 2026-12-01 | Quatro itens exigem desenvolvimento: loja fechada por redirecionamento no tema, laudo na página do produto, limite de compra por cluster e preço por cluster. | Reunião de alinhamento da POC. | CKS-2640 |
| 2026-12-02 | Escopo travado na lista já combinada; preço por nível de defeito e qualquer demonstração conceitual ficam fora. Function Studio e app com Functions descartados. | Decisão do Kariston; a dev store não troca de plano de app. | não informado |
| 2026-12-02 | Clusters como segmentos por tag, com descontos automáticos por segmento criados pela Admin API (30%, 20%, 10%). | A interface do admin não expõe o limite por segmento em descontos automáticos. | não informado |
| 2026-12-03 | Selo de desconto soma simples (promoção + cluster) e o preço mostra três valores para quem tem cluster. | Decisão do Kariston. | não informado |
| 2026-12-07 | Opções do formulário de cadastro: só Funcionário, Familiar e Amigo; o cluster Parceiro vira Amigo, com os mesmos 10%. | Decisão do Kariston. | CKS-2647 |
| 2026-12-07 | Limite de compra igual para todos os clusters: 3 compras em 30 dias. | Decisão do Kariston. | CKS-2647 |
| 2026-12-07 | Laudo montado dinamicamente de um metaobject "Laudo técnico" por produto, com conteúdo fictício nos 5 produtos. | Decisão do Kariston. | CKS-2647 |
| 2026-12-07 | Chat do Shopify Inbox só para clientes logados e aprovados, pela mesma regra do portão do Outlet. | Decisão do Kariston. | CKS-2647 |

## Armadilhas conhecidas

- Filtro de segmento por metafield no editor deu "Invalid syntax": usar tag.
- Descontos automáticos por segmento só aparecem corretamente via Admin API; a interface do admin não mostra a elegibilidade.
- A `main` do tema recebe commits do Shopify bot; `config/settings_data.json` e templates JSON podem sobrescrever a configuração da loja se forem commitados sem intenção.
- O formulário do Shopify Forms não deve mapear `outlet.status` nem `outlet.cluster`.
- A dev store não é produção: nunca apontar CLI, tema ou Flow para outra loja.

## Histórico de mudanças relevantes

| Data | Mudança | Tarefa / PR |
|---|---|---|
| 2026-12-02 | Segmentos por tag e descontos automáticos por cluster criados na dev store; formulário e Flow de solicitação de acesso. | não informado |
| 2026-12-03 | Redirecionamentos do portão do Outlet (cadastro e aguardando aprovação), cabeçalho restrito, selo e preço por cluster nos cards; apresentação da POC ao Grupo Elettromec. | não informado |
| 2026-12-07 | Ajustes pedidos na CKS-2647: opções do cadastro, cluster Amigo, limite de 3 compras em 30 dias, laudo por metaobject e chat do Inbox só para aprovados. Todos os itens entregues; PR #8 (chat do Inbox) mergeado. | CKS-2647 / checkstore/elettromec#8 |
