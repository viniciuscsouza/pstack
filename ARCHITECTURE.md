# Arquitetura e Mapa de Proveniência — `hardmode` (Port do `pstack` v0.15.51)

Port redesenhado do `pstack` (`v0.15.51`) para uma **skill única autocontida**, 100% em PT-BR (mantendo nomes técnicos consagrados em inglês) e compatível com qualquer agente de IA que suporte o padrão `SKILL.md`, operando sem atalhos, sem pular etapas e sem facilitar a própria vida.

## Decisões Arquiteturais Fechadas
1. **Empacotamento:** Skill única autocontida (`hardmode/SKILL.md` + subpastas relativas `principles/`, `workflows/`, `playbooks/`, `references/`, `scripts/`).
2. **Modelos:** Papéis abstratos (`principal`, `worker-rápido`, `painel-diverso`) sem slugs proprietários nem `pstack-models.mdc`.
3. **Ferramentas e Degradação Graciosa:** Capacidades agnósticas separando **ferramenta auxiliar ausente** (fallback explícito com `Ignorado neste ambiente`) de **gate de verificação ausente** (nunca aprova como `PASS` — marca `INCONCLUSIVE` / `NÃO VERIFICADO`).
4. **Escopo:** Portadas **100% das skills agnósticas** do `pstack` v0.15.51; descartados apenas fluxos exclusivos de nuvem/automações do Cursor ou ferramental binário externo pesado.
5. **Idioma e Nomenclatura:** PT-BR limpo sem jargões próprios (`poteto`, `comment-sicko`, `unslop`, `ketchup`, `bro`), mantendo nomes técnicos consagrados em inglês (`bug-fix`, `feature`, `refactoring`, `arena`, `swarm`, `interrogate`, `tdd`, etc.).

---

## Mapa de Camadas

| Camada | Escopo | Status |
| :--- | :--- | :--- |
| **Camada 1 — Núcleo Orquestrador** | `hardmode/SKILL.md`, `hardmode/worker.md` | **Concluída** |
| **Camada 2 — Princípios Folha (`principles/`)** | Port dos 24 princípios em PT-BR (Núcleo, Arquitetura, Verificação, Delegação e Meta) | **Concluída** |
| **Camada 3 — Workflows Nucleares (`workflows/`)** | 14 workflows iniciais (`architect`, `arena`, `swarm`, `interrogate`, `code-cleanup`, `prose-cleanup`, `technical-writing`, `tdd`, `blast-radius`, `benchmark-checklist`, `decision-log`, `figure-it-out`, `how`, `why`) | **Concluída** |
| **Camada 4 — Playbooks (`playbooks/`)** | 18 playbooks universais em PT-BR sem dependências Cursor-only | **Concluída** |
| **Camada 5 — Scripts Determinísticos (`scripts/`)** | `log.sh`, `validate-hardmode.sh`, `worktree-audit.sh`, `watch-pr` + pacote `watch_pr/` (Python stdlib + 20 testes `unittest`) | **Concluída** |
| **Camada 6 — Expansão Agnóstica Completa & Governança** | Endurecimento de degradação graciosa em `SKILL.md` + 3 arquivos `references/` + 17 workflows agnósticos (`bot-review-triage`, `typescript-best-practices`, 4 skills de verificação E2E/formal, `correct`, `no-prose`, `reflect`, `sharpen`, `reframe`, `in-your-own-words`, `plain-language`, `teach`, `catch-up`, `recall`, `help`) | **Concluída** |

---

## Mapa de Proveniência (Mesclados, Renomeados e Referências)

| Artefato no `hardmode` | Origem no `pstack` v0.15.51 | Mudança Estrutural |
| :--- | :--- | :--- |
| `SKILL.md` | `skills/poteto-mode/SKILL.md` | Papéis abstratos, degradação graciosa com trava `INCONCLUSIVE`, índice de 18 playbooks + 31 workflows + 24 princípios |
| `worker.md` | `skills/poteto-mode/worker.md` | Tradução integral; permite override explícito de draft PR apenas quando exigido pelo kickoff |
| `workflows/code-cleanup.md` | `skills/no-comments/SKILL.md` + `agents/comment-sicko.md` + limpeza pré-commit (substitui `/deslop`) | Funde auditoria cética de comentários/supressões + limpeza de ruído sem agente proprietário nem `cursor-team-kit` |
| `workflows/prose-cleanup.md` | `skills/unslop/SKILL.md` | Adaptado para prosa técnica em PT-BR preservando o catálogo anti-AI-slop |
| `workflows/decision-log.md` | `skills/show-me-your-work/SKILL.md` + `scripts/log.sh` | Remove acoplamento a `~/.cursor/projects/*/agent-transcripts/` |
| `workflows/bot-review-triage.md` | `skills/poteto-mode/references/bugbot-triage.md` | Generalizado para qualquer bot de revisão de código/PR |
| `workflows/plain-language.md` | `skills/bro/SKILL.md` | Renomeado removendo gíria |
| `workflows/catch-up.md` | `skills/ketchup/SKILL.md` | Renomeado removendo trocadilho em inglês |
| `workflows/help.md` | `skills/poteto-help/SKILL.md` | Reorientado para onboarding e roteamento no `hardmode` *(condensação intencional: removidos blocos de instalação, `setup-pstack`, custos e Custom Modes exclusivos de Cursor/Claude Code)* |
| `playbooks/pr-babysit.md` | `skills/poteto-mode/playbooks/babysit.md` | Integrado com `scripts/watch-pr` (Python) e `workflows/bot-review-triage.md`; sem `Origin CLI` |
| `references/typescript-patterns.md` | `skills/typescript-best-practices/references/patterns.md` | Portado integralmente com blocos Evite/Prefira e linkado por `workflows/typescript-best-practices.md` |
| `references/feature-map-template.md` | `skills/create-verification-skill/references/feature-map-example/README.md` | Generalizado para qualquer app/harness em `workflows/create-verification-skill.md` *(condensação intencional: consolida o contrato estrutural do `README.md`, sem portar os 2 exemplos fictícios `create-note.md` e `search.md` do app Notes)* |
| `references/prompting-and-recipes.md` | `skills/poteto-help/references/prompting.md` + `recipes.md` | Unificado e reescrito para comandos do `hardmode` |
| `scripts/watch-pr` + `watch_pr/` | `skills/poteto-mode/scripts/watch-pr/` | Portado de TypeScript/Bun (`commander`) para Python 3 stdlib pura sem `bootstrap.ts`; `isBugbot` → `is_review_bot` |

