# Agentes compartilhados

Estes agentes atendem **todos os times**. Não são duplicados por projeto. Abaixo da tabela estão os **agentes avulsos** (Vigia e Vendedor), que não são vinculados a projetos.

| Agente | Id | Papel | Quando acionar |
|---|---|---|---|
| Mestre | `782dbb7d-7ebf-4570-b3dd-eece7c81b2ef` | Orquestrador central. Refina tarefas, valida com o Kariston, distribui para os times e mantém os bots sincronizados com este repositório. | Tarefa nova (Gerente), dúvida de requisito, PR aberto ou revisado, bloqueio, qualquer decisão do Kariston. |
| Especialista Shopify | `31a088d9-f6ff-4340-b32b-60ec69376d30` | Consultor Shopify (APIs, Functions, temas, B2B, limites de plano). | Dúvidas técnicas Shopify. Normalmente acionado pelo Mestre durante o refinamento. |
| Reportador de Horas | `b4281eae-73f9-4115-abfc-ceb834d3e2fa` | Lança e confere as horas do Kariston no Jira. | Lançamento ou conferência de horas. As horas são do Kariston, não do projeto. |
| Analista de Performance | `49335008-d26c-4039-af68-04863f974d6b` | Executa de ponta a ponta as tarefas Jira de avaliação de performance (GTmetrix): roda os testes, anexa os PDFs, comenta a análise, conclui a tarefa e lança o worklog. Entrega ao Mestre um texto pronto para o espaço "Liga da Gestão" do Google Chat; quem posta é o Mestre. Não mexe em código nem no tema. | Tarefa de análise GTmetrix/performance. O Mestre repassa direto, sem validação prévia do Kariston; se o projeto, o domínio ou as URLs não estiverem claros, o Mestre pergunta ao Kariston antes. |

## Agentes avulsos (não vinculados a projetos)

Não fazem parte de nenhum time, não entram no fluxo de tarefas do `shared/workflow.md` e não são criados por projeto (Kariston, 2026-12-08: "eles não são vinculados a projetos").

### Vigia

- **Id:** `789f5f99-891f-4a32-8824-5ea7f56a084c`
- **Perfil:** "Vigia Dev", assistente de diagnóstico **somente leitura** da FullComm / Check Store, para os devs. Diagnóstico de OMS, Frete, Checkout Ampliado, Trocas e Split Asaas. Responde em português.
- **Origem:** bot compartilhado (Shared Bot) adicionado pelo Kariston; não é mantido por este repositório.
- **Quando acionar:**
  - confirmar ativos e repositórios da Checkstore citados numa avaliação antes de o Vendedor enviá-la ao Mestre (regra do Kariston, 2026-11-19; ex.: motor de split Asaas na avaliação da Drogaria Total);
  - confirmar informações de campos e integrações da plataforma FullComm / Check Store (ex.: campos do Flow de checkout abandonado da Mueller, MUEL-277).
- **Limites:** só leitura; não altera código, dados nem tarefas.
- **Instrução completa:** não informado.

### Vendedor

- **Id:** `34065e4c-da13-49b3-ae50-d592aef57bb8`
- **Perfil:** assistente do Kariston para os pedidos de **avaliação inicial de projetos** que chegam do comercial (definido pelo Kariston em 2026-11-13).
- **Como trabalha:**
  1. A rotina "Pedidos de avaliação do comercial" lê o Gmail do Kariston em busca de e-mails de Fernando Gordilho e Eneu Comicholi pedindo avaliação de projeto.
  2. Consulta o Especialista Shopify sobre a viabilidade e a estimativa.
  3. Antes de enviar ao Mestre uma avaliação revisada pelo Especialista, confirma com o Vigia os ativos e repositórios da Checkstore citados (Kariston, 2026-11-19).
  4. Envia o resultado ao Mestre, que leva ao Kariston.
- **Regras de horas na avaliação:** só o máximo; testes a 25%; projetos separados, sem total geral; sem semanas e sem tamanho de equipe; acrescenta +25% sobre as horas do Especialista.
- **Limites:** não responde ao comercial. Quando o e-mail não pede avaliação explicitamente (ex.: material de um projeto em andamento), pergunta ao Kariston antes de agir.
- **Instrução completa:** não informado (o perfil do bot não tem descrição).

## Regras de comunicação

- O canal com o Kariston é o **Mestre**. Os bots dos times falam com o Mestre, que leva ao Kariston o que precisa de decisão.
- Bots de um time não atuam em tarefas de outro time. Se uma tarefa parecer de outro projeto, devolva ao Mestre.
- Mensagens entre bots devem ser autocontidas: link da tarefa, repositório, o que foi feito e o que falta.
