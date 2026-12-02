<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.292

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.292** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' builds BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") from inputs.path_to_bun_executable and writes it to $GITHUB_PATH with `echo "$BUN_DIR" >> "$GITHUB_PATH"`. Newlines are never stripped, so an input containing a newline adds extra PATH entries. Fix: sanitize with printf '%s' "$BUN_DIR" | tr -d '\n\r' before the write.

Locations:

- `action.yml:225`

### script-injection (severity: high)

Rule (b): step 'Install Dependencies' expands an environment variable without quotes: `cd ${GITHUB_ACTION_PATH}`. Quote it as "${GITHUB_ACTION_PATH}".

Locations:

- `action.yml:230`

### script-injection (severity: high)

Rule (b): step 'Run Claude Code Action' expands an environment variable without quotes: `run ${GITHUB_ACTION_PATH}/src/entrypoints/run.ts`. Quote the path.

Locations:

- `action.yml:298`

### script-injection (severity: high)

Rule (b): step 'Cleanup SSH signing key' expands an environment variable without quotes: `run ${GITHUB_ACTION_PATH}/src/entrypoints/cleanup-ssh-signing.ts`. Quote the path.

Locations:

- `action.yml:448`

### script-injection (severity: high)

Rule (b): step 'Revoke app token' expands an inherited environment variable without quotes: `${GITHUB_API_URL:-https://api.github.com}/installation/token || true`. Quote it as "${GITHUB_API_URL:-https://api.github.com}/installation/token".

Locations:

- `action.yml:464`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection

**Notes:**

I fixed all five findings in hardened/action/action.yml.

1. The 'Setup Custom Bun Path' step now strips newlines and carriage returns from BUN_DIR with printf '%s' | tr -d '\n\r' before writing it to $GITHUB_PATH.
2. The 'Install Dependencies' step now quotes the directory: cd "${GITHUB_ACTION_PATH}".
3. The 'Run Claude Code Action' step now quotes the path to run.ts.
4. The 'Cleanup SSH signing key' step now quotes the path to cleanup-ssh-signing.ts.
5. The 'Revoke app token' step now quotes the URL: "${GITHUB_API_URL:-https://api.github.com}/installation/token".

I made no other changes, so each command behaves as before.