---

## Inventário Completo das 60 Skills Registradas (`skills/`) + 3 Dormentes (`automations/benny/`)

*(O diretório `skills/` possui exatamente **60 skills registradas**; somando as **3 skills dormentes** em `automations/benny/skills/`, são 63 arquivos `SKILL.md` no repositório original do `pstack` v0.15.51.)*

### 1. Skills Portadas ou Mescladas (55 de 60 skills registradas → `hardmode`)
- **Orquestração & Ajuda (2):** `poteto-mode` → `SKILL.md`; `poteto-help` → `workflows/help.md`.
- **Princípios Folha (24/24):** todos os 24 arquivos `skills/principle-*/SKILL.md` → `principles/*.md` (1:1).
- **Workflows Diretos & Mesclados (29):** `architect`, `arena`, `benchmark-checklist`, `blast-radius`, `bro` (`plain-language`), `correct`, `create-formal-verification-skill`, `create-verification-skill`, `figure-it-out`, `how`, `in-your-own-words`, `interrogate`, `ketchup` (`catch-up`), `maintain-formal-verification-skill`, `maintain-verification-skill`, `no-comments` (`code-cleanup`), `no-prose`, `recall`, `reflect`, `reframe`, `sharpen`, `show-me-your-work` (`decision-log`), `swarm`, `tdd`, `teach`, `technical-writing`, `typescript-best-practices`, `unslop` (`prose-cleanup`), `why`. *(Somando `workflows/help.md` e `workflows/bot-review-triage.md`, vindo de `references/bugbot-triage.md`, totaliza exatamente **31 workflows** em `hardmode/workflows/`.)*

### 2. Playbooks Descartados (4 de 22)
| Playbook original | Motivo técnico do descarte |
| :--- | :--- |
| `autopilot-full.md` | Depende de Cursor Cloud Agents, `/loop 1h` e `cursor-team-kit` em execução paralela de nuvem. |
| `autopilot-stack.md` | Variante do `autopilot-full` dependente da mesma infra de Cloud Agents do Cursor. |
| `worktree-cleanup.md` | Acoplado a `~/.cursor/worktrees`, transcripts Cursor e limpeza de simuladores iOS (`xcrun simctl`); substituído parcialmente pelo script genérico `scripts/worktree-audit.sh`. |
| `authoring-a-skill.md` | Depende da skill built-in `/create-skill` do Cursor. |

### 3. Skills Descartadas (5 de `skills/` + 3 dormentes de `automations/benny/`) e Subagentes
| Item original | Categoria | Motivo técnico do descarte |
| :--- | :--- | :--- |
| `setup-pstack` | Cursor-only | Gera `~/.cursor/rules/pstack-models.mdc` mapeando slugs de modelos do Cursor. |
| `automate-me` | Cursor-only | Orquestra `create-skill` + `~/.cursor/projects/*/agent-transcripts/` + `AskQuestion`. |
| `make-bot-ui` | Cursor-only | Usa `update_state` (routines), `SendToUser` (`secret-request`) e `api2.cursor.sh/automations/webhook`. |
| `ketchup-video` | Externo pesado | Requer pipeline de renderização de vídeo MP4 com legendas/slides frame a frame fora do escopo textual de skills. |
| `statechart` | Externo pesado | 400+ arquivos exigindo `mise` + rede + Java/TLC ou Lean `v4.34.1` + `lake`; melhor mantida como skill separada para projetos de métodos formais. |
| `automations/benny/*` (3 skills: `setup-benny`, `triage-issue-reports`, `reproduce-and-fix-issues`) | Cursor-only | Pacote dormente desenhado especificamente para Cursor Automations + Slack + app-control adapter. |
| `agents/poteto-agent.md` & `agents/comment-sicko.md` | Cursor Agents | Subagentes específicos do formato `agents/` do Cursor; suas regras foram internalizadas em `worker.md` e `workflows/code-cleanup.md`. |
