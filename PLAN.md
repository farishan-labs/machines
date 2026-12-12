# machines — Plan: unified cross-machine inventory

Status: Draft. Owner: Faris Han (+ agents). Product repo: `farishan-labs/machines`.
Usage repo (to be created): `farishan/machines` (private).

## Goal

Answer "show me my machines" identically from any agent on any machine
(Mac, Oscar, VPS, phone) by sharing one canonical inventory file consumed by
the `machines` tool. Do not reinvent T3 Code environments or herdr-core (hc);
reuse them for remote execution/delegation. Build only the glue.

## Product vs. usage split (P-006, P-009)

- `farishan-labs/machines` — the public tool (code, docs, releases). Generic, reusable.
- `farishan/machines` — your personal inventory data + config (private). Consumes the tool.

## Scope

Machines in inventory (all frequently used): this Mac, Oscar (ThinkPad), Han VPS, phone.
Desktop app is lowest priority — skip.

## Principles applied

- P-001/P-007: reuse `farishan-labs/machines` core; wrap it, don't fork.
- P-009: wrapper stays tiny (skill + command + install target).
- P-011/P-021: research gate before creating the usage repo (Phase 0).
- P-013: agent adapter is the only harness-aware code.
- P-015/P-016: usage repo is private; scan for secrets before commit.
- P-020: add `--json`/`--plain` to CLI (currently missing).
- P-025: add `install`/`uninstall` targets (currently missing).
- ⚠️ P-005 (Go static binary): `machines` is Bun/TS today. Keep Bun for the
  wrapper; note P-005 as a future migration candidate, not a blocker.

## Phase 0 — Research gate (~30 min)

Survey prior art for "machine inventory as code": chezmoi machine profiles,
devbox, osquery, `~/.config/machines` conventions. Document reuse-vs-build
decision in the usage repo README. Expected: nothing matches the org-labeled
prefs model; wrap `machines`.

## Phase 1 — Core edits in `farishan-labs/machines`

1. Add `MACHINES_FILE` env support (mirror `PREFERENCES_FILE`): load inventory
   from a JSON file; env wins on conflict.
2. Add `--json` and `--plain` to `list`/`show` (P-020).
3. Add `machines whoami` (detect current machine by hostname → id). Keep the
   shared list pure/identical across machines.
4. Add `Makefile` with `install`/`uninstall` → `~/.local/bin/machines`
   (P-025, idempotent `cp -f`, uninstall removes only the artifact).
5. Extend `MachineOs` with `android`/`ios` for the phone entry (small, low risk).
6. Tests + typecheck; commit + push.

## Phase 2 — Create `farishan/machines` (private)

1. `machines.json` with the 4 machines (embedded prefs, org-labeled paths).
2. README: purpose, sync discipline (edit → commit → push → pull on others),
   P-015/P-016 scan note.
3. `.gitignore` for local-only overrides.
4. Optional `machines.work.json` slot if work/personal split is wanted later.

## Phase 3 — Harness glue (two layers)

`machines` is harness-agnostic and fully usable standalone (CLI + `--json` +
`whoami` + web). Glue splits into two layers:

- **Harness-agnostic skill (ships with the product):** `farishan-labs/machines`
  ships `skills/machines/SKILL.md` (Agent Skills spec). Any harness can load it;
  no `farishan/agent` required. This is the portable, non-harness-aware layer.
- **Harness-specific glue (adapter pack in `farishan/agent`):** OpenCode command
  (`commands/machines.md`), pi extension, install wiring. Optional — removing
  it does not break `machines`. The same pack hosts glue for non-FHL tools
  (e.g. `diagram-design`), so `farishan/agent` is the user's personal
  harness-customization layer, not coupled to any single product.

1. `commands/machines.md` + `skills/machines/SKILL.md` wrapping
   `machines list --json` → consistent summary.
2. Install `machines` on each machine via Phase 1 `make install`.
3. Set `MACHINES_FILE` (shell rc or env file) to the cloned `machines.json`.
4. Symlink/install per the agent repo profile steps (idempotent).

## Phase 4 — Verify consistency

Run `machines list --json` on each machine; diff outputs. Confirm identical
(except `whoami`). Run `doctor --offline` where available.

## Phase 5 (later) — VPS + phone

- VPS: same install + env; agent there calls the same CLI.
- Phone: inventory entry only; no tooling.

## Open decisions (resolved defaults)

1. Naming: `farishan/machines` (private). ✓
2. Visibility: private. ✓
3. Work machines in personal inventory: include all in one private file
   (simplest; matches "all machines"). Split into merged files later if needed.
4. Phone OS: extend enum with `android`/`ios`. ✓
5. Research: Phase 0 runs first, then code.

## Non-goals

- No new repo for the tool itself (reuse `farishan-labs/machines`).
- No *harness-specific* glue in the product repo; `machines` stays
  standalone-usable, but it *does* ship a harness-agnostic portable skill.
- No rewrite to Go now (P-005 deferred).
- No desktop app work (lowest priority).
- No reinventing T3 Code environments or hc; reuse for remote execution.
