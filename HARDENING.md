<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.293

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.293** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes a value built from inputs.path_to_bun_executable to $GITHUB_PATH without sanitizing it first. The input goes through the PATH_TO_BUN_EXECUTABLE env var, then BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE"), then `echo "$BUN_DIR" >> "$GITHUB_PATH"`. If the input contains newlines, it adds extra PATH entries. Fix: strip CR/LF just before the write, e.g. safe=$(printf '%s' "$BUN_DIR" | tr -d '\n\r').

Locations:

- `action.yml:201`

### script-injection (severity: high)

Rule (b), unquoted expansion. Step 'Install Dependencies' runs `cd ${GITHUB_ACTION_PATH}` without quotes. This is a process env var read inside a composite action's run block, so it should be double-quoted: cd "${GITHUB_ACTION_PATH}".

Locations:

- `action.yml:206`

### script-injection (severity: high)

Rule (b), unquoted expansion. Step 'Run Claude Code Action' runs `run ${GITHUB_ACTION_PATH}/src/entrypoints/run.ts` without quotes. The other uses of the variable in the same command are quoted. It should be "${GITHUB_ACTION_PATH}/src/entrypoints/run.ts".

Locations:

- `action.yml:267`

### script-injection (severity: high)

Rule (b), unquoted expansion. Step 'Cleanup SSH signing key' runs `run ${GITHUB_ACTION_PATH}/src/entrypoints/cleanup-ssh-signing.ts` without quotes. It should be double-quoted.

Locations:

- `action.yml:400`

### script-injection (severity: high)

Rule (b), unquoted expansion. Step 'Revoke app token' passes `${GITHUB_API_URL:-https://api.github.com}/installation/token` to curl without quotes. This env var comes from the environment and is used in a URL. It should be quoted: "${GITHUB_API_URL:-https://api.github.com}/installation/token".

Locations:

- `action.yml:415`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

action.yml: 'Setup Custom Bun Path' now strips CR/LF from BUN_DIR (SAFE_BUN_DIR via printf|tr -d '\n\r') before writing to $GITHUB_PATH. Double-quoted the GITHUB_ACTION_PATH expansions in 'Install Dependencies' (cd), 'Run Claude Code Action' (run.ts path), 'Cleanup SSH signing key' (cleanup-ssh-signing.ts path), and the curl URL in 'Revoke app token'. No behavior changes otherwise.

