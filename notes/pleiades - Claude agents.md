---
tags:
  - pleiades
status: built
---

# Claude agents

An agent is a Markdown file in `.claude/agents/` (a hidden folder): a short
header plus rules. It's a job description, not a running program.

| Agent | Helps with | Workspace |
|---|---|---|
| `html-builder` | page structure | `feat-structure` |
| `css-stylist` | colors, layout, theme | `feat-styling` |
| `js-tinkerer` | achievements, pop-ups, starfield | `feat-interactivity` |
| `summary-writer` | my About me | `feat-summary` |

> [!tip] Agent file vs running agent
> The icon in Orca's sidebar means a Claude **session** is open in that
> workspace. The agent files only get used once I start a session there
> and type `/agents` or ask for help.

- Each agent stays in its lane: the CSS agent asks for classes instead of
  editing the HTML.
- All of them follow my rules: explain first, small steps, update LEARN.md.

**Related:** [[pleiades - Workspaces]], [[pleiades - HTML structure]]

**Read more:** [Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents)
