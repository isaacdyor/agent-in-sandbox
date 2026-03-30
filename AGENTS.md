<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Cursor Cloud specific instructions

This is a Next.js 16.2.1 starter app (`agent-in-sandbox`) using **Bun** as the package manager (lockfile: `bun.lock`).

### Services

| Service | Command | Port |
|---|---|---|
| Next.js dev server | `bun run dev` | 3000 |

No databases, external APIs, or Docker services are required.

### Key commands

- **Install deps:** `bun install`
- **Dev server:** `bun run dev`
- **Lint:** `bun run lint` (runs ESLint v9)
- **Build:** `bun run build`
- **Prod server:** `bun run start`

### Caveats

- Bun must be installed (`curl -fsSL https://bun.sh/install | bash`). The environment has `~/.bun/bin` on `$PATH` via `.bashrc`.
- The `package.json` lists `trustedDependencies` for `sharp` and `unrs-resolver` to allow their install scripts to run.
