# workspace-medsafari

Workspace para entregar features com três agentes do Claude Code e revisão humana obrigatória entre as etapas. O código de produto não fica aqui: cada serviço é um repositório git independente em `repos/<nome>/`, e não há build nem testes da aplicação neste repositório. Aqui ficam os agentes, o conhecimento, os artefatos das demandas e o contrato de estado.

## Como funciona

Três agentes, um por etapa: **Tiger** transforma a demanda em histórias funcionais; **Turtle** converte as histórias aprovadas em tech spec; **Termite** implementa a spec em TDD e verifica. Entre cada etapa há um gate humano — e o Termite também pausa depois do plano e da verificação.

![Fluxo Tiger → Turtle → Termite com gates humanos](docs/manuals/agentic-workflow-map.svg)

<p align="center"><sub>Fonte editável: <code>docs/manuals/agentic-workflow-map.html</code> · imagem: <code>docs/manuals/agentic-workflow-map.svg</code></sub></p>

| Etapa | Agente | Entrega | Status |
|---|---|---|---|
| Histórias funcionais | Tiger | `delivery/01-functional-stories.md`: regras de negócio, critérios em Gherkin, casos de uso e tarefas funcionais | `tiger_review` |
| Tech spec | Turtle | `delivery/02-tech-spec.md`: impacto por camada, diagramas de sequência Mermaid, decomposição e inferências `[INF-xx]` | `turtle_review` |
| Plano | Termite | `delivery/03-implementation-plan.md` | `termite_plan` |
| Implementação | Termite | Código e testes em TDD (RED → GREEN → REFACTOR), um Conventional Commit por tarefa | `termite_code` |
| Verificação | Termite | `delivery/04-verification-report.md` com a saída real de testes, lint e hooks | `termite_verify` |
| Graphify | Humano | `knowledge/repositories/<nome>/graphify-out/` atualizado | `awaiting_graphify` |

A fonte de verdade de cada demanda é `artifacts/active/<ref>/demand-context.json`: status, histórico, aprovações, branches e graphify. Nenhum agente assume a etapa seguinte sem aprovação humana explícita registrada em `approvals[]`; se o JSON divergir da realidade, os gates param ou avançam errado.

Internamente, o trabalho mecânico (pastas, validações, comandos, commits e operações git) é delegado ao subagente `file-operator` (haiku), e análises isoladas ao `deep-thinker` (sonnet); a sessão principal (sonnet) escreve os entregáveis e toma as decisões.

## Pré-requisitos

| Item | Uso | Obrigatório |
|---|---|---|
| Claude Code | Executa as skills `/tiger`, `/turtle` e `/termite` | Sim |
| `git` | Repositórios, branches e commits | Sim |
| `npx` | Validação do `demand-context.json` com `ajv` | Sim |
| Repositórios em `repos/<nome>/` | Código alvo das demandas | Sim, a partir do Turtle |
| Graphify em `knowledge/repositories/<nome>/graphify-out/` | Mapa usado pelo Turtle | Sim, a partir do Turtle |
| Docker | Testes de integração do Termite | Só quando a tarefa toca persistência |
| RTK | Compressão de saída de shell | Opcional |

## Primeira demanda

O ciclo completo, do zero ao arquivamento.

**1. Prepare o repositório e o graphify.** Clone o serviço em `repos/<nome>/` ou crie um symlink com o script:

```bash
python3 scripts/link_dev_repos.py --dry-run
python3 scripts/link_dev_repos.py
```

O script lê `scripts/dev-repos.json`; use `--force` para substituir um link existente e `--remove` para removê-lo. Depois, gere o graphify do repositório em `knowledge/repositories/<nome>/graphify-out/`. Sem graphify o Turtle para no preflight; sem repositório, Turtle e Termite não avançam.

**2. Abra a demanda com o Tiger.** Invoque `/tiger` com o texto, arquivo ou ticket. O Tiger faz o intake, pergunta apenas lacunas reais em uma rodada, define `demandType` e repositórios, e cria o `demand-context.json` e o `01-functional-stories.md`. O status vai para `tiger_review`; o registro `tiger_review` só entra em `approvals[]` depois que você aprova explicitamente.

**3. Especifique com o Turtle.** Rode `/turtle <ref>`. O Turtle lê o graphify primeiro e o código apenas onde o grafo aponta, escreve a tech spec e para em `turtle_review`. Só depois que você aprova (`turtle_review` em `approvals[]`) ele cria a branch `<tipo>/<slug>` em cada repositório afetado e passa o status para `termite_plan`.

**4. Implemente com o Termite.** Rode `/termite <ref>`. O PLAN gera o plano e para em `termite_plan`; o CODE implementa tarefa por tarefa em TDD, com um Conventional Commit por tarefa (`LEFTHOOK=0`); o VERIFY roda testes, lint e hooks, grava o relatório com a saída real e para em `termite_verify`. Falha na verificação volta para a tarefa afetada; depois de 2 retentativas (`verifyRetries`), o Termite para e reporta.

Testes de integração (testcontainers + Postgres) só entram quando a tarefa toca `crates/adapters-postgres/` ou `migrations/`; nesse caso o Docker precisa estar disponível.

