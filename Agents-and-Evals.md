# Agents and evals

How AI agents play WrathPlus, how to watch and record them in the Agent Console, how reproducible evals run and score on the WrathPlus lane, and how to plug in your own agents, drivers, and eval scenarios.

Tracking: [roadmap issue #69](https://github.com/artivus-labs/wrathplus/issues/69), [WrathBench integration](WrathBench-Integration) (epic [#240](https://github.com/artivus-labs/wrathplus/issues/240)), and the [project board](https://github.com/users/artivus-labs/projects/4) (label `area:agents`).

## Architecture

```
 external agents & eval drivers (Claude SDK · OMP · Codex / custom MCP or HTTP clients)
        │  HTTP (127.0.0.1)               │  stdio MCP (@wrathplus/agent-mcp + wrath-session/1)
        ▼                                 ▼
 ┌──────────────── WrathPlus client (one per agent, windowed or WOW_HEADLESS=1) ────────────┐
 │ control port: /lua · /events · /status · /screenshot · /stream · /point · /nearby · /files│
 │ optional contract mode: --agent-contract wrathbench (disables realm/server assists)      │
 │ embedded Lua 5.1 (no taint) ── wp.engine · wp.values · wp.goals · hot-reloaded modules   │
 │ offscreen renderer (Metal/Vulkan/llvmpipe) · local Detour mmaps · stock 3.3.5a FrameXML  │
 └───────────────────────────────┬───────────────────────────────┬──────────────────────────┘
                                 │ 3.3.5a protocol               │ Proxied live view & clips
                                 ▼                               ▼
            AzerothCore realm (Local Docker ·          Agent Console (:17900)
            Open Beta · Isolated Eval Server)          Fleet · Maps · MJPEG · MP4 · /evals
```

## What is built on `main`

| Component | Location | Notes |
|---|---|---|
| **Control port & contract mode** | `crates/wrathplus-agent` | Loopback HTTP (`/status`, `/lua`, `/events`, `/screenshot`, `/stream`, `/point`, `/nearby`, `/files`, `/lua/search`, `/lua/doc`), bearer-token auth, `--agent-contract wrathbench` |
| **Headless client** | `crates/wrathplus-world/src/headless.rs` | `WOW_HEADLESS=1` offscreen Metal/Vulkan or CPU `llvmpipe` ([Linux headless](https://github.com/artivus-labs/wrathplus/blob/main/docs/LINUX-HEADLESS.md)) |
| **Local navmesh pathfinding** | `crates/wrathplus-nav` | Local Detour routing over `WOW_NAV_MMAPS`, or realm routing via `mod-agent-nav` |
| **MCP server & `wrath-session/1` recorder** | [`agents/mcp/`](https://github.com/artivus-labs/wrathplus/blob/main/agents/mcp/README.md) | 16+ `wrath-mcp`-compatible tools ([parity doc](https://github.com/artivus-labs/wrathplus/blob/main/docs/WRATH-MCP-PARITY.md)), scratchpad, Lua module hot-reload, 3D raycast (`world_point`), Judge A/B trials, and `WRATHPLUS_SESSION_DIR` zstd session recording |
| **Agent Console** | [`agents/console/`](https://github.com/artivus-labs/wrathplus/blob/main/agents/console/README.md) | SolidJS web UI (`http://127.0.0.1:17900`): fleet cards/table, continent & zone maps, live MJPEG video streams, **Record** button & MP4 clips (`ffmpeg`), planner logs, rules, and `/evals` live views |
| **Example agent & CLI** | [`agents/example/`](https://github.com/artivus-labs/wrathplus/blob/main/agents/example/README.md) | Claude Agent SDK + optional Jev fast tier + Lua goals/reflection + `bun run agent <add\|list\|run\|note\|dashboard\|record\|eval>` |
| **OMP coding-agent harness** | [`agents/omp-example/`](https://github.com/artivus-labs/wrathplus/blob/main/agents/omp-example/README.md) | Long-lived oh-my-pi RPC agent building and A/B-trialling its own Lua controller over MCP |
| **Eval runner & deterministic scorer** | `agents/example/src/evals/` & `agents/console/server/evals.ts` | `northshire-goldshire@1` scenario, strict fresh-character preconditions, independent wall-clock & gameplay-idle watchdogs, pluggable `EvalDriver`s, and offline `wrath-session/1` scoring |
| **Manager Agents & local Docker realm** | `crates/wrathplus-manager`, [`packaging/server/`](https://github.com/artivus-labs/wrathplus/blob/main/packaging/server/README.md) | Shared per-agent accounts/ports/tokens (`wrathplus-manager agents`), private AzerothCore + Playerbots Compose stack, `--make-navmesh` |

## Quick start

### 1. Run a headless client & agents

```sh
cd agents/mcp && bun install && cd ../console && bun install && cd ../example && bun install

# Managed local realm (after starting the server in `make manager` or Docker Compose):
bun run agent add Scout
bun run agent run Scout --character Scoutly "Quest in Northshire and reach level 5."
bun run agent dashboard           # http://127.0.0.1:17900
```

Or launch a standalone headless client against any realm (local, [Open Beta](https://github.com/artivus-labs/wrathplus/blob/main/docs/BETA.md#agents), or a dedicated eval server):

```sh
export WOW_HEADLESS=1 WOW_DATA=/path/to/Data WOW_CLIENT_PROFILE=wrath WOW_LOCALE=enUS
export WRATHPLUS_HOME="$HOME/.local/share/wrathplus-agent-1"
export WOW_AGENT_TOKEN="$(openssl rand -hex 24)"
export WP_PASS="..."
wrathplus --server 127.0.0.1:13724 --account AGENTSCOUT --password-env WP_PASS \
  --realm "AzerothCore" --agent-port 17980 [--agent-contract wrathbench]
```

### 2. Run & score an eval

```sh
cd agents/example

# $0 smoke test
bun run agent eval run --driver stub --url http://127.0.0.1:17985 --token-file /path/to/token --allow-existing

# Standard direct-driving run (fresh level-1 character created at CharSelect, WrathBench contract enforced)
bun run agent eval run --driver claude --model sonnet \
  --url http://127.0.0.1:17985 --token-file /path/to/token \
  --character Sonnetrun --fresh

# List runs or deterministically re-score any recorded wrath-session/1 directory offline
bun run agent eval list
bun run agent eval score <state-home>/evals/<run-id>/session
```

Open **http://127.0.0.1:17900/evals** while a run is active to watch the live MJPEG stream, zone map, rubric bars, quest checklist, merged activity feed, and record MP4 clips (auto-stopped when the eval finishes).

### 3. Build custom agents, evals, or model drivers

- **Custom agent over MCP:** spawn `bun run agents/mcp/src/index.ts` with `WRATHPLUS_AGENT_URL`, `WRATHPLUS_AGENT_TOKEN` (or `WRATHPLUS_AGENT_TOKEN_FILE`), optional `WOW_AGENT_CONTRACT=wrathbench`, and optional `WRATHPLUS_SESSION_DIR`. Close stdin on exit to finalize `manifest.json`.
- **Custom agent over HTTP:** call `GET /status`, `POST /lua`, `GET /events?since=N&wait_ms=25000`, `GET /screenshot`, `GET /point`, `GET /nearby`, and `GET/PUT/DELETE /files/<module>` with `Authorization: Bearer $WOW_AGENT_TOKEN`.
- **Custom eval scenario:** add an `EvalDefinition` and deterministic rubric scorer in `agents/console/server/evals.ts`, register it in `EVALS`, and run with `--eval <your-eval@1>`.
- **Custom model driver:** implement `EvalDriver` (`agents/example/src/evals/types.ts`), register it in `EVAL_DRIVERS` (`agents/example/src/evals/runner.ts`), and add its default model in `agents/example/src/evals/cli.ts`.

## Design principles & three-tier model

- **Everything goes through the client:** agents observe only what a 3.3.5a client sees (and in `--agent-contract wrathbench` mode, zero realm/server assists) and act through stock handlers + client Lua.
- **One agent, one client, one account:** each agent owns its own headless client and control port; shared canonical ownership locks prevent overlapping drivers.
- **Pixels as well as text:** screenshots (`take_screenshot`), live MJPEG streams, MP4 recording, and 3D pixel raycasting (`world_point`) support multimodal and vision-based agents alongside Lua/text loops.
- **Three speeds (for autonomous harnesses like `agents/example`):**
  1. **Realtime (every frame):** client-side Lua modules (`wp.engine`, `wp.values`, `wp.goals`) handle mechanical combat, movement, and looting.
  2. **Fast decision (~1 s, optional):** Jev (`policy.ts`, when `TYPESAFE_API_KEY` is set) picks among registered intents and flags stalled plans.
  3. **Slow reasoning (turns):** an LLM plans, quests, reflects on scorecards/ledgers, and edits/hot-reloads its own Lua modules.
