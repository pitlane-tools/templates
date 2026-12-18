# Pitlane — Railway Template (Bun)

A [Remix 3](https://remix.run) guest book starter built with [`pitlane`](https://pitlane.tools/guides), running on [Bun](https://bun.com) with [`bun:sqlite`](https://bun.com/docs/runtime/sqlite), containerized for [Railway](https://railway.com). The build runs `pitlane/vite-plugin-remix`; browser scripts and stylesheets resolve through `pitlane/assets`.

| Runtime | Package manager | Database | Deploys to                                 |
| ------- | --------------- | -------- | ------------------------------------------ |
| Bun     | Bun             | SQLite   | [Railway](https://railway.com), via Docker |

## Scaffold

```sh
npx giget github:pitlane-tools/templates/railway-bun my-app
cd my-app
```

## Install Vite+

This template uses [Vite+](https://viteplus.dev) as the canonical toolchain for dev, build, lint, format, and task running, and [Bun](https://bun.com/docs/installation) as the runtime and package manager. Install both:

```sh
curl -fsSL https://vite.plus | bash # or: brew install vite-plus
curl -fsSL https://bun.com/install | bash # or: brew install oven-sh/bun/bun
```

## Getting Started

```sh
bun install # install dependencies (writes bun.lock, used by the Dockerfile)
vp run dev  # migrate the SQLite database, then start the dev server under Bun
```

`vpr dev` is shorthand for `vp run dev`. Plain `vp dev` starts only the built-in Vite dev server, under Node rather than Bun, and skips the migration, so the first page load fails.

The dev server reads `DATABASE_URL` from [.env](./.env) (defaults to `db/data.db`). The app talks to SQLite through `bun:sqlite` — same `remix/data-table` adapter as the Node template, different driver import.

## Documentation for coding agents

After installing dependencies, `node_modules/pitlane/INDEX.md` indexes the guides and package READMEs for the installed version. [AGENTS.md](./AGENTS.md) and the [Pitlane skill](./.agents/skills/pitlane/SKILL.md) point coding agents there.

## Commands

```sh
vp run dev          # dev server under Bun (runs db:migrate first)
vp build            # production build
vp preview          # serve the production build
vp check            # format, lint, and type-check
vp run db:migrate   # apply pending migrations
vp run db:reset     # delete the local database
vp run typecheck    # typecheck using tsrs
```

Type checking uses [tsrs](https://github.com/oxc-project/tsrs), the Rust port of TypeScript 7. `vp run typecheck` runs the app's pinned `tsrs` against `tsconfig.json`. `vp check` also reports type errors, along with Oxlint's type-aware rules, through the `tsrs-lint` that Vite+ bundles. To use the same compiler in VS Code on macOS or Linux, install the TypeScript 7 extension (`TypeScriptTeam.native-preview`) and add this to `.vscode/settings.json`:

```json
{
    "js/ts.experimental.useTsgo": true,
    "js/ts.tsdk.path": "./node_modules/tsrs/tsdk"
}
```

## Production

The [Dockerfile](./Dockerfile) builds the app and starts [server.ts](./server.ts) — a
three-line `Bun.serve` wrapper around the built fetch handler in `dist/ssr/index.js`.
Migrations run at container start.

To try the production shape locally:

```sh
bun install --frozen-lockfile
bunx --bun vp build
bun db/migrate.ts && bun server.ts # needs DATABASE_URL in the environment
```

## Deploy

Follow the [Railway deploy guide](https://pitlane.tools/deploy/railway). Short version:

1. Create an empty Railway project and add a service with a **Docker Image** source
   pointing at `ghcr.io/<user>/<repo>:latest` (make the package public, or add registry
   credentials).
2. Add a [volume](https://docs.railway.com/reference/volumes) mounted at `/data` and set
   the service variable `DATABASE_URL=/data/data.db` so guest book entries survive
   restarts and redeploys.
3. Create a project-scoped token (**Project Settings → Tokens**) and save it as the
   `RAILWAY_TOKEN` repository secret on GitHub.
4. Update the service name in [.github/workflows/deploy.yml](./.github/workflows/deploy.yml),
   then push to `main`: CI builds the image, pushes it to GHCR, and re-pulls it with
   `railway redeploy`.

The Vite build always runs in your CI — never on Railway.
