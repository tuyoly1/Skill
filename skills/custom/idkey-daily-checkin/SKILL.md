---
name: idkey-daily-checkin
description: Set up, repair, validate, and document Windows-based daily IDKey check-in automation for https://one.idkey.cc using Python, local token storage, and Windows Task Scheduler. Use when Codex needs to bootstrap C:\Dingshi, fix broken check-in scripts, replace unreliable Playwright login with manual token extraction, verify api_checkin.py results, refresh storage_state.json, or explain the workflow to a user.
---

# Idkey Daily Checkin

Use this skill to get an IDKey daily check-in workflow working reliably on Windows without depending on browser automation for login.

Default project location is `C:\Dingshi`. Prefer repairing the existing files there instead of rebuilding from scratch unless the directory is missing.

## Workflow

1. Verify whether Python is actually usable.
2. Verify whether `C:\Dingshi` already exists and whether the core files are present.
3. Install or use Python from an absolute path when shell `PATH` behavior is unreliable.
4. Prefer API check-in over browser-click automation.
5. If Playwright login triggers `hCaptcha` or Chrome shows automation control, stop using automated login and switch to manual token extraction from a normal Chrome session.
6. Keep logs readable and operationally meaningful.

## Core Files

- `C:\Dingshi\api_checkin.py`: call the check-in API using `kenny_token`
- `C:\Dingshi\storage_state.json`: hold the Playwright-format local storage state
- `C:\Dingshi\windows\install_task.cmd`: create the scheduled task
- `C:\Dingshi\windows\run_idkey_checkin.cmd`: run the daily check-in in Task Scheduler
- `C:\Dingshi\output\api_checkin.log`: manual/API run log
- `C:\Dingshi\output\tasksch.log`: scheduled task log

## Setup And Repair Procedure

### 1. Verify Python

- Run `python --version`.
- If that resolves only to the Windows Store shim or fails, check for `py`, `conda`, or install Python with `winget`.
- Prefer the absolute interpreter path if needed, for example `C:\Users\<user>\AppData\Local\Programs\Python\Python312\python.exe`.

### 2. Bootstrap Or Inspect The Project

- If a bootstrap script is provided, save and run it.
- Inspect the generated files before trusting them.
- Compile Python files with `python -m py_compile` after generation.
- If generated files contain encoding damage or syntax errors, repair the actual runtime files directly instead of blocking on the bootstrap source.

### 3. Install Dependencies

- Install from `requirements.txt`.
- Install Playwright Chromium if the project still uses Playwright for any local actions.
- Do not assume `pip` is on `PATH`; use `python -m pip` when necessary.

### 4. Acquire Login State The Reliable Way

- Avoid relying on Playwright-driven login when the site detects automation.
- If Chrome shows automation control or hCaptcha loops, direct the user to log in with normal Chrome.
- Have the user extract `kenny_token` from `Application -> Local Storage -> https://one.idkey.cc`.
- Build `storage_state.json` in this shape:

```json
{
  "cookies": [],
  "origins": [
    {
      "origin": "https://one.idkey.cc",
      "localStorage": [
        {
          "name": "kenny_token",
          "value": "TOKEN_HERE"
        }
      ]
    }
  ]
}
```

### 5. Validate API Check-in

- Run `api_checkin.py`.
- Treat HTTP `200` as proof that the authentication and endpoint path are working.
- Interpret `status=success` as successful check-in.
- Interpret `status=fail` with zero deltas as "already checked in or no reward change" unless the API clearly says otherwise.
- Keep logs explicit about this distinction so the user does not think the automation is broken.

### 6. Create And Verify The Scheduled Task

- Create the task `IDKeyDailyCheckin`.
- Prefer a task runner script that uses an absolute Python path or falls back gracefully.
- Trigger the task once with `schtasks /Run /TN "IDKeyDailyCheckin"` and inspect `tasksch.log`.
- Expect older log lines to remain unless you intentionally rotate or clear the log.

## Common Fixes

- `Missing storage_state.json`: recreate the file from a fresh `kenny_token`
- `401` or other auth failure: re-login in normal Chrome and refresh the token
- `python` not found in scheduled runs: update the runner to use the absolute interpreter path
- `hCaptcha` loop during automated login: stop using automated login and switch to manual token extraction
- confusing `status=fail` logs: adjust logging to describe the likely business meaning instead of implying script failure

## Output Expectations

- Leave the project in a runnable state.
- Tell the user exactly which files were changed.
- Distinguish clearly between environmental blockers, authentication blockers, and business-level check-in outcomes.
- If a manual user action is required, reduce it to the smallest safe step and continue the automation around it.

## Typical User Requests

- "Set up daily IDKey auto check-in on this Windows PC."
- "My IDKey task exists but it stopped checking in."
- "Playwright login keeps triggering hCaptcha. Fix it."
- "Use my token to rebuild storage_state.json and test the API."
- "Summarize this IDKey setup and generate documentation."
