---
name: browser-flow-runner
description: [DEPRECATED — use $browser-pilot (:14096)] Run pinned deterministic browser CompiledFlows over CDP at zero LLM token cost, inspect failure handoff bundles when a site drifts, repair a single broken step with any Agent (Gemini, Codex, Claude, Antigravity), and CAS-publish immutable vN+1 experience versions into project-local stores. Use for recurring browser workflows across sites and projects.
---

# Browser Flow Runner

> **DEPRECATED**: Retired legacy Browser Flow Runner (`:6003`) has been superseded by **`$browser-pilot` (`http://127.0.0.1:14096`)**. Do NOT start or call `:6001`, `:6002`, or `:6003` in v4.0 workflows. Use [`$browser-pilot`](../browser-pilot/SKILL.md) instead.

Use the independent **Browser Flow Runner** service (`http://127.0.0.1:6003`, sibling to
`browser-env-manager :6001` and `browser-challenge-solver :6002`).

It exposes the exact same capabilities over **MCP** (`http://127.0.0.1:6003/mcp` or stdio) and
**HTTP API / bundled CLI** (`scripts/flow_runner.py`). Use MCP tools (`bfr_*`) directly when
connected; otherwise use `python3 scripts/flow_runner.py ...`.

## 1. Check Service Readiness

```bash
python3 scripts/flow_runner.py ready
python3 scripts/flow_runner.py health
```

If not running locally, start it idempotently from `/data/code/browser-flow-runner`:

```bash
/data/code/browser-flow-runner/deploy/start.sh
```

## 2. Store Isolation (Keep Experience Assets in the Owning Project)

Always pass `--store <alias>` or `--store-root <project-dir>/configs/browser_experience`
(or the matching `store` / `store_root` argument in MCP tools) so learned flows and hints stay
in the owning project's local (gitignored) directory rather than mixing across projects.

- Example alias for Manju Studio: `store="manju-studio"` (resolves to
  `/data/code/manju-studio/configs/browser_experience`).

## 3. Standard Workflow: Deterministic-First, Agent-Fallback

### Step A — Check existing pinned flows first
Before driving a recurring page manually with an Agent, check if a pinned flow already exists:

- MCP: `bfr_list_flows(store=..., site_host=..., operation_kind=...)`
- CLI: `python3 scripts/flow_runner.py list-flows --store manju-studio --site-host cp.kuaishou.com`

### Step B — Run deterministically (0 LLM tokens)
Execute the pinned flow against an existing Browser Environment Manager environment (`environment_key`),
the shared `default` gateway (`use_shared_default=True`), or an explicit CDP `websocket_url`:

- MCP: `bfr_run_flow(store=..., site_host=..., operation_kind=..., flow_ref=..., environment_key=..., variables={...})`
- CLI: `python3 scripts/flow_runner.py run-flow --store manju-studio --site-host cp.kuaishou.com --operation-kind post_audit --flow-ref kuaishou_manage_audit --env-key manju-acct-ks-01`

Interpret the returned `status`:
- `succeeded`: All deterministic steps passed at 0 LLM tokens. Read `extracted` and finish.
- `needs_human`: Stopped at a CAPTCHA, SMS code, QR login, login wall, or a `commits_effect` step without `allow_commit_steps=True`. **Never bypass verification walls**; hand supported CAPTCHAs to `$browser-challenge-solver` or ask the user while preserving the tab.
- `uncertain_side_effect`: A `commits_effect` step started and failed/timed out. **NEVER replay the flow or repeat the submit action.** Perform a read-only check on the management/status page first.
- `failed_recoverable`: A non-commit step drifted (selector changed, layout shifted). The tab and form are preserved intact, and `handoff` contains `target_id`, `failed_step`, `dom_summary`, `interactive_candidates`, `screenshot_path`, and relevant `AgentExperienceHint`s.

### Step C — Repair ONLY the broken step & publish immutable `vN+1`
When `status == "failed_recoverable"`:
1. Read `handoff.relevant_hints`, `handoff.interactive_candidates`, and `handoff.screenshot_path` (or call `bfr_inspect_live_page` on the same `target_id`).
2. Verify the new primary locator + at least one resilient fallback locator (CSS + text/placeholder/aria-label/data-testid) on the live tab.
3. Patch that single step atomically with optimistic CAS (`expected_version = flow_version`):
   - MCP: `bfr_patch_step(store=..., site_host=..., operation_kind=..., flow_ref=..., step_id=..., expected_version=..., patched_step={...}, change_note=...)`
   - CLI: `python3 scripts/flow_runner.py patch-step --store ... --file patched_step.json ...`
4. Re-run the flow (only when `handoff.replay_safe == true`) to confirm `succeeded`.
5. If a site-specific pitfall was discovered, persist it with `bfr_save_hint`.

### Step D — Record/Compile a brand-new flow or rollback a bad version
- Compile a verified action list into a new flow: `bfr_compile_trace(..., publish=True)`
- Roll back immediately if a newer version regressed (appends a new immutable version from any of the 5 retained versions): `bfr_rollback_flow(..., target_version=N)`

## Hard Safety Rules

- NEVER pass `allow_commit_steps=True` unless the user or task explicitly authorizes external submission/publishing.
- NEVER replay a flow after `highest_effect_started == "commits_effect"`.
- NEVER attempt to bypass CAPTCHA, SMS, QR, or anti-bot challenges.
- Repair adapters (`external_mcp`, `gemini_cli`, `codex_cli`, `claude_cli`, `agy_cli`, `http_callback`) are strictly read-only patch proposers and never mutate external publish state.

Read [references/api.md](references/api.md) for endpoint details, MCP tool signatures, and `CompiledFlow` step action types.
