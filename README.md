# scientific-codebase-distillation

> A reusable skill for AI agents (Claude Code, Cursor, etc.) that need to study a researcher's codebase + paper and become capable of independent work in their domain.
>
> 让 AI agent 系统性地阅读你的论文 + 代码库，提取出可复用的方法论。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## What this is

A **skill** — a structured prompt + supporting files that teaches an AI agent how to perform a specific task. This one teaches the agent how to **distill a scientific computing project** (papers + multi-language source + configs + job scripts) into reusable methodology, rather than just summarizing or copying code.

The output of running this skill on your project is **another skill** (or several): a methodology document the agent can later use to extend your research to new problems without you having to re-explain the project every time.

## Why this exists

Most AI coding assistants treat a research codebase like any other repo: they grep, summarize, and forget. Real research projects contain a layered set of conventions — naming patterns, config schemas, blinding protocols, plotting styles, cross-language bridges — that are mostly **undocumented and undiscoverable from `git grep`**.

This skill enforces a deliberate reading order (paper → directory map → configs → entry points → algorithms → utilities → job scripts) so the agent extracts the *why* before drowning in the *what*.

## Installation

This is a Claude Code / Anthropic-style skill. Drop the directory into wherever your agent looks for skills.

**Claude Code (recommended location):**

```bash
git clone https://github.com/xinzhuwang-wxz/scientific-codebase-distillation.git \
  ~/.claude/skills/scientific-codebase-distillation
```

Or place it under a project-specific skill directory if you only want it active for one project.

**Other agents (Cursor, Cline, custom):** point your skill loader at this directory, or copy `SKILL.md` into your agent's instruction context.

## Usage

Once installed, ask your agent:

> "Study my code at `/path/to/project` and the paper at `paper.pdf`. Use the `scientific-codebase-distillation` skill to extract a methodology I can reuse."

The agent will then walk through the 8-phase pipeline defined in [`SKILL.md`](SKILL.md):

1. **Access & Structural Survey** — directory map, language split
2. **Read the Paper First** — extract methodology, results, motivation
3. **Read Existing Methodology Docs** — cross-reference what exists
4. **Deep Code Exploration (in priority order)** — configs → entry points → algorithms → utilities → job scripts
5. **Cross-Reference Paper ↔ Code** — direct matches, evolution, omissions, hidden infrastructure
6. **Extract Methodology Patterns** — architecture, data flow, naming, configs, training, evaluation, plotting, jobs
7. **Write the Distilled Skill** — using `templates/distilled-skill.md`
8. **Save Persistent Memory** — durable, cross-session facts only

## Repository layout

```
scientific-codebase-distillation/
├── SKILL.md                          # The skill itself (agent-facing)
├── README.md                         # This file (human-facing)
├── LICENSE                           # MIT
├── CHANGELOG.md
├── templates/
│   └── distilled-skill.md            # Boilerplate for the output skill
└── references/
    └── example-distillation.md       # A real-world case (Chinese, HEP analysis)
```

## Design principles

- **Methodology over code.** The output skill should reference source paths, not duplicate code.
- **Reading order is enforced.** Random exploration wastes context; the priority order in Phase 4 maximizes signal-per-file.
- **Cross-reference paper ↔ code always.** The most common failure is trusting either side in isolation.
- **Domain-agnostic core.** This skill works for any scientific computing project; the included example is HEP because that is what the author had on hand.

## Versioning

See [CHANGELOG.md](CHANGELOG.md). Current version: **2.0.0**.

## Contributing

Issues and PRs welcome. If you have run this skill on your own project and found gaps in the pipeline, please open an issue with details — the goal is to make the pipeline genuinely domain-agnostic.

## License

MIT — see [LICENSE](LICENSE).
