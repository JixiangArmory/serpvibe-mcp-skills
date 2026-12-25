---
name: browser-challenge-solver
description: [DEPRECATED — use $browser-pilot (:14096)] Resolve a CAPTCHA or human verification challenge blocking an authorized browser task by handing the existing managed tab to Browser Challenge Solver. Use the current CDP connection and target ID; supports reCAPTCHA v2, Enterprise v2, hCaptcha, Turnstile, image text CAPTCHAs, and eligible Cloudflare challenge pages. Does not handle SMS, email codes, MFA, identity checks, or account recovery.
---

# Browser Challenge Solver

> **DEPRECATED**: Retired/restricted legacy Browser Challenge Solver (`:6002`) has been superseded by **`$browser-pilot` (`http://127.0.0.1:14096`)**. Do NOT start or call `:6001`, `:6002`, or `:6003` in v4.0 workflows. Use [`$browser-pilot`](../browser-pilot/SKILL.md) instead.

When a supported verification challenge blocks the current authorized task, use
this skill before asking the user to solve it manually. Work in the original
Browser Environment Manager browser and tab, using the exact `target_id`.
Pause other automation on that tab until the
solver returns. Other tabs, connections and agents continue working.

The shared `default` gateway allows concurrent sockets: keep the original
controller connected and let the solver open its own socket.

When the original grant has `environment.environment_key`, use the existing
[$browser-env-manager](../browser-env-manager/SKILL.md) to acquire a separate
connection for the solver with the original grant's `environment.environment_key`
and manager origin. Omit proxy, egress and lifecycle options so the saved browser
configuration is reused. This obtains another connection to the same running
browser; keep the original controller and other agents connected. Pass the new
private grant file to the solve command. Do not call `--temporary` or create a
replacement environment. If acquisition fails, preserve every existing connection
and report the manager error; do not restart or rotate the browser to recover.

A ticket permits one active socket. A temporary environment, or an existing
caller-owned grant explicitly selected for serial handoff, retains that flow:
close only the requesting caller's exclusively owned socket, pass that same grant
to the solver, then reconnect promptly with it. Other callers' independent
connections remain open. Never close a socket shared with other agents. If the
caller cannot yield it, stop the handoff. Do not acquire a new temporary browser.

## Resolve the current challenge

When the original grant has `environment.environment_key`, acquire the solver
connection once from the same manager origin and existing environment key:

```bash
python3 ../browser-env-manager/scripts/browser_env_manager.py --origin http://MANAGER_HOST:6001 acquire --key EXISTING_ENVIRONMENT_KEY --client-name challenge-solver --retry-attempts 1
```

The helper prints the path of a private grant file. Use that file below. For a
temporary environment or an explicitly selected serial handoff, use the original
grant after yielding only its exclusively owned socket:

```bash
python3 scripts/challenge_solver.py solve --grant-file /private/connection.json --target-id PAGE_ID
```

For the shared `default` browser:

```bash
python3 scripts/challenge_solver.py solve --shared-default --target-id PAGE_ID
```

Paths are relative to this skill directory; use absolute script paths from
another working directory. The helper uses `CHALLENGE_SOLVER_URL`, defaulting to
`http://127.0.0.1:6002`. It reads `CHALLENGE_SOLVER_TOKEN` when configured. The
shared default uses `BROWSER_ENV_MANAGER_URL` (default `http://127.0.0.1:6001`)
and its usual optional Bearer token. A grant's URL and every returned WebSocket
header are forwarded unchanged. The solve command uses the selected grant and
does not acquire another lease itself.

The service owns provider keys; never put them into tool arguments or messages.
Do not print a grant, connection ticket, proxy password, CAPTCHA answer or token.

Supply a site-specific, visible success marker when available:

```bash
python3 scripts/challenge_solver.py solve --grant-file /private/connection.json --target-id PAGE_ID --success-selector '#verification-success'
```

For an image text CAPTCHA, inspect the page and identify the image and its answer
input. Only the image region is sent for recognition:

```bash
python3 scripts/challenge_solver.py solve --grant-file /private/connection.json --target-id PAGE_ID --image-selector '#captcha-image' --response-selector '#captcha-answer'
```

Use `--widget-selector` to select one widget when multiple challenges are present.
Use `--response-selector` only for the selected widget's actual response field.
Optional `--provider capsolver|2captcha` selects one service explicitly; automatic
selection uses configured providers supported for that challenge and rotates to an
alternate configured provider on a subsequent retry. A solve creates at most one
paid provider task, and the service enforces a server-side ceiling (default 3 paid
attempts per blocked target/page; see `CHALLENGE_SOLVER_MAX_ATTEMPTS`). Allow at
most **3 solve attempts total** (1 initial + up to 2 retries) for a blocked step;
never loop indefinitely. See [api.md](references/api.md) for all options.

## Continue from the result

- `solved`, `verified: true`: the supplied visible page success marker was observed.
  Resume the original task in the same tab.
- `token_applied`, `verified: false`: an answer or clearance was applied. Inspect
  the page, then perform the original task's already authorized continuation and
  verify its result. This is not proof that the website accepted the answer. If the
  site rejects the answer and presents a fresh solvable challenge, retry only within
  the 3-attempt total ceiling and never replay an already-executed business action.
- `not_detected`: no supported challenge was found. Inspect the original tab;
  this is not proof that verification passed.
- `needs_human` (including `max_attempts_exceeded`), `failed`, or `timeout`: stop
  automatic solve attempts immediately, report the reason, and preserve the tab and
  form for the user. A timed-out or uncertain submission may still have created a
  paid task; do not repeat it automatically.

The service never submits a business form or closes the tab. A site's CAPTCHA
callback may itself continue the current flow. Check the page before repeating
any original action after the solve. Do not repeat a purchase, publication,
message, registration or another external action merely to test the answer.

## Cloudflare challenge pages

Whole-page Cloudflare challenges require the exact same public static/sticky proxy
already used by the browser and a matching supported User-Agent. If that public
proxy is available in a private file `{"proxy_url":"http://user:password@host:port"}`,
pass `--proxy-file /private/original-proxy.json` (do not pass a `127.0.0.1` or
private LAN Proxy Manager relay URL, which external solver vendors cannot reach).
Never acquire a different proxy or rotate the browser to make the solver work.
Missing same-egress information returns `same_egress_proxy_required`; a non-public
proxy address returns `non_public_proxy_unsupported`.

The solver preserves the document by default. Add `--reload-safe` only when the
target is a read-only, safe-to-reload challenge page; it permits one reload of
that same tab after applying clearance. Never use it for a form with unsent input
or a page reached through a state-changing submission.

The service keeps its CDP connection active while waiting for the provider and
closes only that connection on return. Keep original and peer connections open
in the concurrent flows; reconnect only a caller that explicitly yielded its own
socket for serial handoff. Do not close the target, restart Chrome, release any
grant, change its IP, or open a replacement tab as solver cleanup.
SMS/email verification, MFA, identity checks and unsupported challenge types
remain with the original task or the user.
