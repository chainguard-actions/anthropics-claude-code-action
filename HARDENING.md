<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.294

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.294** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

action.yml step 'Setup Custom Bun Path': BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") comes from inputs.path_to_bun_executable and is written with `echo "$BUN_DIR" >> "$GITHUB_PATH"`. Nothing removes newlines first (no printf '%s' | tr -d '\n\r'), so a value containing newlines can add extra PATH entries.

Locations:

- `action.yml:225`

### script-injection (severity: high)

action.yml step 'Install Dependencies': rule (b) is violated. An inherited env var is expanded without quotes: `cd ${GITHUB_ACTION_PATH}`. Quote it as "${GITHUB_ACTION_PATH}".

Locations:

- `action.yml:230`

### script-injection (severity: high)

action.yml step 'Run Claude Code Action': rule (b) is violated. Unquoted expansion: `run ${GITHUB_ACTION_PATH}/src/entrypoints/run.ts`. Quote it as "${GITHUB_ACTION_PATH}/src/entrypoints/run.ts".

Locations:

- `action.yml:298`

### script-injection (severity: high)

action.yml step 'Cleanup SSH signing key': rule (b) is violated. Unquoted expansion: `run ${GITHUB_ACTION_PATH}/src/entrypoints/cleanup-ssh-signing.ts`.

Locations:

- `action.yml:448`

### script-injection (severity: high)

action.yml step 'Revoke app token': rule (b) is violated. An inherited env var is expanded without quotes in the URL: `${GITHUB_API_URL:-https://api.github.com}/installation/token`. Quote the whole URL argument.

Locations:

- `action.yml:464`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

I fixed all five findings in hardened/action/action.yml.

- 'Setup Custom Bun Path' (github-env-injection): newlines and carriage returns are now stripped with printf '%s' | tr -d '\n\r' before the directory is written to $GITHUB_PATH.
- Four script-injection findings: I added double quotes around each unquoted expansion. That covers `cd "${GITHUB_ACTION_PATH}"`, the run.ts entrypoint path, the cleanup-ssh-signing.ts entrypoint path, and the whole curl URL in 'Revoke app token' (`"${GITHUB_API_URL:-https://api.github.com}/installation/token"`).

All of these are single-value paths or URLs, so quoting them doesn't change how the commands behave. I didn't run the workflow or re-run the analysis to confirm.

