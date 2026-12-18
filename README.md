# workspace-medsafari

Workspace para entregar features com três agentes do Claude Code e revisão humana obrigatória entre as etapas. O código de produto não fica aqui: cada serviço é um repositório git independente em `repos/<nome>/`. Este repositório guarda os agentes, o conhecimento, os artefatos das demandas e o contrato de estado.

Fluxo:

```
/tiger -> revisão humana -> /turtle -> revisão humana
       -> /termite (PLAN -> CODE TDD -> VERIFY) -> graphify manual -> done -> archived
```

## O que é e o que não é

- É o processo de entrega, não o produto. Não há build nem testes da aplicação neste repositório.
- A fonte de verdade de cada demanda é `artifacts/active/<ref>/demand-context.json`: status, histórico, aprovações, branches e graphify. Se o JSON divergir da realidade, os gates param ou avançam errado.
- Nenhum agente assume a etapa seguinte sem aprovação humana explícita registrada em `approvals[]`. O Termite também pausa depois do plano e depois da verificação.
- Estado atual: fase 1 concluída; fase 2 materializada (skills, guias e templates).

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
| `docs/decisions/` | Decisões de arquitetura, split e fases |
| `docs/manuals/agentic-workflow-map.html` | Mapa visual do fluxo |
| `scripts/link_dev_repos.py` | Cria symlinks em `repos/` a partir de `scripts/dev-repos.json` |
| `repos/<nome>/` | Repositórios de código, ignorados pelo git deste workspace |

## Passo a passo de uma demanda

### 1. Preparar repositório e graphify

1. Clone o repositório em `repos/<nome>/` ou crie um symlink:

   ```bash
   python3 scripts/link_dev_repos.py --dry-run
   python3 scripts/link_dev_repos.py
   ```

   O script lê `scripts/dev-repos.json`. Use `--force` para substituir um link existente e `--remove` para removê-lo.

2. Gere o graphify do repositório (skill graphify) e grave a saída em `knowledge/repositories/<nome>/graphify-out/`.
3. Sem `graphify-out` não vazio, o Turtle para no preflight. Sem repositório clonado, Turtle e Termite não avançam.

### 2. Abrir a demanda com o Tiger

1. Invoque `/tiger` passando o texto, o arquivo ou o ticket da demanda.
2. O Tiger faz o intake, pergunta apenas lacunas reais (máximo 8), define `demandType` e repositórios e cria `artifacts/active/<ref>/demand-context.json` com status `tiger_in_progress`.
3. Ele produz `delivery/01-functional-stories.md` com regras de negócio, critérios de aceitação em Gherkin e casos de uso, e muda o status para `tiger_review`.
4. Revise. Aprove explicitamente para registrar `tiger_review` em `approvals[]`; pedir mudanças devolve o status para `tiger_in_progress`.

### 3. Especificar com o Turtle

1. Rode `/turtle <ref>`.
2. O Turtle lê o graphify primeiro e o código apenas onde o grafo aponta, escreve `delivery/02-tech-spec.md` com impactos por camada, diagramas de sequência Mermaid, decomposição de trabalho e inferências `[INF-xx]`.
3. O status vai para `turtle_review`. Revise a spec.
4. Só depois da aprovação (`turtle_review`) o Turtle cria a branch `<tipo>/<slug>` em cada repositório afetado e define o status `termite_plan`.

### 4. Implementar com o Termite

1. Rode `/termite <ref>`.
2. PLAN: gera `delivery/03-implementation-plan.md` e para no checkpoint `termite_plan`.
3. CODE: implementa tarefa por tarefa em TDD (RED, GREEN, REFACTOR), com um Conventional Commit por tarefa e `LEFTHOOK=0`.
4. VERIFY: roda testes, lint e hooks, grava `delivery/04-verification-report.md` com saída real dos comandos e para no checkpoint `termite_verify`.
5. Falha na verificação volta para a tarefa afetada. O limite é 2 retentativas (`verifyRetries`); depois disso, o Termite para e reporta.

Testes de integração só entram quando a tarefa toca `crates/adapters-postgres/` ou `migrations/`; nesse caso o Docker precisa estar disponível.

### 5. Fechar a demanda

