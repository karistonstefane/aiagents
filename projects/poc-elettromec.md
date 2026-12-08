# Projeto: POC - Elettromec

## Identificação

- **Nome do time:** POC - Elettromec
- **Cliente:** Grupo Elettromec (e-commerce Outlet; POC Shopify Plus B2C, organizada com o Fernando Gordilho)
- **Tipo:** POC de **configuração nativa** na dev store (segmentos, descontos automáticos, metafields, Shopify Forms, Flow) e de **tema** (repositório próprio)
- **Bots (4):** `Gerente - Elettromec`, `Designer - Elettromec`, `Dev - Elettromec` e `Revisor - Elettromec` (ids no `registry.json`; mesmo padrão do time da POC Flamengo)

## Loja(s)

- **Loja:** `elettromec-z0ddhr6g.myshopify.com`: **dev store, não é produção**.
- **Domínio:** não informado (usar só a dev store)
- **Tema publicado / base:** tema da dev store ligado ao repositório (os commits do Shopify bot citam o tema `elettromec/main`). Nome da base do tema: não informado.
- **Plano:** Shopify Plus no contexto do cliente; clientes são pessoas, não companies (B2C). A dev store não troca de plano de app, por isso o Function Studio foi descartado.

## Repositório

- **Local:** `C:\Users\Kariston\projects\poc-elettromec` (informado pelo Kariston em 2026-12-03). Trabalhe sempre dentro dessa pasta, sem criar pastas ou arquivos soltos na raiz de `projects`.
- **GitHub:** `checkstore/elettromec` (PR #8 da CKS-2647 mergeado em 2026-12-07)
- **Branch base:** `main`. Recebe commits automáticos do Shopify bot ("Update from Shopify for theme elettromec/main").

## Revisão

- **revisor:** `bot` (`Revisor - Elettromec` revisa o `Dev - Elettromec`: configuração na loja e código do tema)
- **revisor_github:** não se aplica
- **deploy:** Kariston (publicar tema, formulário, Flow ou qualquer mudança visível ao cliente só com pedido explícito dele)

## Design

- **designer:** `sim`
- **figma:** não informado

Sem Figma, o Designer parte do tema da dev store e do formulário do Shopify Forms. Cobre a vitrine, as páginas de cadastro e de "aguardando aprovação", a exibição do laudo e do preço, e o visual do formulário.

## Arquitetura

- **Arquivo:** [`projects/poc-elettromec.arquitetura.md`](./poc-elettromec.arquitetura.md). Leia antes de refinar, desenhar ou implementar.

## Jira

- **Projeto / prefixo:** sem projeto próprio. Tarefas da POC: `CKS-2640` (POC ELETTROMEC), `CKS-2646` e `CKS-2647` (ajustes da POC, aberta pela Marina). Reuniões internas da Checkstore: `CKS-2623`.
- **Filtro do Gerente:** não há (sem projeto próprio). O Gerente só acompanha o que o Mestre enviar como POC Elettromec e avisa sobre comentários e mudanças nessas tarefas.
- **Reuniões externas:** não informado.

## Contatos

- Fernando Gordilho: organizou a POC, respondeu as perguntas de requisito e enviou o guia de regras do Outlet (papel formal: não informado)
- Alexsander Santos: convite da apresentação da POC ao Grupo Elettromec (papel: não informado)
- Mayara Silveira: apoiou o cadastro na loja (laudo em metacampo e Flow de aprovação pré-existente)
- Demais contatos: não informado

## Convenções

- Branch: `<tipo>/<CHAVE>-<slug>` (ex.: `feat/CKS-2647-<slug>`). Commits com a chave do Jira. PR contra `main`, com roteiro de teste e preview em **tema não publicado**.
- Na loja: **query antes de mutation**; mutações no CLI só com `--allow-mutations` e só no que o Kariston aprovou; registrar todo ID criado ou alterado no relatório ao Mestre.

## Regras específicas

- **Escopo fechado.** É uma POC; o projeto formal só começa depois da assinatura do contrato. Fazer só o que já foi combinado e o que o Kariston aprovar. Sem demonstração conceitual e sem abrir próxima fase.
- **Fora da POC:** regras de preço por nível de defeito do guia do Gordilho. Function Studio e app com Shopify Functions foram descartados: descontos, limite e elegibilidade são **nativos** (segmentos, descontos automáticos, metafields, Forms, Flow e a regra de checkout que o Kariston configurar). Documentos de requisitos que ainda falam de Function ou app custom não se implementam como estavam.
- **Só a dev store.** Nunca apontar CLI, tema ou Flow para outra loja.
- **Descontos automáticos**, nunca por código, salvo pedido do Kariston.
- **Preview do tema:** nunca no tema publicado.
- Nunca commitar `.env`, tokens ou credenciais da loja.

## Pendências conhecidas

- Projeto Jira próprio: não existe.
- Itens do CKS-2647 deixados para depois (decisão do Kariston, 2026-12-07): WhatsApp e os manuais do assistente de IA.
- Reuniões externas e GP do cliente: não informado.
