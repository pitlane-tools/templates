# Pitlane Templates

[Remix 3](https://remix.run) starter templates built with [`pitlane`](https://pitlane.tools/guides) — one dependency for every Pitlane package, imported through `pitlane/*` subpaths. `pitlane/vite-plugin-remix` provides the `remix()` Vite plugin, and server-rendered templates resolve browser scripts and stylesheets through `pitlane/assets`. Every template is the same guest book app; what changes is the runtime, the database, and the deploy target, so you can diff any two templates to see exactly what a platform swap touches.

## Usage

Scaffold with [giget](https://github.com/unjs/giget) — pick a template directory:

```sh
npx giget github:pitlane-tools/templates/<template> my-app
```

The `cloudflare` template runs live at [guestbook.pitlane.tools](https://guestbook.pitlane.tools) — sign the guest book.

## Templates

| Template                         | Runtime                      | Database                      | Deploys to         |
| -------------------------------- | ---------------------------- | ----------------------------- | ------------------ |
| [`cloudflare`](./cloudflare)     | workerd (Cloudflare Workers) | SQLite (D1)                   | Cloudflare Workers |
| [`netlify`](./netlify)           | Node.js (Netlify Functions)  | PostgreSQL (Netlify Database) | Netlify            |
| [`vercel`](./vercel)             | Node.js (Vercel Functions)   | PostgreSQL (Neon)             | Vercel             |
| [`railway-node`](./railway-node) | Node.js                      | SQLite (`node:sqlite`)        | Railway            |
| [`railway-bun`](./railway-bun)   | Bun                          | SQLite (`bun:sqlite`)         | Railway            |
| [`github-pages`](./github-pages) | Browser (`remix/spa`)        | IndexedDB (`idb-keyval`)      | GitHub Pages       |

Each template ships a GitHub Actions deploy workflow following the [Pitlane deploy guides](https://pitlane.tools/deploy/cloudflare): the Vite build runs in your CI, and the platform only ever receives built artifacts.

## Conventions

- **One app, many platforms.** The guest book (schema-validated form writes, streamed HTML, a hydrated island) is identical everywhere; only the database middleware and the deploy surface change.
- **Official server rendering.** All five SSR starters pass the `pitlane/assets` resolver to `render({ assets })` from `remix/middleware/render`. Remix owns client-entry resolution and frame rendering; templates do not provide custom resolver hooks. GitHub Pages uses `remix/spa`.
- **Vite+ canonical.** Templates use [Vite+](https://viteplus.dev) (`vp`) for dev, build, tasks, formatting, and linting. Templates with a database prepare it in their `dev` task, so start them with `vp run dev` (or its shorthand, `vpr dev`); the built-in `vp dev` starts only Vite's dev server and skips that setup.
- **tsrs for types.** Each template pins [tsrs](https://github.com/oxc-project/tsrs) `7.1.0-rc.5`, the Rust port of TypeScript 7. `vp run typecheck` runs it directly, and `vp check` type-checks and runs Oxlint's type-aware rules through the `tsrs-lint` bundled with Vite+.
- **PostgreSQL templates develop against PGlite.** `netlify` and `vercel` start a project-local [PGlite](https://pglite.dev) socket server on `vp run dev` and inject `DATABASE_URL` — no Docker, no local Postgres — while production always points at a real PostgreSQL server through the same migrations and client.

## Installed documentation

Every template imports through `pitlane/*` and installs `pitlane` as a runtime dependency. The package pins its scoped dependencies and includes the guides, package READMEs, and `INDEX.md` for that version. Each app's `AGENTS.md` and `.agents/skills/pitlane/SKILL.md` direct coding agents to `node_modules/pitlane/INDEX.md`; the skill contains discovery guidance rather than version-specific APIs.

The umbrella also installs its Vite tooling in production. Apps that need only selected packages can use scoped dependencies instead, but those installs do not include the umbrella's documentation index.

## Development

This is a pnpm workspace. All six starters use `pitlane@^1.0.0-alpha.4` and pin `remix@3.3.0`.

```sh
vp install
cd railway-node
vp build
```

CI builds every template against published package versions. The [deploy-demo](./.github/workflows/deploy-demo.yml) workflow redeploys the [live Cloudflare demo](https://guestbook.pitlane.tools) when changes reach the default branch.

## License

[MIT](./LICENSE)
