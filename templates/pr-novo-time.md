# Modelo: descrição do PR de time novo no `aiagents`

> Título: `docs(<slug>): adiciona time <Tipo> - <Cliente>`. Branch: `docs/<slug>-novo-time`. Este PR **não** é citado em PR nem em tarefa de desenvolvimento.

```markdown
## O que muda

Adiciona o time **<Tipo> - <Cliente>** ao repositório:

- `projects/<slug>.md`: arquivo do projeto (loja, repositório `checkstore/<repo>`, base `<branch>`, Jira `<PREFIXO>`, Revisão `<bot|github>`, deploy `<quem>`, Design `<sim|não>`).
- `projects/<slug>.arquitetura.md`: arquitetura inicial.
- `registry.json`: entrada `<slug>` no fim de `projects` (ids `<null | preenchidos>`).
- `README.md`: árvore de Estrutura e tabela de Times.

## Por quê

<Contexto da criação do time e a decisão do Kariston, nas palavras dele.>

## Como conferir

1. Ler `projects/<slug>.md` e `projects/<slug>.arquitetura.md`.
2. `registry.json` continua um JSON válido e só ganhou a entrada `<slug>`.
3. Nenhuma credencial nos arquivos.

## Pendências para o Kariston

- Merge manual.
- <Itens `A CONFIRMAR` do arquivo do projeto.>
```
