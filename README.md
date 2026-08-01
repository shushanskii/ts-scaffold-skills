# ts-scaffold-skills

Agent skills for working with [ts-scaffold](https://github.com/shushanskii/ts-scaffold) — a
TypeScript monorepo template with React, Express, and a shared package.

Written to the open [Agent Skills](https://agentskills.io) format, so the same folder works in
Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Roo Code, Amp, Windsurf, Copilot and the rest of
the ecosystem. The format is standard; only the install location differs per agent.

## Skills

| Skill | What it does |
|---|---|
| `new-project` | Starts a new project from the template: clone, strip, rename, verify the gate |

## Install

```bash
npx skills add shushanskii/ts-scaffold-skills
```

Add `--agent <name>` to target a specific agent, or `--list` to see what is in here first.

<details>
<summary>Manual install</summary>

Copy the directories under `skills/` into your agent's skills folder:

| Agent | Location |
|---|---|
| Codex, Amp | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` |
| GitHub Copilot | `.github/skills/` |

</details>

## What is deliberately *not* here

`new-package` — adding a package to an existing project — ships **inside the template**, at
`.claude/skills/new-package/`. It belongs there because it describes the conventions of the code
sitting next to it: kept together, the two can be verified against each other; kept apart, they
would drift with nothing to catch it.

The rule of thumb: a skill about *starting* a project lives here, a skill about *working inside* one
travels with the project.

## Keeping it honest

`new-project` deliberately does not restate the template's rename checklist. It points at the
`README.md` of the clone and tells the agent to follow that. The template stays the single source of
truth, and this repository stays a thin procedure on top of it.