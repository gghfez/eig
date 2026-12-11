# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

The rules in AGENTS.md (imported above) are binding: style, code quality, Chord v2 style, commands, git safety with concurrent sessions, changelog. This file adds orientation only.

## Commands

```bash
npm install --ignore-scripts   # install (never run lifecycle scripts)
npm run build                  # build all packages in dependency order (refreshes model data)
npm run build:offline          # build without network, using existing model data
npm run check                  # biome --write, dep/import/entry-graph checks, tsc; no tests
./test.sh                      # all non-e2e tests in an isolated env (no keys, empty HOME)
./pi-test.sh                   # run pi from source, from any directory
```

Single test, from the package root:

- Vitest: `node "$(git rev-parse --show-toplevel)/node_modules/vitest/dist/cli.js" --run test/foo.test.ts`
- `packages/tui` uses `node:test`: `node --test test/foo.test.ts`

`apps/p2` and `apps/p4` have their own `npm run check` / `npm test`; they are outside the root check. `apps/p2-mac` and `apps/p4-mac` are Swift/Xcode, `apps/p4-windows` is .NET; none are npm workspaces.

## Architecture

npm-workspace monorepo, ESM TypeScript, Node >= 22.19. Packages publish as `@earendil-works/*`. Layering (bottom to top, matches the `build` script order):

- `telemetry`, `schema` (JSON Schema validation compiled to closures, no eval): leaf libraries.
- `chord`: object runtime for multi-process apps (contracts, documents, store, links, plugins with hot reload, HTTP, workers, web/TUI clients). Built in vertical slices; spec in `packages/chord/docs/design.md` and `slices.md`.
- `tui`: terminal UI with differential rendering (plus native prebuilds).
- `codemode`: sandboxed JS execution whose only capability is calling injected tools.
- `mcp`: standalone MCP client.
- `ai` (`pi-ai`): unified multi-provider LLM API. Model metadata is generated from `packages/ai/catalog/` into `src/models.generated.ts`; never edit the generated file. Adding a provider: `.pi/skills/add-llm-provider.md`.
- `durable`: durable conversation/task/document runtime on Chord + pi-ai; state is committed before it is shown, so a killed process resumes mid-turn.
- `env`: remote execution environments for Durable (Rust daemon over SSH in `packages/env/daemon`, built with `npm --prefix packages/env run build:daemon`).
- `agent` (`pi-agent-core`): agent loop with tool calling and state on pi-ai.
- `coding-agent`: the `pi` CLI. Built on `agent`, `ai`, `tui`, `mcp`, `codemode`. Key areas in `src/`: `core/` (agent session, model registry, settings, keybindings, extensions, compaction), `modes/` (interactive TUI, print/JSON, RPC), `extensions/`. User docs in `packages/coding-agent/docs/` (extensions, skills, SDK, RPC). Asset paths go through `src/config.ts`.
- `evals`: evaluation harness.

Apps (not published as the CLI):

- `apps/p2`: app on Chord + Durable with a web UI and plugin system. Read `apps/p2/docs/plugin-practices.md` before plugin work, `.pi/skills/p2-ui.md` before UI work.
- `apps/p4`: "one Pi per person": a server, one worker process per session, everything else as plugins with server/worker/web facets. Start every p4 task at `apps/p4/docs/README.md` and follow its reading path.

Vitest configs resolve workspace packages from source via `vitest.base.ts`; tests that spawn Node processes or bundle with esbuild (Chord, Durable) need `npm run build` first.

## Skills

Task-specific procedures live in `.pi/skills/`: `release.md`, `interactive-testing.md` (tmux-driven TUI testing), `p2-ui.md`, `add-llm-provider.md`, `github-work.md`.
