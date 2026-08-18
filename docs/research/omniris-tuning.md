# `omniris_tuning.md` — provenance record for the founding capture

**Status**: source document **not in this repo**, and not recoverable. This page stands
in for it.

Several specs and research notes cite `omniris_tuning.md` as their proof base. It was
never committed here, and no copy survives on the machine it was written on. Anyone
following a citation to it lands on nothing — hence this record: what it was, which of
its figures the repo still leans on, and which of its claims have since been corrected.

## What it was

A hand-written tuning report for a client project (`omniris`), produced 2026-08 from a
single real ccsnoop capture — the founding measurement that motivated `ccsnoop fine-tune`
and the lever bench.

| | |
|---|---|
| Session | `309efa6b-aa8d-4577-a46a-7ff43d6a3ef0` |
| Model / CC version | `claude-opus-5`, Claude Code v2.1.220 |
| Exchanges | 4 (turn 4 is the cache-invalidation event) |

Its headline: **~28K of 32K tokens per request is config, not conversation**, with
`tools[]` the single largest block at **14 272 tok (44 %)**. It named four levers —
built-in tools (L1), SessionStart hooks (L2), CLAUDE.md (L3), MCP (L4) — and shipped a
reference `settings.json`.

## Figures the repo still cites

Load-bearing across `bench/SPEC.md`, `docs/fine-tune-spec.md`, and the notes in this
directory:

- `tools[]` — 14 272 tok, 44 % of the request; 15 deferred slots, 56 804 bytes.
- L1 (built-in tools deny) — claimed ~11 K tok. Order of magnitude only; see below.
- L3 (`# claudeMd` block) — 23 314 bytes.
- L4 (MCP) — ~2.6 KB, from 83 `mcp__gitlab__*` names that were **billed and unusable**
  (`⏸ Pending approval`). This became ADR-0003.
- `system[2]` (CC harness) — ~2 644 tok, the incompressible floor.
- Byte/token ratio — **2.57–2.61 B/tok** (117 295 B / 45 646 tok), the ratio the bench
  uses to convert the expected cache-invalidation signal (~19 K tok ≈ 48 800 B).

A companion runbook (also not retained) reported the end-to-end outcome as
**27 140 → 11 971 tok/request, −55.9 %**. Treat that as an anecdote from one project, not
a target: `bench/SPEC.md` §B4 is explicit that the bench proves *mechanism and order of
magnitude*, never omniris's absolute saving, which is non-reproducible by construction.

## Claims that have since been corrected

Do not carry these forward from any surviving copy or quotation:

1. **`--setting-sources managed,system` does not exist.** At v2.1.220 the flag accepts
   only `user`, `project`, `local`. Use `--setting-sources project,local`, or
   `CLAUDE_CONFIG_DIR`. — [`bench-settings-isolation.md`](bench-settings-isolation.md)
2. **L1's five-name denylist is oversized** — in practice one well-chosen name carries
   the lever. — [`bench-deny-mechanism.md`](bench-deny-mechanism.md)
3. **L2 has a cleaner switch** than enumerating `hooks.SessionStart: []`:
   `disableAllHooks`. — [`bench-settings-isolation.md`](bench-settings-isolation.md)
4. **L4 has a flag-only form**: `--strict-mcp-config` with no `--mcp-config`. —
   [`bench-settings-isolation.md`](bench-settings-isolation.md)
5. **It missed the skills catalog entirely** — 8 319 bytes (7.5 %) in the comparability
   capture, and 29 % of a turn-1 floor on a repo with no MCP server at all. The catalog
   ships each skill's **full description**, not a bare name. This is lever 5. —
   [`../adr/0005-skills-catalog-lever-name-only.md`](../adr/0005-skills-catalog-lever-name-only.md),
   [`skill-overrides-name-only.md`](skill-overrides-name-only.md)

## What supersedes it

The discipline it sketched by hand is now the product. Levers are defined by
[ADR-0004](../adr/0004-skill-auto-applies-safe-levers.md) (safe vs advice tier) and
[ADR-0005](../adr/0005-skills-catalog-lever-name-only.md); they are measured by
`ccsnoop floor` / `fine-tune` / `cache` and proven on the wire by the bench
([`bench/SPEC.md`](../../bench/SPEC.md)), not asserted from a single capture.
