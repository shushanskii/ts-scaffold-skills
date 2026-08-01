---
name: new-project
description: Start a new TypeScript monorepo from the ts-scaffold template — clone it, strip the example domain, rename the scope, and prove the quality gate is still green. Use when asked to create a new project, bootstrap a repository, scaffold a monorepo, or set up a React + Express codebase.
---

# Start a project from ts-scaffold

The template is <https://github.com/shushanskii/ts-scaffold>. It is a working monorepo, not a
generator: you copy it and delete what the project does not need.

## 1. Settle these before touching the disk

Ask when the request does not answer them — do **not** guess:

- **Directory and project name.**
- **The npm scope** that replaces `@app` (e.g. `@acme`).
- **Which of the three packages** the project actually needs: the shared library, the Express
  service, the React app.

## 2. Clone without history

```bash
git clone --depth 1 https://github.com/shushanskii/ts-scaffold.git <name>
cd <name>
rm -rf .git
git init -b main
```

The template's history is not the project's history. Start clean.

## 3. Follow the template's own checklist

Open `README.md` in the fresh clone and work through the **"Making it yours"** section. It is the
source of truth, it travels with the template, and it is maintained alongside the code it describes.

**Read it rather than reciting it** — including rather than reciting the summary below, which exists
only so you know roughly what is coming: rename the workspace and the `@app` scope, delete the
`Todo` example domain, fill in `conventions/project.md`, and update the boundary zones in
`.fallowrc.json`.

If the README and this file ever disagree, the README wins.

## 4. Drop what the project does not need

For each package the answer in step 1 excluded:

- delete its directory (`apps/api`, `apps/web`, or `packages/shared`);
- delete its zone **and** its rule in `.fallowrc.json`;
- remove it from the dependencies of whatever referenced it;
- drop any now-unused entries from the `catalog:` in `pnpm-workspace.yaml`.

`packages/shared` earns its place only when more than one package consumes it. A single-app project
does not need it.

## 5. Read the conventions before writing any feature code

`CLAUDE.md` → `AGENTS.md` → `conventions/*.md` load automatically, but read
`conventions/core.md` yourself. The layering, the entity-directory rule and the build model are not
obvious from the file tree, and several rules exist because the toolchain caught the alternative.

## 6. Verify on the empty project

```bash
pnpm install     # also installs the husky hooks
pnpm run audit   # typecheck + biome + fallow
pnpm test
```

Both must be green **before** any feature code exists. If they are not, a step in the README
checklist was missed — fix that instead of building on top of it. A red gate on an empty project
only gets harder to read once real code lands.

## 7. First commit

commitlint runs on a husky `commit-msg` hook, so the message must be a Conventional Commit:

```
chore(repo): initialise from ts-scaffold
```

Note that a body line starting with `word:` breaks the parser's footer detection — rephrase rather
than fighting it.

## Afterwards

The generated project ships its own **`new-package`** skill in `.claude/skills/new-package/`. Use it
when adding a package instead of improvising: it carries the rules that fail silently, such as
script names having to match the Turborepo tasks.