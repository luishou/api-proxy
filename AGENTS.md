# AGENTS.md

## Cursor Cloud specific instructions

This is a lightweight API reverse proxy built with [Nitro](https://nitro.unjs.io/). It forwards HTTP requests to configured third-party API targets based on URL path prefixes.

### Package manager

Uses **bun** (`bun.lock`). Install bun via `curl -fsSL https://bun.sh/install | bash` if not present, then ensure `~/.bun/bin` is on `PATH`.

### Running the dev server

```bash
HOMEPAGE_ENABLE=true \
PROXY_OPENAI_TARGET=https://api.openai.com \
PROXY_GEMINI_TARGET=https://generativelanguage.googleapis.com \
PROXY_ANTHROPIC_TARGET=https://api.anthropic.com \
bun run dev
```

The server starts on `http://localhost:3000/`. At least one `PROXY_{NAME}_TARGET` env var is required for proxy routes to appear. `HOMEPAGE_ENABLE=true` enables the dashboard at `/`.

### Build and preview

- `bun run build` — produces `.output/` directory
- `bun run preview` — runs `node .output/server/index.mjs`

### TypeScript

- `npx tsc --noEmit` for type checking
- `bun run prepare` (or `nitro prepare`) generates types into `.nitro/`

### No lint or test framework

This project has no ESLint config, test runner, or test files. The only validation available is TypeScript type checking (`npx tsc --noEmit`).

### Gotchas

- The `prepare` script runs automatically during `bun install`, generating `.nitro/` types.
- Proxy routes are derived from environment variables at startup; changing `PROXY_*_TARGET` vars requires a server restart.
- The catch-all route `server/routes/[...].ts` handles proxy forwarding; `server/routes/index.ts` handles the dashboard.
