# WrathBench integration

How WrathPlus and [WrathBench](https://github.com/Shard/WrathBench) fit together, and the work to
get there. Decided 2026-11-29; it builds on the [Agents and evals](Agents-and-Evals) decisions.
Tracking: epic [#240](https://github.com/artivus-labs/wrathplus/issues/240), one issue per item (label `area:agents`).

## Roles

- **WrathPlus owns the client** and its agent surface: control port, MCP server, Lua SDK,
  headless and pixel modes.
- **WrathBench owns the benchmark**: episodes, contracts, staging, scoring, the comparability
  rules and the public site. Mark Beukers (Shard) runs it.
- **Contributions go both ways.** Shard contributes to the client here; we contribute evals,
  derivations and client-side tooling to WrathBench through its own process (an agreed issue
  first, then a small PR, MIT in and out).

## Where WrathBench is today

- **No game client in the loop.** The model writes TypeScript against `@wrathbench/sdk` in a
  Landlock sandbox; `mod-wrathbench` turns actions into the client's opcodes inside a real
  `WorldSession` and lets the agent see whitelisted server packets ("packets, not pixels").
- **Client-equivalent contracts.** The agent observes only what a 3.3.5a client could receive,
  and acts only through stock handlers. Changing either is a major harness version.
- **Episodes on throwaway worlds.** `e90` and `e360` levelling, Deadmines solo and as a party, and
  staged Shadowfang Keep, Stockade and Onyxia probes. Each scored attempt gets its own worldserver.
- **Offline scoring.** Runs write a `wrath-session/1` record and a trajectory; scores are versioned
  derivations over them, stamped with a comparability tuple.
- **Its camera is a WrathPlus client.** The camera pod drives our control port (`/status`, `/lua`,
  `/screenshot`).

## Workstreams

### A. The client as a drop-in for WrathBench

- **A1. wrath-mcp tool parity.** ([#230](https://github.com/artivus-labs/wrathplus/issues/230)) — **Shipped on `main`.** Our MCP server (`agents/mcp`) serves wrath-mcp's tool surface (`run_snippet`, `state_summary`, scratchpad, `.lua` file tools, plus `read_events`, `client_status`, `search_lua`, `read_lua_doc`, `take_screenshot`, `world_point`). See [docs/WRATH-MCP-PARITY.md](https://github.com/artivus-labs/wrathplus/blob/main/docs/WRATH-MCP-PARITY.md).
- **A2. Session records.** ([#231](https://github.com/artivus-labs/wrathplus/issues/231)) — **Shipped on `main` (#302).** `SessionWriter` + `SessionSampler` in `agents/mcp/src/session/` write `wrath-session/1` records (`session.json`, zstd-compressed `trace/`, `events/`, `calls/`, finalized to `manifest.json` on clean stdin-EOF exit) with token and foreign-chat scrubbing.
- **A3. Contract mode.** ([#232](https://github.com/artivus-labs/wrathplus/issues/232)) — **Shipped on `main`.** `--agent-contract wrathbench` + `WOW_AGENT_CONTRACT=wrathbench` turns off assists that exceed stock 3.3.5a observation and enforces `X-Agent-Contract: wrathbench` (HTTP 409 on mismatch). See [BETA.md — Contract mode](https://github.com/artivus-labs/wrathplus/blob/main/docs/BETA.md#contract-mode).
- **A4. Pixels to mouse and keyboard.** ([#233](https://github.com/artivus-labs/wrathplus/issues/233)) — *Planned.* A raw input channel on the control port (mouse move, click, drag, wheel, keys, text) driving the real UI as a person does, with pixels as the only observation. This is the VLA-style lane only a real client can offer.

### B. Any AzerothCore ([#234](https://github.com/artivus-labs/wrathplus/issues/234)) — **Shipped on `main`**

Everything runs on vanilla AzerothCore (including isolated dedicated eval realms). Our modules (`mod-agent-nav`, `mod-party-quest-share`, `mod-llm-chatter`) are optional extras, detected and used when present.

### C. Eval runner & reference drivers ([#235](https://github.com/artivus-labs/wrathplus/issues/235)) — **Shipped on `main` (#303)**

`bun run agent eval <run|list|score>` runs `northshire-goldshire@1` on the WrathPlus lane with strict fresh-character start preconditions, independent wall-clock & gameplay-idle watchdogs, pluggable `EvalDriver` implementations (`claude`, `stub`, with additional model drivers plugging into the same runner), deterministic 0–100 rubric scoring, and offline `wrath-session/1` re-scoring.

### D. New evals, contributed to WrathBench

- **D1. Exploration.** ([#236](https://github.com/artivus-labs/wrathplus/issues/236)) — *Planned.* A derivation over existing session records (zones and areas discovered, distinct subzones, flight paths learned, continents reached, time to the first capital), then an episode proposal.
- **D2. Pixels lane.** ([#237](https://github.com/artivus-labs/wrathplus/issues/237)) — *Planned.* The same episodes played through A4, next to the packet lane.

### E. Console and run tracking

- **E1. Console.** ([#238](https://github.com/artivus-labs/wrathplus/issues/238)) — **Shipped on `main` (#303, #304, #305).** SolidJS Agent Console (`agents/console`, served by `bun run agent dashboard` on `:17900`) with fleet overview, continent & zone maps, live MJPEG video streams, MP4 recording (`Record` button + `Recordings` panel), searchable planner logs, and `/evals` leaderboard + live eval monitoring & recording.
- **E2. Run tracking.** ([#239](https://github.com/artivus-labs/wrathplus/issues/239)) — *In progress.* Multi-model comparisons, rubric trends over time, and credit assignment building on eval runs and the Judge ledger.

## Phases

1. **Spike** ([#229](https://github.com/artivus-labs/wrathplus/issues/229)) (A-side, ours): WrathBench's compose stack at a pinned commit on a Linux box
   (`wrathbench-spike`), a stub run, a headless WrathPlus client in the same world.
2. **A1 spec and A3**, then **A2** and **C**: one of WrathBench's episodes played on our client
   and scored by its tools.
3. **A4** as a design spike alongside.
4. **D** and **E**.

## Open questions for WrathBench

- The `AgentViewSubject` call the camera makes: worth upstreaming into the client?
- Is `wrath-session/1` stable enough for a third-party writer, and is there a validator CLI?
- How would a client lane be labelled and audited, without the module's audit log on that path?
- Would an exploration derivation or episode be welcome?
- Appetite for Playerbots worlds as a probe-only condition?
- Timeline for hosted mode, and an unconfined sandbox mode for development runs?
