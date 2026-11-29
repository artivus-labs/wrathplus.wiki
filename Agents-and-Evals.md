# Agents and evals

How AI agents play WrathPlus, and how WrathPlus becomes the simulation environment for
[WrathBench](https://github.com/Shard/WrathBench). Work is tracked in the
[roadmap issue](https://github.com/artivus-labs/wrathplus/issues/69) and on the
[project board](https://github.com/users/artivus-labs/projects/4) (label `area:agents`).
The WrathBench integration plan (2026-11-29) is in [WrathBench integration](WrathBench-Integration), epic #240.

## Decisions (2026-11-02)

- **WrathPlus is the open client.** WrathBench drives the game through a server module and a
  TypeScript SDK, text only; a real client was out of its scope. Mark Beukers (WrathBench's
  author) is helping build WrathPlus out, and WrathBench gets WrathPlus (client plus optional
  AzerothCore modules) as a simulation environment. New challenges, goals and validators are
  developed together.
- **Stock and Playerbots worlds.** Stock AzerothCore stays supported (and comparable with
  WrathBench). Playerbots worlds let us evaluate agents that manage many characters, not one.
- **Pixels as well as text.** Screenshots and a live view serve vision-model evals and training.
- **One agent, one client, one account.** Each agent runs its own (headless) client on its own
  account and may create several characters, e.g. alts to group as Playerbots.
- **Everything goes through the client.** Agents see what a client sees and act through the
  client. The embedded Lua is the main tool, expanded into a full environment the agent writes
  its own logic in.
- **Example agent on the Claude Agent SDK**, Sonnet 5.5 as the test model, Jev for the fast
  realtime loop. Other providers (OpenAI-compatible, pi agent, Prime Intellect) after it works.

## Shape

```
 external agent (Claude Agent SDK, Claude Code, Vulcan, Hermes, pi, …)
        │  HTTP/WebSocket                  │  MCP (stdio)
        ▼                                  ▼
 ┌──────────────── WrathPlus client (one per agent, headless) ────────────────┐
 │ control port: lua · screenshot · events · status · /view (web view)        │
 │ embedded Lua 5.1 (trusted, no taint) ── agent library: engine, values      │
 │ renderer (offscreen) · UI (stock FrameXML) · world session                 │
 └───────────────────────────────┬────────────────────────────────────────────┘
                                 │ 3.3.5a protocol (a normal player login)
                                 ▼
             AzerothCore realm (stock or Playerbots), managed by the launcher
```

The model plans and writes code; the agent's own Lua runs every tick for routine play; a fast
model handles realtime choices from the event stream. The world never pauses.

## Where things will live

| Piece | Location (planned) | Issue |
| --- | --- | --- |
| Control port (Lua, screenshot, events, status) | new crate `crates/wrathplus-agent`, a Bevy plugin added by `run()` only when an agent launch asks for it (`--agent-port`), bridging to the UI's `UiScript` | [#59](https://github.com/artivus-labs/wrathplus/issues/59) |
| Movement from agent calls | `wrathplus-ui` `script/input_verbs.rs` (today movement verbs only run inside a key binding) | #59 |
| Headless run, offscreen rendering, frame readback | `wrathplus-world::boot` (window-less plugin set) and the app's render target | [#61](https://github.com/artivus-labs/wrathplus/issues/61) |
| Web view | served by the control port at `/view` | [#62](https://github.com/artivus-labs/wrathplus/issues/62) |
| MCP server | `agents/mcp/` (Bun + TypeScript, thin; no game logic) | [#60](https://github.com/artivus-labs/wrathplus/issues/60) |
| Lua agent environment (modules, persistence, engine) | Rust side in `wrathplus-ui` (`require`, tick hook); Lua side as an opt-in addon `addons/WrathPlusAgent/`; agent scripts under the client home, `Agents/<account>/` | [#46](https://github.com/artivus-labs/wrathplus/issues/46) |
| Client-visible world state ("values") | Lua API additions in `wrathplus-app-ui`, exposed to the agent library | [#64](https://github.com/artivus-labs/wrathplus/issues/64) |
| Per-agent accounts and clients | launcher, `crates/wrathplus-manager/src/agents/`, accounts via the admin command port (`.account create`) | [#63](https://github.com/artivus-labs/wrathplus/issues/63) |
| Example agent | `agents/example/` (Claude Agent SDK, TypeScript) | [#65](https://github.com/artivus-labs/wrathplus/issues/65) |
| WrathBench run records | `agents/wrathbench/` (writes `meta.json`, `run.sqlite`, heartbeat, trajectory) | [#66](https://github.com/artivus-labs/wrathplus/issues/66) |
| Eval server presets | `packaging/server` and the launcher's profiles | [#67](https://github.com/artivus-labs/wrathplus/issues/67) |

## Status (2026-11-02)

Built, in review: the control port, headless client and MCP server ([#71](https://github.com/artivus-labs/wrathplus/pull/71)); the web view ([#72](https://github.com/artivus-labs/wrathplus/pull/72)); the launcher's Agents page ([#73](https://github.com/artivus-labs/wrathplus/pull/73)); the Lua agent environment with `wp.engine` and `wp.values` ([#74](https://github.com/artivus-labs/wrathplus/pull/74)). Verified live on a headless client: login, realm and character creation from Lua, movement, chat, screenshots, the web view, and an engine-driven module running from `autoexec` and hot-reloaded.

Quick reference for a running agent client:

| | |
|---|---|
| Start | `WOW_HEADLESS=1 WOW_AGENT_TOKEN=… wrathplus --server … --account … --password-env VAR --agent-port 17950` (or the launcher's Agents page) |
| Lua | `POST /lua` (body = chunk); movement verbs work |
| Frames | `GET /screenshot?scale=0.5` (PNG) |
| Events | `GET /events?since=N&wait_ms=25000` |
| Watch | `http://127.0.0.1:17950/view?token=…` |
| Modules | `GET/PUT/DELETE /files/<name>`; `require("name")`, `AgentReload("name")`, `autoexec` |
| Built-ins | `require("wp.engine")`, `require("wp.values")` |

Gotchas: a new character starts in its intro cinematic (`StopCinematic()`); logging in without `--realm` waits at the realm list (`ChangeRealm(1, 1)`); [#70](https://github.com/artivus-labs/wrathplus/issues/70).

## What existed before this work

- **Lua:** Lua 5.1 with about 1,090 API functions, no taint model by design: `issecure()` is
  always true and protected calls (target, cast, use action, interact) work from any script.
  Movement verbs are the exception (binding bodies only).
- **Login:** `--server`, `--account` with `--password-env`/`--password-stdin`, `--realm`,
  `--character`, `--enter-world` (see [Client setup](https://github.com/artivus-labs/wrathplus/blob/main/docs/CLIENT-SETUP.md)).
- **Probes:** launch-time env hooks (`WOW_PROBE_LUA`, `WOW_PROBE_CHAT`, `WOW_LIVE_SHOT`, …)
  run scripted checks; they are not an interactive surface.
- **Windows:** the shipped client always opens a window; background runs only push it behind.
  The only window-less build is the test `headless_client()`, without a GPU.
- **No external control surface** yet: no socket, HTTP or MCP.

The earlier control contract is on [AZEROTHBENCH](AZEROTHBENCH); this page supersedes its
plans where they differ (for example, the web view and per-agent clients).

## Three tiers (Shannon, 2026-11-02)

An agent is three loops at three speeds, each able to reach down into the one below:

| Tier | Speed | What it does | Today |
|---|---|---|---|
| **Realtime** | every frame | A state machine / behaviour tree in the client's Lua, in the spirit of Playerbots but built for intervention at tricky decision boundaries: fighting, looting, following, walking a route, pathing to nodes. Mechanical. | `wp.engine` modules the agent writes (#46) |
| **Fast decision / policy** | ~1 s | Jev ([TypeSafe System One](https://typesafe.ai/blog/introducing-system-one-models-and-jev)): picks among the planner's intents given the plan and a compact game state; makes the trickier calls where information is limited; ranks priorities; is fast enough to drive low-level actions directly when they are fiddly to encode. Flags when the plan has stalled. | `agents/example` `policy.ts` (choice over intents + a stalled noul) |
| **Slow reasoning** | turns, with thinking | An LLM (Sonnet 5.5) plans and strategises, sets the plan and the intents for the fast tier, and extends the realtime tier: new behaviours, new handling for states it learns about (stop standing in the fire: update the combat strategy to check for it and move). | `agents/example` planner, `set_plan` / `fast_loop_status` tools |

Example: a quest giver nearby is a realtime matter (walk over, take it, if not in combat). Levelling a profession through the auction house is the planner's: "mine, smelt, sell what I don't need, buy materials, craft to level". Jev takes that plan and picks intents step by step (and the occasional fiddly low-level action), while pathing to nodes and selecting them stays mechanical.

## The agent engine: Playerbots as template

mod-playerbots' engine (`src/Bot/Engine`, about 2.5k lines of its 264k) is the starting point
for the Lua environment:

- **Triggers** are checked on their own intervals; a firing trigger queues actions at a
  **relevance** (heals 10–30, interrupts 40, dispels 50, emergencies 90).
- Each tick pops the highest-relevance action that is useful and possible; actions chain
  **prerequisites**, **alternatives** and **continuers**; one action executes per tick
  (about 100 ms in combat).
- **Strategies** are named bundles of triggers and actions, toggled with `+tank`, `-dps`;
  combat, non-combat, dead and reaction (interrupt) states each have their own set.
- **Values** are cached, settable world-state reads; settable ones double as memory.
- **Chat commands are triggers**, which is how master commands reach bots.

What we don't copy, because it reads server knowledge a client lacks: other players' threat
tables, grid scans of every nearby object, the spawn and quest databases, teleport/revive
shortcuts and server-side pathing. Our values come from what the client sees.

## WrathBench

- Agents write TypeScript snippets against the `wrath-mcp` SDK; the `mod-wrathbench` module
  in the worldserver plays a parked session and returns only client-visible packets as JSON.
- Methodology: the server is truth; client parity; the model is the only variable; record
  signals and derive scores offline; widening the contract is a major version.
- Episodes (`e90`, `e360`), probing campaigns (e.g. a five-agent Deadmines party), a level
  ladder, a run collector and a dashboard with a live map.
- **Integration plan:** WrathPlus agents join as a harness that is not WrathBench's runner,
  writing WrathBench's run records so its collector, dashboard and ladder work unchanged. They
  form their own comparability group (Lua + pixels). Later, mod-wrathbench in our server image
  lets WrathBench's server-side signals run against our realm.

## Open questions

- **Pathfinding** ([#68](https://github.com/artivus-labs/wrathplus/issues/68)): WrathBench's
  `moveTo` uses the server navmesh; do our agents get pathfinding, and from where?
- **Comparability:** how WrathPlus agents appear on WrathBench's ladder (with Mark).
- **Headless capacity:** how many clients fit on one machine (measured in #61).
