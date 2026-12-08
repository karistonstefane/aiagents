# Projetos arquivados

Aqui ficam os times de bots que **não vamos mais mexer**. Arquivar um time significa:

1. **Guardar as informações:** o arquivo do projeto, a arquitetura e, principalmente, a **instrução completa e o perfil de cada bot** do time, para recriá-los iguais se for preciso.
2. **Excluir os bots** do time. A exclusão é feita pelo Kariston, **depois do merge** do PR que arquiva o time.
3. **Não atualizar mais.** Os arquivos daqui são um registro do estado final; os bots ativos não os leem como instrução.

Nas palavras do Kariston (2026-12-08): "o projeto será arquivado, então precisamos também criar dentro do aiagents uma parte para projetos arquivados, que não vamos mais mexer, e guardar as informações e excluir os bots, e caso precise recriar os bots temos essa documentação guardada."

## Estrutura

```
projects/arquivados/
├── README.md                          # este arquivo
└── <slug>/
    ├── <slug>.md                      # arquivo do projeto (estado final)
    ├── <slug>.arquitetura.md          # arquitetura (estado final)
    └── bots/
        ├── README.md                  # lista dos bots (nome, id arquivado) e como recriar
        ├── perfis.json                # nome, descrição e aparência de cada bot
        └── <papel>.md                 # instrução completa de cada bot
```

## Como recriar um time arquivado

1. Confirme com o Kariston que o time volta a existir.
2. Leia `<slug>/bots/README.md` e o `<slug>.md`: o arquivo do projeto tem o estado mais recente (repositórios, Jira, regras). Se a instrução de algum bot estiver desatualizada em relação a ele, ajuste a instrução antes de recriar.
3. Para cada bot, crie um bot novo com o **nome**, a **descrição** e a aparência de `perfis.json`, e guarde a instrução em `/home/box/aiagents-bots/<slug>/<papel>.md` (a descrição aponta para esse caminho).
4. Os ids dos bots novos serão outros. Atualize os ids dentro das instruções e das descrições (Mestre, Especialista Shopify e Reportador de Horas continuam os mesmos, ver `shared/agentes-compartilhados.md`).
5. Num PR no `aiagents`, mova o time de volta para `projects/`, atualize o `registry.json` (`status`, caminhos e ids novos) e o README, seguindo `docs/criar-time-de-bots.md`.

## Times arquivados

| Time | Pasta | Arquivado em | Motivo |
|---|---|---|---|
| POC - Flamengo | [`poc-flamengo/`](./poc-flamengo/) | 2026-12-08 | A Checkstore saiu do projeto Flamengo em 2026-11-26 e perdeu o acesso de administrador à loja. |
