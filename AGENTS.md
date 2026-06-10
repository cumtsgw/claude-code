# AGENTS.md

Guidance for cloud agents and automated development environments working in this repository.

## Project Overview

Reverse-engineered Claude Code CLI (CCB) — a Bun-based terminal application. See `CLAUDE.md` and `README.md` for architecture and commands.

## Cursor Cloud specific instructions

### Runtime

- **Bun is required** (>= 1.3.11 recommended). Ensure `~/.bun/bin` is on `PATH` (installed via `curl -fsSL https://bun.sh/install | bash`).
- Node.js can run the **built** bundle (`dist/cli.js`) but day-to-day dev uses Bun.

### Dependency refresh

From repo root:

```bash
bun install
```

The `prepare` script sets git hooks to `.githooks/` (Biome pre-commit lint).

### Lint / test / build

| Command | Purpose |
|---------|---------|
| `bun run lint` | Biome lint on `src/` (may report many pre-existing diagnostics from decompilation) |
| `bun test` | Unit tests (41 tests across 3 files) |
| `bun run build` | Production bundle to `dist/cli.js` + chunks |
| `bun run health` | Aggregate health report (`scripts/health-check.ts`) |

TypeScript `tsc` errors from decompilation do **not** block Bun runtime execution.

### Running the CLI

| Command | Notes |
|---------|-------|
| `bun run dev` | Interactive REPL (dev version shows `2.1.888`) |
| `bun run src/entrypoints/cli.tsx --version` | Quick smoke test |
| `bun run src/entrypoints/cli.tsx auth status` | Auth check (no TTY needed) |
| `bun run src/entrypoints/cli.tsx agents` | List built-in agents |
| `bun run src/entrypoints/cli.tsx mcp list` | List MCP servers |
| `echo "prompt" \| bun run src/entrypoints/cli.tsx -p` | Pipe/print mode |

### Authentication

AI features require `ANTHROPIC_API_KEY` or OAuth via `/login` / `claude auth login`. Without credentials, pipe mode returns `Not logged in · Please run /login`.

### TTY / Ink caveats

- `bun run dev` and `claude doctor` use Ink and need a real TTY. In non-interactive shells they may fail with `Raw mode is not supported`.
- Prefer `--version`, `auth status`, `agents`, `mcp list`, or `-p` pipe mode for headless smoke tests.

### Optional services

- **Mintlify docs**: `bun run docs:dev` (not required for CLI development)
- **MCP servers**: user-configured; CLI spawns them when configured
- No Docker, database, or local API server is required
