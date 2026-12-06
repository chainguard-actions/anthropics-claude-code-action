<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.296

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.296** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") to $GITHUB_PATH. The value comes from inputs.path_to_bun_executable and is not passed through printf '%s' | tr -d '\n\r' first. If the value contains a newline, an extra PATH entry can be injected: echo "$BUN_DIR" >> "$GITHUB_PATH"

Locations:

- `action.yml:225`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Setup Custom Bun Path' step of action.yml, and the same step in base-action/action.yml, BUN_DIR now goes through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_PATH. A newline in the input can no longer add an extra PATH entry. Nothing was run to test this. The rest of each step is unchanged: dirname still runs as its own assignment, so a failure still stops the step.

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Added double quotes around the four unquoted variable expansions in action.yml: the `cd "${GITHUB_ACTION_PATH}"` line in Install Dependencies, the run.ts path in Run Claude Code Action, the cleanup-ssh-signing.ts path in Cleanup SSH signing key, and the curl URL in Revoke app token. All four steps run under bash. Each value is a single path or URL, so adding quotes doesn't change how the action behaves. Not tested.

