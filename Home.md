# WrathPlus developer wiki

Reference notes for developers working on WrathPlus, a native 3.3.5a (build 12340) client. Pages cite the stock client (`0x…` addresses are Wow.exe 12340 unless labelled 1.12) and link to code on `main`.

Getting started lives in the repo: [Client setup](https://github.com/artivus-labs/wrathplus/blob/main/docs/CLIENT-SETUP.md) · [Open beta](https://github.com/artivus-labs/wrathplus/blob/main/docs/BETA.md) · [Linux headless](https://github.com/artivus-labs/wrathplus/blob/main/docs/LINUX-HEADLESS.md) · [Agent console](https://github.com/artivus-labs/wrathplus/blob/main/agents/console/README.md) · [MCP server](https://github.com/artivus-labs/wrathplus/blob/main/agents/mcp/README.md) · [Contributing](https://github.com/artivus-labs/wrathplus/blob/main/docs/CONTRIBUTING.md). Open work is tracked in [issues](https://github.com/artivus-labs/wrathplus/issues) and on the [WrathPlus project board](https://github.com/users/artivus-labs/projects/4).

## Project and method
- [Agents and evals](Agents-and-Evals) — headless clients, MCP server, Agent Console, eval runner, and custom agents/evals
- [WrathBench integration](WrathBench-Integration) — WrathPlus × WrathBench contracts, `wrath-session/1`, and shared workstreams
- [wrath-mcp parity](https://github.com/artivus-labs/wrathplus/blob/main/docs/WRATH-MCP-PARITY.md) — tool-by-tool parity with WrathBench's `wrath-mcp`
- [AZEROTHBENCH](AZEROTHBENCH) — AzerothBench client fork
- [METHOD](https://github.com/artivus-labs/wrathplus/blob/main/docs/METHOD.md) — how WrathPlus is built
- [EXPERIENCE](EXPERIENCE) — Client experience
- [MAP](https://github.com/artivus-labs/wrathplus/blob/main/docs/MAP.md) — generated map of crates and subsystems
- [DESCRIPTOR-SOURCES](DESCRIPTOR-SOURCES) — Descriptor table provenance
- [QUALITY-GATES-ACTIVATION](QUALITY-GATES-ACTIVATION) — Quality gates: fresh baselines and activation plan

## Stock 3.3.5 client behaviour reference
- [WRATH-AC-SURFACE-SWIM](WRATH-AC-SURFACE-SWIM) — AzerothCore server-spline surface swimming
- [WRATH-ACHIEVEMENTS](WRATH-ACHIEVEMENTS) — Achievement family
- [WRATH-ADDONS](WRATH-ADDONS) — Wrath authored-addon compatibility
- [WRATH-APPEARANCE](WRATH-APPEARANCE) — Wrath appearance: helm/cloak, barber shop, titles (build 12340)
- [WRATH-ASSET-ROUTE](WRATH-ASSET-ROUTE) — Headless Wrath asset route
- [WRATH-BATTLEGROUND](WRATH-BATTLEGROUND) — Battlegrounds, arenas and the battlefield manager
- [WRATH-CALENDAR](WRATH-CALENDAR) — Calendar family
- [WRATH-CHANNEL-ROSTER](WRATH-CHANNEL-ROSTER) — Wrath channel display and roster contract
- [WRATH-CHAR-SERVICES](WRATH-CHAR-SERVICES) — Character-screen services
- [WRATH-CHARACTER-EYES](WRATH-CHARACTER-EYES) — Wrath character eye selection
- [WRATH-CHAT](WRATH-CHAT) — Chat, channels and emotes
- [WRATH-COMBAT-LOG](WRATH-COMBAT-LOG) — Wrath combat log (build 12340)
- [WRATH-CONTACTS-DUEL](WRATH-CONTACTS-DUEL) — Contacts, duels and stale core rows
- [WRATH-CONTROL](WRATH-CONTROL) — Control hand-over, vehicles, root and pitch keys (movement M5b)
- [WRATH-CVARS](WRATH-CVARS) — CVar defaults against build 12340
- [WRATH-DEATH](WRATH-DEATH) — Death, corpse and summon
- [WRATH-EXCHANGE](WRATH-EXCHANGE) — Trade, mail, auction and loot remainders
- [WRATH-FACTIONS](WRATH-FACTIONS) — Faction remainders
- [WRATH-FLIGHT](WRATH-FLIGHT) — Flight (movement M5a): native behaviour
- [WRATH-GUILD-BANK](WRATH-GUILD-BANK) — Wrath guild bank (build 12340)
- [WRATH-GUILD](WRATH-GUILD) — Wrath guild management (build 12340)
- [WRATH-HELP](WRATH-HELP) — Help Request: GM tickets, response, survey, complaints and bug reports
- [WRATH-INBOX-LINK](WRATH-INBOX-LINK) — Wrath inbox item links (build 12340)
- [WRATH-INSPECT-TALENTS](WRATH-INSPECT-TALENTS) — Inspect and talents
- [WRATH-INSTANCE-CONTROL](WRATH-INSTANCE-CONTROL) — Instance control family
- [WRATH-INVENTORY](WRATH-INVENTORY) — Item/inventory family
- [WRATH-ITEM-SERVICES](WRATH-ITEM-SERVICES) — ContainerFrame refund/socket boundary
- [WRATH-LFG-L1-CONTRACT](WRATH-LFG-L1-CONTRACT) — Approved L1 lock and preview boundary
- [WRATH-LFG-L1-LIFECYCLE](WRATH-LFG-L1-LIFECYCLE) — Wrath LFG L1 lifecycle audit
- [WRATH-LFG-L2-CONTRACT](WRATH-LFG-L2-CONTRACT) — Proposed L2 queue, role check, proposal and boot boundary
- [WRATH-LFG-PREFERENCES](WRATH-LFG-PREFERENCES) — Wrath L0 preference persistence contract
- [WRATH-MOVEMENT-ORDERS](WRATH-MOVEMENT-ORDERS) — Movement authority orders (movement/teleport M1)
- [WRATH-PACKET-RECORDING](WRATH-PACKET-RECORDING) — Dev-only Wrath gameplay packet capture
- [WRATH-PARTY-ASSIGNMENT-RESOLVER](WRATH-PARTY-ASSIGNMENT-RESOLVER) — Wrath party-assignment member resolution (build 12340)
- [WRATH-PARTY-REMAINDERS](WRATH-PARTY-REMAINDERS) — Group/raid remainders
- [WRATH-PETITIONS](WRATH-PETITIONS) — Wrath guild and arena-team charters (build 12340)
- [WRATH-QUEST-REMAINDERS](WRATH-QUEST-REMAINDERS) — Quest remainders
- [WRATH-RAID-BROWSER](WRATH-RAID-BROWSER) — Wrath raid browser (build 12340)
- [WRATH-REFER-A-FRIEND](WRATH-REFER-A-FRIEND) — Refer-a-friend level grants
- [WRATH-SESSION-META](WRATH-SESSION-META) — Session metadata
- [WRATH-SESSION-MISC](WRATH-SESSION-MISC) — Session odds and ends
- [WRATH-SPELL-CONTROL](WRATH-SPELL-CONTROL) — Spell control, pet and visual feedback
- [WRATH-SPELL-LOGS](WRATH-SPELL-LOGS) — Spell and aura combat logs
- [WRATH-SPELL-QUERIES](WRATH-SPELL-QUERIES) — Wrath learned-spell predicate
- [WRATH-WORLD-FORMATS](WRATH-WORLD-FORMATS) — Wrath world-format audit
- [WRATH-WORLD-OBJECTS](WRATH-WORLD-OBJECTS) — Game objects, fishing and world presentation

## Evidence, audits and qualification
- [WRATH-A2B-NATIVE-EVIDENCE](WRATH-A2B-NATIVE-EVIDENCE) — a2b: native selector, opacity and environment-coordinate investigation
- [WRATH-RAW-BITFIELD-AUDIT](WRATH-RAW-BITFIELD-AUDIT) — Raw descriptor bitfield dialect audit
- [WRATH-DBC-AUDIT](WRATH-DBC-AUDIT) — Mapped Wrath DBC audit inventory
- [WRATH-COMPAT-SHIM-AUDIT](WRATH-COMPAT-SHIM-AUDIT) — `wrath_compat.lua` shim audit (VANILLA-REMOVAL-PLAN step 8)
- [WRATH-SESSION-CHECKLIST](WRATH-SESSION-CHECKLIST) — Wrath 3.3.5 session acceptance checklist
- [TRAM-PATH-QUALIFICATION](TRAM-PATH-QUALIFICATION) — Tram path correction — historical qualification, 2026-10-28
- [TRANSPORT-ITEM-ENCHANT-QUALIFICATION](TRANSPORT-ITEM-ENCHANT-QUALIFICATION) — Moving transports and instance enchant tooltips

## Plans and history
Kept for the reasoning behind decisions; open work is in issues.

- [WRATH-PLAN](WRATH-PLAN) — AzerothBench Wrath client plan
- [WRATH-NATIVE-PLAN](WRATH-NATIVE-PLAN) — AzerothBench: native WotLK 3.3.5a client plan
- [WRATH-TWO-STAGE](WRATH-TWO-STAGE) — Wrath two-texture material candidate (a2)
- [APP-CRATE-SPLIT-PLAN](APP-CRATE-SPLIT-PLAN) — Splitting wrathplus-app
- [APP-CRATE-SPLIT](APP-CRATE-SPLIT) — App crate split after the wrathplus rename
- [VANILLA-REMOVAL-PLAN](VANILLA-REMOVAL-PLAN) — Vanilla (1.12) removal plan
- [WRATHPLUS-RENAME-PLAN](WRATHPLUS-RENAME-PLAN) — Wrathplus rename: execution plan
- [WRATHPLUS-RENAME](WRATHPLUS-RENAME) — Wrathplus rename plan
- [WRATHPLUS-MANAGER-PLAN](WRATHPLUS-MANAGER-PLAN) — WrathPlus Manager — proposed design
- [WRATH-GUILD-BANK-PLAN](WRATH-GUILD-BANK-PLAN) — Native Wrath guild bank plan (build 12340)
- [WRATH-LFG-PLAN](WRATH-LFG-PLAN) — Native Wrath dungeon finder plan (build 12340)
