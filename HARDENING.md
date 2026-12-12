<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.298

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.298** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR, which comes from inputs.path_to_bun_executable through env PATH_TO_BUN_EXECUTABLE and dirname, to $GITHUB_PATH without the newline strip: `echo "$BUN_DIR" >> "$GITHUB_PATH"`. If the value contains a newline, it adds extra PATH entries. Fix: `safe=$(printf '%s' "$BUN_DIR" | tr -d '\n\r')` and then write "$safe".

Locations:

- `action.yml:225`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Setup Custom Bun Path' step, BUN_DIR now has newlines and carriage returns stripped (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_PATH. Fixed in action.yml, where the finding was reported, and in base-action/action.yml, which had the same pattern.

