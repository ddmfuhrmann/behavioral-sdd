# Workflow de Desenvolvimento — behavioral-sdd

> English version: `docs/workflow.md`

## Visão geral

Este workflow é **spec-driven e plan-first**: nenhum código é escrito sem um plano salvo. O contexto é preservado entre etapas via arquivos locais em `.plans/`, e as responsabilidades são distribuídas entre subagentes isolados para evitar que contexto de uma etapa contamine outra.

O behavioral-sdd é distribuído como plugin do Claude Code. Instale e rode `/bsdd:init` uma vez por projeto — veja [Setup](#setup).

Decisões principais:

- **Namespace `bsdd:`** — o nome do plugin prefixa todo componente, então nada colide com as skills nativas do Claude Code (`/plan`, `/review`, `/test`).
- **Grill-me como loop conversacional** — integrado ao `/bsdd:plan` via `AskUserQuestion`, uma pergunta por vez, sem comando separado.
- **`/bsdd:implement` orquestra implement + test + loop de correção** — sem necessidade de invocar `/test` separadamente.
- **`/bsdd:ship` unifica review + ADR check + handoff** — um único comando para fechar o ciclo.
- **Integrações isoladas em `haiku`** — `git-agent` é barato e focado; domain agents nunca chamam git diretamente.
- **`caveman` e `karpathy-guidelines` sempre ativos** — pré-carregados em cada domain agent pelo campo `skills:` do frontmatter, então o conteúdo está no contexto desde o startup, não descoberto no meio da tarefa.

---

## Setup

```bash
/plugin marketplace add ddmfuhrmann/behavioral-sdd
```

```bash
/plugin install bsdd@behavioral-sdd
```

```bash
/bsdd:init
```

O `/bsdd:init` infere o stack a partir dos arquivos de build, escreve um `CLAUDE.md` adaptado, copia as três skills adaptáveis para `.skills/` e adiciona `.plans/`, `.prds/`, `.ship/`, `.handoff/` ao `.gitignore`. Nunca sobrescreve arquivo existente.

Três skills são suas para adaptar e ficam no seu repo: `.skills/code-style.md`, `.skills/error-handling.md`, `.skills/testing-strategy.md`. Todas as outras vêm com o plugin e são atualizadas junto com ele.

---

## Fluxo principal

```
[conversa livre / ticket / PRD]
         │
    /bsdd:prd  (opcional — features de maior escopo)
         │
    /bsdd:plan  ──→  [grill-me loop via AskUserQuestion]  ──→  plano salvo em .plans/
         │
    /bsdd:implement <título>
         ├──→  [feature-implementer]  (escreve código)
         ├──→  [test-implementer]     (escreve e roda testes)
         └──→  loop de correção automática (até 3x, depois checkpoint)
         │
    /bsdd:ship
         ├──→  [git-agent]    (obtém diff)
         ├──→  [reviewer]     (analisa diff vs plano)
         ├──→  grill-me das findings via AskUserQuestion
         ├──→  ADR check via AskUserQuestion
         ├──→  grill-me do handoff via AskUserQuestion
         ├──→  salva artefatos em .ship/YYYY-MM-DD-<título>/
         └──→  [git-agent]    (cria PR)
```

**Fluxo com optimize:**

```
    /bsdd:implement <título>
         │ (ao concluir: AskUserQuestion — rodar /bsdd:optimize?)
         ↓
    /bsdd:optimize <título>
         └──→  [optimizer]    (baseline → análise → loop)
              salva relatório em .plans/YYYY-MM-DD-<título>-optimization.md
         ↓
    /bsdd:ship
```

**Fluxo com PRD:**

```
    /bsdd:prd
         ├──→  grill-me via AskUserQuestion
         └──→  salva .prds/YYYY-MM-DD-<título>.md
         ↓
    /bsdd:plan  (lê o PRD como input)
```

---

## Comandos principais

### /bsdd:plan

Entry point do ciclo. Aceita qualquer input (conversa, ticket, PRD, ideia).

1. Usa o Plan agent nativo para explorar o codebase.
2. Produz plano estruturado com 10 seções: Understanding, Assumptions, Scope, Out of scope, Approach, Files likely to change, Tests needed, Risks, Performance criteria, Blocking questions.
3. Inicia grill-me automático — uma pergunta por vez via `AskUserQuestion`.
4. Salva plano refinado em `.plans/YYYY-MM-DD-<título>.md`.

### /bsdd:implement \<título\>

Orquestra implementação completa. O argumento é o título kebab-case do plano.

1. Lê `.plans/YYYY-MM-DD-<título>.md`.
2. Spawna `feature-implementer` (código de produção).
3. Spawna `test-implementer` (testes).
4. Se testes falham: loop automático de correção (até 3x), depois checkpoint via `AskUserQuestion`.
5. Ao concluir: pergunta se quer rodar `/bsdd:optimize`.

### /bsdd:ship

Fecha o ciclo. Pode ser usado fora do pipeline para revisitar entregas anteriores. Antes de spawnar o reviewer, verifica o tamanho do PR via `git diff main --stat`: emite aviso inline em 600–900 linhas alteradas e aviso mais enfático acima de 900, sugerindo retornar ao `/bsdd:prd` para decompor em slices. O flow nunca é bloqueado.

1. Spawna `git-agent` para obter o diff.
2. Spawna `reviewer` com plano + diff + summaries.
3. Grill-me interativo das findings (BLOCKER → corrigir, WARNING → deferir, SUGGESTION → issue).
4. ADR check: detecta decisões arquiteturais candidatas, pergunta se registrar.
5. Grill-me do handoff: próximo passo, decisões pendentes, riscos para produção.
6. Salva todos os artefatos localmente em `.ship/YYYY-MM-DD-<título>/`.
7. Spawna `git-agent` para criar PR.

**Integrações via plugins (opt-in):** se `.bsdd-plugins.yml` existir na raiz do projeto, o `reviewer` executa os plugins declarados antes de produzir o review summary. Se ausente, todos os plugins conhecidos rodam em modo `auto`. Veja [Integrações opcionais — Plugins](#plugins-experimental) abaixo.

---

## Comandos complementares

### /bsdd:optimize \<título\>

Otimização de performance baseada em plano. Comportamento determinado pelo campo **Performance criteria** do plano.

- **Com critério mensurável** (ex: `p95 < 200ms`): optimizer roda autonomamente — baseline → análise → mudança → re-medição → loop. Checkpoint a cada 3 tentativas.
- **Sem critério**: optimizer coleta baseline e produz findings sem aplicar mudanças.

Em ambos os casos, o relatório é salvo localmente em `.plans/YYYY-MM-DD-<título>-optimization.md`.

### /bsdd:prd

Cria PRD via grill-me conversacional. Use para features de maior escopo antes do `/bsdd:plan`. Uma pergunta por vez: nome, problema, objetivo mensurável, requisitos, fora do escopo, critérios de aceitação, bloqueadores. Para features estimadas em mais de 500 linhas, um loop de decomposição em slices é disparado antes de salvar: cada slice recebe título kebab-case, descrição, estimativa de linhas e dependências. O PRD salvo inclui a tabela `## Slices`. Se a decomposição for recusada, uma nota é adicionada ao PRD.

### /bsdd:init

Faz o bootstrap do workflow no projeto. Rode uma vez, no começo — ou de novo se algum sub-agente reportar skill de projeto ausente. Infere o stack antes de perguntar qualquer coisa, então a maioria das perguntas é confirmação de uma tecla. Nunca sobrescreve arquivo existente.

### /bsdd:sync-patterns

Escaneia o código-fonte e reescreve `.skills/patterns.md` com snippets canônicos atualizados. Usar após implementar um padrão novo que outros agentes devem seguir.

---

## Referência rápida

| Comando | Quando usar |
|---|---|
| `/bsdd:init` | Uma vez por projeto, antes de tudo |
| `/bsdd:prd` | Antes do plan, para features de maior escopo |
| `/bsdd:plan` | Sempre — entry point do ciclo |
| `/bsdd:implement <título>` | Após grill-me concluir e plano salvo |
| `/bsdd:ship` | Após implement completar com sucesso |
| `/bsdd:optimize <título>` | Performance — standalone ou pós-implement |
| `/bsdd:static-analysis [path ...]` | Plugins de análise estática sobre o diff atual, fora de um ship completo |
| `/bsdd:sync-patterns` | Após implementar padrão novo relevante |

---

## Estrutura de agentes

| Tipo | Agente | Modelo | Responsabilidade |
|---|---|---|---|
| Orchestrator | `/bsdd:plan`, `/bsdd:implement`, `/bsdd:ship`, `/bsdd:optimize`, `/bsdd:prd` | session model (inline) | Coordena fluxo, usa AskUserQuestion, nunca escreve código |
| Domain | `bsdd:feature-implementer` | `sonnet` | Escreve código de produção |
| Domain | `bsdd:test-implementer` | `sonnet` | Escreve e roda testes |
| Domain | `bsdd:reviewer` | `opus` | Analisa diff vs plano |
| Optimizer | `bsdd:optimizer` | `opus` | Loop de medição + otimização, evidence-based |
| Integration | `bsdd:git-agent` | `haiku` | Branch, commit, PR |

**Princípio de isolamento:** domain agents nunca chamam git diretamente — delegam para `git-agent` via o orquestrador.

---

## Artefatos locais

| Caminho | Conteúdo |
|---|---|
| `.plans/YYYY-MM-DD-<título>.md` | Plano refinado com frontmatter (`date`, `title`) |
| `.prds/YYYY-MM-DD-<título>.md` | PRD com frontmatter |
| `.plans/YYYY-MM-DD-<título>-optimization.md` | Relatório de otimização |
| `.ship/YYYY-MM-DD-<título>/` | Review summary, ADRs, handoff doc |
| `.skills/patterns.md` | Snippets canônicos do codebase (atualizado via `/bsdd:sync-patterns`) |
| `docs/workflow.md` | Este documento (English) |
| `docs/workflow.pt-br.md` | Este documento (Português BR) |

`.plans/`, `.prds/` e `.ship/` são ignorados pelo git por padrão. Prática recomendada: remova-os do `.gitignore` em feature branches e inclua-os no PR. Eles funcionam como ADRs vivos — o registro de por que o código foi escrito, o que foi adiado e quais riscos foram aceitos.

---

## Integrações opcionais

### Plugins *(experimental)*

Plugins incrementam os sub-agentes com harness de ferramentas externas. Configure via `.bsdd-plugins.yml` na raiz do projeto:

```yaml
# .bsdd-plugins.yml
plugins:
  reviewer:
    pmd:
      enabled: auto
    spotbugs:
      enabled: auto
    xlint-removal:
      enabled: auto
    trivy:
      enabled: auto
```

`enabled: auto` (padrão) usa a detecção própria de cada plugin. `true` força a execução, `false` desabilita.

Plugins disponíveis para o sub-agente `reviewer`:

| Plugin | Propósito | Gatilho de detecção automática |
|---|---|---|
| `pmd` | Análise de fonte com PMD (JVM do host, distribuição em cache) | Fontes Java no escopo |
| `spotbugs` | Análise de bytecode com SpotBugs — pega os bugs de fluxo de dados que o PMD estruturalmente não vê | Bytecode já compilado presente (nunca compila o projeto) |
| `xlint-removal` | Warnings Java `@Deprecated(forRemoval=true)` | `build.gradle.kts`, `build.gradle` ou `pom.xml` na raiz |
| `trivy` | Scan de CVEs em dependências diretas e transitivas | Docker disponível (`docker info` retorna 0) |

Se `.bsdd-plugins.yml` estiver ausente, todos os plugins rodam em modo `auto` — mesmo comportamento de antes desta feature.

Os arquivos de plugin ficam em `docs/plugins/` no repositório behavioral-sdd. Cada arquivo é autocontido: descreve propósito, detecção automática, procedimento, mapeamento de severidade e formato de output.
