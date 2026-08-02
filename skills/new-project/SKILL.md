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

## 6. Verify before any feature code exists

```bash
pnpm install     # also installs the husky hooks
pnpm run audit   # typecheck + biome + fallow
pnpm test
```

Both must be green. If they are not, a step in the README checklist was missed — fix that instead of
building on top of it. A red gate only gets harder to read once real code lands.

Two failures are expected on the way there, and both are the checklist working rather than
something broken:

- **fallow reports dead dependencies and exports.** The example was their only consumer. Remove
  exactly what it names — from the manifests, the `catalog:`, and the source — and run it again
  until it is quiet. Do not work from a remembered list; what dies depends on which packages were
  kept.
- **`vitest` exits non-zero because there are no test files.** Deleting the example took the tests
  with it. Write the first real test, as the checklist says. **Do not add `--passWithNoTests`** —
  that turns the gate green by making it stop checking, which is the opposite of what it is for.

## 7. Run it where the person asking can reach it

`pnpm dev` starts the service on `:3000` and Vite on `:5173`. By default Vite binds to `localhost`,
which is useless to anyone who is not sitting at that machine — including the person who asked you,
whenever you are working over SSH or in a container.

Bind to the machine's LAN address instead, once, in `apps/<web>/vite.config.ts`:

```ts
export default defineConfig({
  plugins: [react()],
  server: {
    host: true, // all interfaces, so the LAN address resolves
    proxy: {
      // leave the existing proxy untouched
    },
  },
});
```

Then `pnpm dev` prints both a **Local** and a **Network** URL. **Report the Network one**
(`http://<lan-ip>:5173`) — the local one will not open for them.

Only that port has to be reachable. The browser never talks to the service directly: it calls
`/api/*` on the Vite dev server, which proxies to `localhost:3000` on its own machine.

If the network makes this impossible, say so and offer the fallback rather than reporting a URL
that cannot be opened:

```bash
ssh -L 5173:localhost:5173 user@host
```

> This exposes a dev server to everyone on the network. Fine on a trusted LAN; do not do it on
> shared or public Wi-Fi.

## 8. First commit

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