<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action/v1.0.291

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action/v1.0.291** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Setup Custom Bun Path' step in the composite action builds BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") from inputs.path_to_bun_executable, a value the calling workflow controls. It then runs `echo "$BUN_DIR" >> "$GITHUB_PATH"` without first stripping newlines with `printf '%s' ... | tr -d '\n\r'`. If the value contains a newline, extra PATH entries can be added. Fix: safe=$(printf '%s' "$BUN_DIR" | tr -d '\n\r'); echo "$safe" >> "$GITHUB_PATH".

Locations:

- `action.yml:225`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml's 'Setup Custom Bun Path' step, newlines and carriage returns are now removed from BUN_DIR (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_PATH. The dirname call stays a separate bare assignment, so errexit still stops the step if it fails. base-action/action.yml had the same problem with BUN_DIR and with CLAUDE_DIR from path_to_claude_code_executable; I fixed both the same way. Other $GITHUB_PATH writes only use fixed strings or $HOME. I left the 'curl https://claude.ai/install.sh | bash' installer in base-action/action.yml unchanged because it wasn't part of these findings, so a later scan may still flag it as unsafe-shell.

