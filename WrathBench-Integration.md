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

- **A1. wrath-mcp tool parity.** ([#230](https://github.com/artivus-labs/wrathplus/issues/230)) Our MCP server offers wrath-mcp's tool surface (`run_snippet`,
  `recent_events`, `state_summary`, scratchpad, program files and routines, `search_reference`,
  the multi-character tools) on top of ours, so WrathBench's evals run unchanged with our client
  underneath. Start from a tool-by-tool diff against wrath-mcp's `sdk/API.md` and `CONTRACTS.md`.
- **A2. Session records.** ([#231](https://github.com/artivus-labs/wrathplus/issues/231)) A `wrath-session/1` writer, so WrathBench's scorer, inspector and
  viewer read our runs as they are.
- **A3. Contract mode.** ([#232](https://github.com/artivus-labs/wrathplus/issues/232)) A per-run switch that turns off our assists (realm services and routes,
  `AgentServices`, `point`) so a run stays within WrathBench's observation contract. Assists stay
  on by default for everyone else.
- **A4. Pixels to mouse and keyboard.** ([#233](https://github.com/artivus-labs/wrathplus/issues/233)) A raw input channel on the control port (mouse move,
  click, drag, wheel, keys, text) driving the real UI as a person does, with pixels as the only
  observation. This is the VLA-style lane only a real client can offer.

### B. Any AzerothCore ([#234](https://github.com/artivus-labs/wrathplus/issues/234))

Everything runs on vanilla AzerothCore. Our modules (`mod-agent-nav`, `mod-party-quest-share`,
`mod-llm-chatter`) are optional extras, detected and used when present. This keeps the local
"game environment for your own agents" use simple, and leaves room for an eval axis where an agent
commands a team of Playerbots.

### C. Reference agent on our MCP ([#235](https://github.com/artivus-labs/wrathplus/issues/235))

A port of WrathBench's own eval agent (its runner loop, prompt and program loop) running through
our MCP server: the simple, comparable baseline. Our existing agents stay as examples of designs
with and without MCP; researchers and users build their own, so evals test agent designs as much
as models.

### D. New evals, contributed to WrathBench

- **D1. Exploration.** ([#236](https://github.com/artivus-labs/wrathplus/issues/236)) A derivation over existing session records (zones and areas discovered,
  distinct subzones, flight paths learned, continents reached, time to the first capital), then an
  episode proposal. WrathBench's own vision names navigation and travel as the known weakness.
- **D2. Pixels lane.** ([#237](https://github.com/artivus-labs/wrathplus/issues/237)) The same episodes played through A4, next to the packet lane.

### E. Console and run tracking

- **E1. Console.** ([#238](https://github.com/artivus-labs/wrathplus/issues/238)) Grow our live view into a console: WrathBench's console features (map of
  agents, jump to an agent, navigate and search its logs) embedded or iframed, working from
  session records so it serves both stacks.
- **E2. Run tracking.** ([#239](https://github.com/artivus-labs/wrathplus/issues/239)) W&B-style tracking of whatever an agent is scored on: rubric values over
  time, runs and models compared, and credit assignment, i.e. which change or decision moved
  which rubric. Our judge's ledger (champion and candidate per module, effect sizes per
  objective) is a first credit signal to generalise. A spike in its own right; scope with Shard.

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