1. O Termite muda o status para `awaiting_graphify` e pede que você rode o graphify nos repositórios alterados.
2. Rode o graphify e grave a saída em `knowledge/repositories/<nome>/graphify-out/`.
3. Confirme explicitamente. O Termite registra a confirmação, muda para `done`, move a pasta para `artifacts/archive/<ref>/` e muda para `archived`.
4. O workspace não é commitado sem pedido explícito.

### Validar o `demand-context.json` manualmente

```bash
npx --yes -p ajv-cli@5 -p ajv-formats ajv validate \
  --spec=draft2020 -c ajv-formats \
  -s schemas/demand-context.schema.json \
  -d artifacts/active/<ref>/demand-context.json
```

O comando deve imprimir `valid`. Toda edição do JSON deve ser seguida dessa validação.

## Gates e estados

| Status | Quem atua | Próxima ação |
|---|---|---|
| `created`, `tiger_in_progress` | Tiger | Produzir as histórias funcionais |
| `tiger_review` | Humano | Aprovar ou pedir mudanças |
| `turtle_in_progress` | Turtle | Produzir a tech spec |
| `turtle_review` | Humano | Aprovar a spec; só então criar branches |
| `termite_plan` | Termite, depois humano | Produzir e aprovar o plano de implementação |
| `termite_code` | Termite | Implementar em TDD |
| `termite_verify` | Termite, depois humano | Verificar e aprovar a verificação |
| `awaiting_graphify` | Humano | Rodar o graphify e confirmar |
| `done`, `archived` | Termite | Encerrar e arquivar |

Transições não podem pular estados e precisam registrar `{from, to, at, by}` em `history[]`. Aprovações só entram em `approvals[]` depois de aprovação humana explícita.

## Histórias divididas

Uma demanda `fullstack` pode ser dividida em partes executadas em sequência, cada uma com o fluxo completo.

```
artifacts/active/<slug>/
├── 00-split.md
├── delivery/  design/          entradas comuns, sem demand-context.json
├── <parte-1>/{delivery,design,demand-context.json}
└── <parte-2>/{delivery,design,demand-context.json}
```

- Invoque `/tiger <slug>/<parte>`, depois `/turtle` e `/termite` com a mesma referência.
- Cada parte tem `part`, `dependsOn`, `demandType`, branches, aprovações e graphify próprios.
- `dependsOn` exige que as partes anteriores estejam `done` ou `archived`.
- A branch é `<tipo>/<slug>-<parte>`, por exemplo `feat/login-register-backend`.
- Arquive cada parte ao fechar; a raiz do workspace só é arquivada quando a última parte fecha.
- Regras completas em `docs/decisions/split-stories.md`.

## Adicionar um repositório

1. Clone em `repos/<nome>/` ou aponte um symlink com `scripts/link_dev_repos.py`.
2. Gere o graphify em `knowledge/repositories/<nome>/graphify-out/`.
3. Informe `{name, path, graphifyPath}` em `targetRepositories[]` no `demand-context.json`.
4. Tudo em `repos/` é ignorado pelo git deste workspace, exceto `repos/README.md`.

## RTK (opcional)

Instalação:

- Windows: `winget install rtk-ai.rtk`
- macOS/Linux: `brew install rtk`
- Alternativa: `cargo install --git https://github.com/rtk-ai/rtk`

Verifique com `rtk --version` e `rtk gain`. Não use `cargo install rtk` (instala outro pacote) nem `rtk init -g` (grava arquivos globais). O hook é fail-open: sem RTK, os comandos rodam normalmente. Limitação: Read, Grep e Glob não passam pelo hook; para leituras em massa, prefira shell. Detalhes em `docs/research/rtk-setup.md`.

## Referências

- `CLAUDE.md`: regras operacionais do workspace.
- `docs/manuals/agentic-workflow-map.html`: mapa visual do fluxo e dos gates.
- `docs/decisions/phase-2-decisions.md`: decisões de stack, testes e workflow.
- `docs/decisions/backend-modules.md`: organização do backend em módulos.
- `docs/decisions/split-stories.md`: split em partes.
- `knowledge/guides/GAPS.md`: conflitos e itens `[PROPOSED]`.
- `schemas/demand-context.schema.json`: contrato de estado.
- `skills-lock.md`: skills e ferramentas vendorizadas.
