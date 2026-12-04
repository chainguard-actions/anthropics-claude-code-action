<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.295

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.295** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR, which comes from inputs.path_to_bun_executable via PATH_TO_BUN_EXECUTABLE and dirname, to $GITHUB_PATH without first running printf '%s' ... | tr -d '\n\r'. A value with a newline in it can add extra PATH entries: echo "$BUN_DIR" >> "$GITHUB_PATH"

Locations:

- `action.yml:225`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Setup Custom Bun Path' step, BUN_DIR now has newlines and carriage returns removed with printf '%s' | tr -d '\n\r' before it is written to $GITHUB_PATH. I changed action.yml (the reported location) and made the same change to the identical step in base-action/action.yml. dirname still runs as a plain assignment on its own line, so if it fails the step stops the same way it did upstream. Nothing was run to test this.

