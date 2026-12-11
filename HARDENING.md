<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.297

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.297** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' builds BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") from inputs.path_to_bun_executable and writes it with `echo "$BUN_DIR" >> "$GITHUB_PATH"`. Nothing strips newlines first (no printf '%s' | tr -d '\n\r'), so a value with embedded newlines can add extra PATH entries.

Locations:

- `action.yml:225`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Setup Custom Bun Path' step of action.yml, BUN_DIR now has its newlines and carriage returns removed (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_PATH. A path with embedded newlines can no longer add extra PATH entries. The dirname call is unchanged and left as its own assignment, so it still stops the step if it fails. Nothing was run to test this; the next analysis pass should confirm the finding is gone.

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, I put double quotes around four unquoted env-var expansions: `cd "${GITHUB_ACTION_PATH}"` in 'Install Dependencies', the entrypoint path in 'Run Claude Code Action' (run.ts) and in 'Cleanup SSH signing key' (cleanup-ssh-signing.ts), and the curl URL `"${GITHUB_API_URL:-https://api.github.com}/installation/token"` in 'Revoke app token'. Each value is a single path or URL, so quoting it changes nothing about how the action runs. Nothing was run or tested.