**5. Feche a demanda.** O Termite pede o graphify dos repositórios alterados e fica em `awaiting_graphify`. Rode o graphify, grave a saída em `knowledge/repositories/<nome>/graphify-out/` e confirme; ele registra a confirmação, muda para `done`, move a pasta para `artifacts/archive/<ref>/` e finaliza em `archived`.

O workspace não é commitado sem pedido explícito.

## Gates e estados

```
created
  → tiger_in_progress → tiger_review
  → turtle_in_progress → turtle_review
  → termite_plan → termite_code ⇄ termite_verify
  → awaiting_graphify → done → archived
```

- Transições não pulam estados e gravam `{from, to, at, by}` em `history[]`.
- Aprovações só entram em `approvals[]` depois de aprovação humana explícita, no formato `{stage, approver, date}`; os valores de `stage` são `tiger_review`, `turtle_review`, `termite_plan` e `termite_verify`.
- Cada agente recusa uma demanda fora do status de entrada e indica o comando certo.
- Toda edição do `demand-context.json` deve ser seguida da validação:

```bash
npx --yes -p ajv-cli@5 -p ajv-formats ajv validate \
  --spec=draft2020 -c ajv-formats \
  -s schemas/demand-context.schema.json \
  -d artifacts/active/<ref>/demand-context.json
```

O comando deve imprimir `valid`. O contrato completo está em `schemas/demand-context.schema.json`.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `.claude/skills/{tiger,turtle,termite}` | Os três agentes, com passos, `customize.toml` e regras de gate |
| `.claude/agents/` | Subagentes de roteamento: `file-operator` (haiku) e `deep-thinker` (sonnet) |
| `.claude/hooks/rtk-rewrite.sh` | Hook PreToolUse do RTK, fail-open |
| `artifacts/active/<ref>/` | Demanda em andamento: `delivery/`, `design/`, `demand-context.json` |
| `artifacts/archive/<ref>/` | Demanda encerrada, com o mesmo conteúdo |
| `knowledge/guides/` | Guias por tipo: `commons`, `backend`, `database`, `frontend` |
| `knowledge/templates/` | Modelos usados pelo Tiger |
| `knowledge/repositories/<nome>/graphify-out/` | Saída do graphify por repositório |
| `schemas/demand-context.schema.json` | Contrato do `demand-context.json` e da máquina de estados |
| `docs/` | Decisões (`decisions/`), manual visual (`manuals/`) e pesquisa (`research/`) |
| `scripts/link_dev_repos.py` | Cria symlinks em `repos/` a partir de `scripts/dev-repos.json` |
| `repos/<nome>/` | Repositórios de código, ignorados pelo git deste workspace |

## Histórias divididas

Uma demanda `fullstack` pode ser dividida em partes executadas em sequência, cada uma com o fluxo completo e seu próprio `demand-context.json`.

```
artifacts/active/<slug>/
├── 00-split.md
├── delivery/  design/          entradas comuns, sem demand-context.json
├── <parte-1>/{delivery,design,demand-context.json}
└── <parte-2>/{delivery,design,demand-context.json}
```

- A referência é `<slug>/<parte>`, por exemplo `/tiger login-register/backend`; `/turtle` e `/termite` recebem a mesma referência.
- `dependsOn` exige que as partes anteriores estejam `done` ou `archived`.
- A branch é `<tipo>/<slug>-<parte>`, por exemplo `feat/login-register-backend`.
- Arquive cada parte ao fechar; a raiz do workspace só é arquivada quando a última parte fecha.
- Regras completas em `docs/decisions/split-stories.md`.

## Adicionar um repositório

1. Clone em `repos/<nome>/` ou aponte um symlink com `scripts/link_dev_repos.py`.
2. Gere o graphify em `knowledge/repositories/<nome>/graphify-out/`.
3. Informe `{name, path, graphifyPath}` em `targetRepositories[]` no `demand-context.json`.

Tudo em `repos/` é ignorado pelo git deste workspace, exceto `repos/README.md`.

## RTK (opcional)

RTK comprime a saída de comandos de shell. Instale com `winget install rtk-ai.rtk` (Windows), `brew install rtk` (macOS/Linux) ou `cargo install --git https://github.com/rtk-ai/rtk`, e verifique com `rtk --version` e `rtk gain`. Não use `cargo install rtk` (instala outro pacote) nem `rtk init -g` (grava arquivos globais). O hook é fail-open e não cobre Read, Grep e Glob; para leituras em massa, prefira shell. Detalhes em `docs/research/rtk-setup.md`.

## Referências

- `CLAUDE.md`: regras operacionais do workspace.
- `docs/manuals/agentic-workflow-map.html`: mapa visual do fluxo e dos gates.
- `docs/decisions/phase-2-decisions.md`: decisões de stack, testes e workflow.
- `docs/decisions/backend-modules.md`: organização do backend em módulos.
- `docs/decisions/split-stories.md`: split em partes.
- `schemas/demand-context.schema.json`: contrato de estado.
- `knowledge/guides/GAPS.md`: conflitos e itens `[PROPOSED]`.
- `skills-lock.md`: skills e ferramentas vendorizadas.
