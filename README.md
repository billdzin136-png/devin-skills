# devin-skills

Personal collection of [Devin skills](https://docs.devin.ai/product-guides/skills)
(reusable procedures that Devin can invoke during a session).

Skills live under `.agents/skills/<skill-name>/SKILL.md` and are auto-discovered
by Devin once this repo is connected to the workspace via
[Settings → Integrations → GitHub](https://app.devin.ai/settings/integrations).

## Invoking a skill

Once the repo is connected, you can either:

- Mention a skill explicitly in a prompt: `@skills:writing-plans`,
  `@skills:grill-me`, `@skills:handoff "what the next session is about"`.
- Just describe what you want — Devin will auto-pick a matching skill from this
  repo based on the `description` field.

## Skills

### Productivity (Matt Pocock — `mattpocock/skills`)

| Skill | What it does |
|---|---|
| [`grill-me`](.agents/skills/grill-me/SKILL.md) | Interview you relentlessly about a plan or design until shared understanding. |
| [`handoff`](.agents/skills/handoff/SKILL.md) | Compact the current conversation into a handoff doc for a fresh agent. |

### Superpowers framework (Jesse Vincent — `obra/superpowers`, MIT)

A complete software-development methodology built from interlocking skills. The
entry point is `using-superpowers`, which directs the agent to the rest.

| Skill | What it does |
|---|---|
| [`using-superpowers`](.agents/skills/using-superpowers/SKILL.md) | Entry-point — tells Devin to find and use other Superpowers skills. |
| [`brainstorming`](.agents/skills/brainstorming/SKILL.md) | Explore intent / requirements before any creative work or feature. |
| [`writing-plans`](.agents/skills/writing-plans/SKILL.md) | Turn a spec into a multi-step implementation plan before touching code. |
| [`executing-plans`](.agents/skills/executing-plans/SKILL.md) | Execute a written implementation plan with review checkpoints. |
| [`subagent-driven-development`](.agents/skills/subagent-driven-development/SKILL.md) | Drive implementation via independent subagent tasks. |
| [`dispatching-parallel-agents`](.agents/skills/dispatching-parallel-agents/SKILL.md) | Run 2+ independent tasks in parallel agents. |
| [`test-driven-development`](.agents/skills/test-driven-development/SKILL.md) | Red/green TDD discipline for any feature or bugfix. |
| [`systematic-debugging`](.agents/skills/systematic-debugging/SKILL.md) | Methodical debugging instead of guessing fixes. |
| [`verification-before-completion`](.agents/skills/verification-before-completion/SKILL.md) | Run checks and prove success before claiming done. |
| [`requesting-code-review`](.agents/skills/requesting-code-review/SKILL.md) | Self-review before merging or asking for review. |
| [`receiving-code-review`](.agents/skills/receiving-code-review/SKILL.md) | Engage rigorously with review feedback. |
| [`using-git-worktrees`](.agents/skills/using-git-worktrees/SKILL.md) | Set up isolated worktrees for feature work. |
| [`finishing-a-development-branch`](.agents/skills/finishing-a-development-branch/SKILL.md) | Decide how to integrate finished work (merge / PR / cleanup). |
| [`writing-skills`](.agents/skills/writing-skills/SKILL.md) | TDD-style skill authoring (write tests, then write the skill). |

### Skill authoring (Anthropic — `anthropics/skills`)

| Skill | What it does |
|---|---|
| [`skill-creator`](.agents/skills/skill-creator/SKILL.md) | Iteratively design, draft, evaluate and optimize new skills. |

### Research

| Skill | Source | What it does |
|---|---|---|
| [`last30days`](.agents/skills/last30days/SKILL.md) | `mvanhorn/last30days-skill`, MIT | Deep research across Reddit, X, YouTube, TikTok, HN, Polymarket, GitHub, web — synthesizes a grounded summary. |

### Browser automation

| Skill | Source | What it does |
|---|---|---|
| [`playwright`](.agents/skills/playwright/SKILL.md) | `lackeyjb/playwright-skill` | Browser automation: open pages, click, fill forms, screenshot, test responsive/UX flows. |

### Knowledge management

| Skill | Source | What it does |
|---|---|---|
| [`obsidian-second-brain`](.agents/skills/obsidian-second-brain/SKILL.md) | `eugeniughelbur/obsidian-second-brain` | Operate an Obsidian vault as a self-rewriting second brain: save decisions, ingest sources, run research, maintain notes. |

## Setup notes per skill

Most skills are self-contained instructions in `SKILL.md`. A few rely on
external tools or API keys to do real work:

- **`last30days`** — needs at least `SCRAPECREATORS_API_KEY`; optional
  `OPENAI_API_KEY`, `XAI_API_KEY`, `OPENROUTER_API_KEY`, `PARALLEL_API_KEY`,
  `BRAVE_API_KEY`, `APIFY_API_TOKEN`. See the skill's own
  [`SKILL.md`](.agents/skills/last30days/SKILL.md) for the full setup script.
- **`playwright`** — invokes `node` + Playwright at runtime. If Devin's
  environment doesn't already have Playwright installed, the skill will set it
  up on first use.
- **`obsidian-second-brain`** — expects a writable Obsidian vault path; the
  bundled `install.sh` copies hooks/commands into your vault.
- **`skill-creator`** — comes with `eval-viewer/` scripts for benchmarking
  skills against a test set.

## Attribution / licenses

Upstream licenses (where present) are mirrored under [`LICENSES/`](LICENSES/):

- `superpowers-LICENSE` — MIT, © Jesse Vincent
- `last30days-LICENSE` — MIT
- `playwright-skill-LICENSE` — see file
- `obsidian-second-brain-LICENSE` — see file

`mattpocock/skills` (`grill-me`, `handoff`) and `anthropics/skills`
(`skill-creator`) do not ship per-folder LICENSE files; see their repos for
upstream terms.
