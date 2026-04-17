---
name: scheduled-checkin-automation
description: Build, repair, validate, and document daily or periodic website/app check-in automation using Python, Playwright, requests, persisted login state, and schedulers such as Windows Task Scheduler, cron, or GitHub Actions. Use when Codex needs to automate sign-in/check-in/reward collection flows, decide between browser automation and direct API calls, handle CAPTCHA or anti-bot blockers, persist cookies or storage_state, secure credentials in env vars or .env, configure recurring execution, or explain how a timed check-in workflow should be maintained.
---

# Scheduled Check-in Automation

Use this skill to build reliable recurring check-in automation for websites or apps that grant daily rewards, traffic, points, or similar bonuses.

Prefer a maintainable workflow over a flashy one. A script that reuses a saved login state and survives daily scheduling is better than a brittle "always log in from scratch" browser flow.

## Workflow

1. Inspect the target first.
2. Choose the simplest viable execution path.
3. Make authentication survivable.
4. Implement explicit state detection before acting.
5. Extract a user-meaningful result.
6. Package the job for recurring execution.
7. Validate the recurring path, not only the happy-path script.

## 1. Inspect The Target First

- Open the real login page and panel page before coding.
- Identify whether the site uses:
  - plain form POST or JSON login
  - Cloudflare, hCaptcha, Geetest, or similar anti-bot gates
  - frontend-triggered AJAX check-in endpoints
  - DOM-only button flows with no obvious API
- Search the loaded JS for clues such as `checkin`, `signin`, `reward`, `/user/checkin`, `swal`, or fetch/XHR calls.
- Do not assume yesterday's endpoint shape still works; re-check unstable websites.

## 2. Choose The Simplest Viable Path

- Prefer direct HTTP requests if:
  - login is simple
  - the check-in endpoint is obvious
  - no fragile crypto, signed params, or browser-only state is required
- Prefer Playwright if:
  - the site is JS-heavy
  - buttons trigger hidden AJAX
  - the login flow depends on browser behavior
  - anti-bot behavior makes plain `requests` unreliable
- When both are useful:
  - use Playwright as the primary or bootstrap path
  - provide a lightweight `requests` fallback when cookies or storage state can be reused

## 3. Make Authentication Survivable

- Never hardcode email, password, tokens, cookies, or storage state in source files.
- Load secrets from `os.environ` or `.env`.
- If CAPTCHA or anti-bot checks block full automation:
  - stop insisting on "fully automatic login every run"
  - switch to "manual first login, then reuse saved login state"
- For browser-based flows, prefer:
  - `.env` for username/password
  - Playwright `storage_state.json` for persisted authenticated state
  - optional Base64 transport of storage state for GitHub Secrets
- For HTTP-based flows, prefer:
  - imported cookies
  - saved session tokens
  - login only when the site truly allows it without CAPTCHA

## 4. Detect State Before Acting

- Navigate to the authenticated panel page and determine:
  - whether the user is already checked in
  - whether the check-in control is enabled
  - whether the site is silently redirecting back to login
- Do not click blindly.
- Use explicit waits in Playwright:
  - wait for specific selectors
  - wait for a dashboard URL or authenticated marker
  - wait for network/DOM stabilization without hanging forever
- In HTTP flows, inspect the returned HTML or JSON for:
  - already-checked-in hints
  - reward text
  - remaining balance or traffic markers

## 5. Extract A User-Meaningful Result

- Log a concrete business result, not only "success".
- Prefer outputs like:
  - `check-in response: you received 819 MB`
  - `already checked in today`
  - `remaining balance=27.4 GB`
- Parse and report whatever the site naturally exposes:
  - reward amount
  - total or remaining balance
  - daily usage
  - panel counters after check-in

## 6. Harden The Implementation

- Add `logging` with clear `INFO` and `ERROR` messages.
- Catch common failures explicitly:
  - timeout
  - missing DOM elements
  - auth failure
  - redirected-to-login state
  - non-JSON API responses
- Keep file layout small and operational:
  - main Playwright script
  - optional requests fallback
  - shared parsing helpers only if they remove duplication
  - `.env.example`
  - `requirements.txt`
  - scheduler entrypoint if needed
- Ignore secrets and runtime artifacts in `.gitignore`, especially:
  - `.env`
  - logs
  - `playwright/.auth/`
  - session exports

## 7. Package The Recurring Path

- Support at least one local scheduler and one cloud scheduler when asked.
- On Windows:
  - prefer a dedicated runner script with absolute paths
  - write logs to a stable file
  - verify the scheduled task by triggering it once manually
- On Linux:
  - provide a cron line with explicit working directory and interpreter path
- On GitHub Actions:
  - install dependencies and browsers explicitly
  - store credentials and serialized login state in repository secrets
  - state clearly that scheduled runs execute in a fresh environment
  - be explicit about timezone handling and cron timing

## 8. Validate The Real Deployment Path

- Validate more than `python script.py`.
- Also validate:
  - first-run login bootstrap
  - rerun after "already checked in"
  - local scheduled execution
  - cloud execution with restored state
- When a job succeeds, surface the proof:
  - exit code `0`
  - log lines showing reward or already-checked-in state
  - next scheduled run time when applicable

## Common Repair Patterns

- CAPTCHA breaks automated login:
  - keep Playwright for the panel/check-in flow
  - reuse saved authenticated state instead of repeated login attempts
- Requests login returns verification errors:
  - stop direct login attempts
  - import session cookies or browser state
- Scheduled run fails but manual run works:
  - switch to absolute interpreter/script paths
  - ensure working directory is set
  - log stdout/stderr to files
- Cloud run fails after previously working:
  - refresh storage state locally
  - re-encode and replace the GitHub secret

## Output Expectations

- Leave behind a runnable automation, not just a proof-of-concept script.
- Tell the user:
  - which path was chosen: Playwright, requests, or hybrid
  - where credentials are loaded from
  - where state is saved
  - how the recurring job is scheduled
  - what the last validation result was
- If a manual step is unavoidable, reduce it to the smallest safe action and automate everything around it.

## Typical User Requests

- "Build a daily auto check-in script for this website."
- "This site has CAPTCHA. Change it to a stable long-term approach."
- "Give me both a local scheduler and a GitHub Actions version."
- "If the API is simple, also provide a lightweight requests fallback."
- "Repair this existing check-in script so it can be maintained long term."
