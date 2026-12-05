# hardmode

Port agnóstico e autocontido do [pstack](https://github.com/cursor/plugins/tree/main/pstack) para uma skill única em PT-BR.

O `pstack` é um conjunto de skills de engenharia para o Cursor. Ele combina playbooks, princípios e workflows para fazer o agente trabalhar com rigor: reproduzir antes de corrigir, provar no artefato real, revisar o próprio diff e entregar mudanças pequenas. O `hardmode` leva esse método para qualquer agente que leia o padrão `SKILL.md` ou que consiga seguir um arquivo de instruções, sem exigir Cursor, modelos específicos ou automações de nuvem.

O resultado é uma pasta que você copia para o diretório de skills do seu agente. O `SKILL.md` é o ponto de entrada; os demais arquivos são carregados sob demanda, conforme a tarefa. O projeto mantém os nomes técnicos consagrados em inglês, mas toda a documentação e as instruções estão em PT-BR.

## O que mudou em relação ao pstack

| Dimensão | pstack original | hardmode |
| :--- | :--- | :--- |
| Distribuição | Plugin do Cursor com 60 skills registradas | Uma pasta `hardmode/` com um `SKILL.md` e arquivos internos |
| Dependência | Cursor, custom modes, subagentes e configuração de modelos | Qualquer agente compatível com `SKILL.md` |
| Idioma | Inglês | PT-BR, mantendo nomes técnicos em inglês |
| Modelos | Slugs proprietários definidos por configuração | Papéis abstratos: `principal`, `worker-rápido`, `painel-diverso` |
| Ferramentas | Recursos do Cursor, Cloud Agents e automações | CLI padrão (`git`, `gh`, `glab`) com fallback explícito |
| Escopo | 60 skills registradas, 3 skills dormentes e 2 subagentes | 24 princípios, 31 workflows, 18 playbooks, 3 referências e 4 ferramentas determinísticas |

O port não tenta copiar cada detalhe do pstack original. Ele preserva o que funciona em qualquer ambiente: o método de trabalho, a disciplina de verificação e os playbooks. Recursos exclusivos de nuvem, configuração de modelos e automações proprietárias ficaram de fora. O mapa completo está em [`ARCHITECTURE.md`](ARCHITECTURE.md).

## O que tem dentro

| Caminho | Papel |
| :--- | :--- |
| [`hardmode/SKILL.md`](hardmode/SKILL.md) | Orquestrador raiz. Define regras, autonomia, papéis, degradação graciosa, roteamento de playbooks e índice dos princípios. |
| [`hardmode/worker.md`](hardmode/worker.md) | Contrato universal lido por todo subagente ou worker antes de começar. |
| [`hardmode/principles/`](hardmode/principles/) | 24 princípios de engenharia, carregados quando a tarefa se aplica a um deles. |
| [`hardmode/workflows/`](hardmode/workflows/) | 31 workflows especializados: arquitetura, revisão, TypeScript, verificação, contexto, escrita e melhoria contínua. |
| [`hardmode/playbooks/`](hardmode/playbooks/) | 18 playbooks operacionais: feature, bug-fix, refactoring, performance, shipping, PR, execução autônoma e outros. |
| [`hardmode/references/`](hardmode/references/) | 3 guias de referência: padrões TypeScript, template de mapa de funcionalidades e receitas de prompts. |
| [`hardmode/scripts/`](hardmode/scripts/) | Ferramentas determinísticas para log de decisões, validação, monitoramento de PRs e auditoria de worktrees. |

## Como instalar

Há duas formas: copiar ou criar um symlink manualmente, ou usar o CLI [`skills`](https://github.com/vercel-labs/skills) da Vercel Labs.

### Instalação manual

Copie ou crie um symlink da pasta `hardmode/` no diretório de skills do seu agente. A pasta inteira precisa ser preservada: os arquivos internos são referenciados por caminhos relativos ao `SKILL.md`.

Exemplo com Claude Code:

```bash
mkdir -p .claude/skills
cp -R hardmode .claude/skills/hardmode
```

Ou, para manter uma única cópia:

```bash
mkdir -p .claude/skills
ln -s "$(pwd)/hardmode" .claude/skills/hardmode
```

### Instalação com `npx skills`

O CLI `skills` instala a skill no diretório correto de cada agente e registra a origem no `skills-lock.json` do projeto. Ele requer Node.js 22.20 ou superior.

Instalação rápida:
```bash
npx skills add viniciuscsouza/pstack --skill hardmode
```

Caso não funcione acesse o diretório do projeto onde o hardmode será usado, rode:

```bash
npx skills add https://github.com/viniciuscsouza/pstack/tree/main/hardmode -a opencode -y
```

Troque `opencode` pelo agente desejado, como `claude-code`, `codex`, `cursor` ou `antigravity`. Para instalar em mais de um agente, repita a opção `-a`:

```bash
npx skills add https://github.com/viniciuscsouza/pstack/tree/main/hardmode \
  -a opencode -a claude-code -y
```

Para listar a skill sem instalar:

```bash
npx skills add https://github.com/viniciuscsouza/pstack/tree/main/hardmode --list
```

Também é possível apontar para um clone local:

```bash
npx skills add /caminho/para/pstack/hardmode -a opencode -y
```

O CLI instala a pasta inteira no diretório do agente. Em OpenCode, Codex e Cursor, o destino padrão do projeto é `./.agents/skills/hardmode`; no Claude Code, é `./.claude/skills/hardmode`. O OpenCode lê `.agents/skills` como caminho de compatibilidade, então não é preciso mover a pasta para `.opencode/skills`. Adicione `-g` para instalar no escopo global do usuário.

Depois da instalação, use `npx skills list` para conferir o que foi instalado e `npx skills check` ou `npx skills update hardmode` para verificar atualizações.

O `SKILL.md` deste repositório fica em `hardmode/`, fora dos diretórios de descoberta padrão do CLI. Por isso, a URL direta da subpasta é a forma mais explícita de instalar. O atalho `viniciuscsouza/pstack` também encontra a skill por busca recursiva, mas depende dessa regra de fallback.

### Caminhos comuns

| Agente | Onde instalar |
| :--- | :--- |
| Claude Code | `.claude/skills/hardmode/` no projeto ou `~/.claude/skills/hardmode/` no usuário |
| Cursor | `.cursor/skills/hardmode/` no projeto ou `~/.cursor/skills/hardmode/` no usuário |
| Gemini / Antigravity | `~/.gemini/config/skills/hardmode/` ou o diretório de skills do workspace |
| Codex, Windsurf, OpenCode e outros | O diretório de skills reconhecido pela ferramenta. Se não houver, referencie `hardmode/SKILL.md` no arquivo de instruções do projeto. |

Se o agente não registra skills automaticamente, adicione uma instrução como esta ao `AGENTS.md`, `CLAUDE.md` ou equivalente:

```text
Toda tarefa de engenharia neste repositório começa lendo hardmode/SKILL.md.
Siga o playbook indicado e carregue os arquivos auxiliares sob demanda.
```

## Como usar

Invoque a skill pelo nome que o seu agente usa (`hardmode` ou `/hardmode`) e descreva o objetivo com um critério de pronto verificável. Você não precisa listar workflows nem arquivos internos: o `SKILL.md` classifica a tarefa e escolhe o playbook.

Exemplos:

```text
Use o hardmode: corrija o bug em que a lista perde a posição do scroll ao paginar.
Reproduza primeiro, encontre a causa-raiz e prove a correção na interface real.
```

```text
Use o hardmode: adicione exportação CSV à tela de pedidos.
O comportamento atual deve permanecer igual; verifique o fluxo completo no navegador.
```

```text
Use o hardmode para investigar por que o worker reinicia à noite.
Não altere código; entregue a causa com evidências.
```

```text
Use o hardmode com interrogate neste diff.
Quero apenas falhas provadas por execução.
```

Se você já sabe qual workflow quer, nomeie-o. Caso contrário, deixe o roteamento para o `SKILL.md`. O agente pode consultar [`hardmode/workflows/help.md`](hardmode/workflows/help.md) para escolher o caminho e [`hardmode/references/prompting-and-recipes.md`](hardmode/references/prompting-and-recipes.md) para receitas prontas.

## O que esperar de uma execução

1. O agente reformula o objetivo e a menor mudança que atende o pedido.
2. Classifica a tarefa em um playbook e copia os passos para um checklist explícito.
3. Carrega os princípios e workflows que a tarefa exige.
4. Implementa com escopo pequeno, delegando quando há subagentes ou mantendo a separação de papéis em modo single-agent.
5. Verifica na superfície real do projeto e reporta a evidência, não apenas o veredito.
6. Se a entrega for código, segue o playbook de PR com commits pequenos e um corpo de PR curto.

O agente não pergunta sobre escolhas reversíveis. Ele decide, executa e informa o que escolheu. A pausa fica reservada para ações irreversíveis, como `force-push` em branch compartilhada, deploy em produção ou deleção permanente de dados.

## Ferramentas

| Ferramenta | Uso |
| :--- | :--- |
| `hardmode/scripts/validate-hardmode.sh` | Valida a integridade da skill: paridade dos índices, links relativos, arquivos órfãos, vazamentos proprietários, permissões de execução e testes unitários. |
| `hardmode/scripts/log.sh` | Adiciona uma linha ao `decisions.tsv` em formato TSV, com sanitização contra quebra de linha e formula injection. |
| `hardmode/scripts/watch-pr` | Monitora um PR, uma pilha aberta ou uma fila de PRs no GitHub. Usa `gh` e Python 3, sem dependências externas. |
| `hardmode/scripts/worktree-audit.sh` | Audita git worktrees em modo somente leitura. Nunca remove nada; a remoção continua sendo decisão do operador. |

Exemplos:

```bash
./hardmode/scripts/validate-hardmode.sh

./hardmode/scripts/log.sh decisions.tsv feature \
  "implementei exportação CSV" \
  "fechar o fluxo principal do usuário" \
  "commit abc123" \
  "testes verdes"

./hardmode/scripts/watch-pr --pr 123 --pretty
./hardmode/scripts/watch-pr --stack --pretty
./hardmode/scripts/watch-pr --queued-stack --stack-prs 10,11,12 --pretty

./hardmode/scripts/worktree-audit.sh --help
```

O `watch-pr` devolve códigos de saída determinísticos: `0` pronto, `2` conflito, `3` threads de revisão abertas, `4` CI falhando, `5` timeout, `6` gate de merge e `7` erro de consulta. Use `--status-only` para uma passada única de status.

Requisitos:

- Bash para os scripts `.sh`.
- Python 3.10 ou superior para o `watch-pr`.
- Git para os worktrees e o fluxo de entrega.
- GitHub CLI (`gh`) autenticado para o `watch-pr`.
- `jq` é opcional; sem ele, a auditoria de worktrees não consulta PRs.

## Validação

Depois de qualquer alteração na skill, rode:

```bash
./hardmode/scripts/validate-hardmode.sh
```

O validador confere a paridade 1:1 entre o índice do `SKILL.md` e os arquivos de `principles/`, `workflows/`, `playbooks/` e `references/`, além de links quebrados, órfãos, `__pycache__`, permissões e a suíte de 20 testes do `watch_pr`. A saída termina com `OK` quando tudo passa.

## Estrutura do repositório

```text
.
├── .gitignore
├── ARCHITECTURE.md          # decisões de arquitetura e mapa de proveniência
├── README.md
└── hardmode/
    ├── SKILL.md             # ponto de entrada da skill
    ├── worker.md            # contrato de subagentes
    ├── README.md            # visão rápida da skill
    ├── principles/          # 24 princípios
    ├── workflows/           # 31 workflows
    ├── playbooks/           # 18 playbooks
    ├── references/          # 3 guias de referência
    └── scripts/             # log, validação, watch-pr e auditoria de worktrees
```

## Degradação graciosa

O `hardmode` foi escrito para funcionar mesmo quando o ambiente não oferece tudo o que o pstack original assume:

| Situação | Comportamento |
| :--- | :--- |
| Sem subagentes | As fases do playbook rodam em sequência, com uma passagem adversarial explícita ao final. |
| Sem todolist nativo | O checklist do playbook fica em Markdown na conversa e é atualizado a cada fase. |
| Ferramenta auxiliar ausente | O agente registra `Ignorado neste ambiente: <passo> (<motivo>)` e usa o fallback padrão (`git`, `gh`, `glab`, runner local). |
| Gate de verificação ausente | A entrega nunca é marcada como `PASS`. O resultado fica `INCONCLUSIVE` ou `NÃO VERIFICADO`, com o que não pôde ser provado. |
| Sem múltiplos modelos | O agente usa subagentes ou passagens isoladas com o mesmo modelo, sem simular diversidade que não existe. |

Essa distinção é intencional: ferramenta opcional pode ser ignorada, mas prova de comportamento não pode ser substituída por suposição.

## Limites do port

Ficaram de fora os itens acoplados ao Cursor ou a infraestrutura externa pesada:

- Playbooks de autopilot que dependem de Cursor Cloud Agents e `cursor-team-kit`.
- Skills `setup-pstack`, `automate-me`, `make-bot-ui`, `ketchup-video` e `statechart`.
- O pacote dormente de automações `benny`.
- Os subagentes proprietários do Cursor; as regras úteis deles foram incorporadas ao `worker.md` e ao workflow de limpeza de código.

O port também não fixa modelos. Se o ambiente tiver apenas um modelo, os papéis `principal`, `worker-rápido` e `painel-diverso` continuam sendo usados como contratos de responsabilidade, não como nomes de modelos.

## Documentação

- [`ARCHITECTURE.md`](ARCHITECTURE.md): decisões fechadas, camadas, proveniência e inventário do que foi portado ou descartado.
- [`hardmode/README.md`](hardmode/README.md): instalação rápida e estrutura da skill.
- [`hardmode/SKILL.md`](hardmode/SKILL.md): regras completas e roteamento.
- [`hardmode/workflows/help.md`](hardmode/workflows/help.md): mapa de escolha entre playbooks e workflows.
- [`hardmode/references/prompting-and-recipes.md`](hardmode/references/prompting-and-recipes.md): o que incluir no prompt e receitas prontas.
- [pstack original](https://github.com/cursor/plugins/tree/main/pstack): projeto de origem.

Este repositório não é o pstack original. Ele é um port baseado no `pstack` v0.15.51.
