<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.294

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.294** was hardened automatically. 4 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path': BUN_DIR is computed with dirname from the workflow-controlled input inputs.path_to_bun_executable (passed in as env PATH_TO_BUN_EXECUTABLE). It is written with `echo "$BUN_DIR" >> "$GITHUB_PATH"` without first running printf '%s' | tr -d '\n\r'. If the input contains a newline, extra PATH entries can be injected.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code': CLAUDE_DIR is computed with dirname from the workflow-controlled input inputs.path_to_claude_code_executable (passed in as env PATH_TO_CLAUDE_CODE_EXECUTABLE). It is written with `echo "$CLAUDE_DIR" >> "$GITHUB_PATH"` without first running printf '%s' | tr -d '\n\r'. If the input contains a newline, extra PATH entries can be injected.

Locations:

- `action.yml:174`

### unsafe-shell (severity: high)

Step 'Install Claude Code' pipes a remote script straight into a shell: `timeout ... bash -c "curl -fsSL https://claude.ai/install.sh | bash -s -- $CLAUDE_CODE_VERSION"`. The script should be downloaded to a file first, checked, and then run as a separate step.

Locations:

- `action.yml:156`

### unsafe-shell (severity: high)

Step 'Install Claude Code' (fallback branch) pipes a remote script straight into a shell: `curl -fsSL https://claude.ai/install.sh | bash -s -- "$CLAUDE_CODE_VERSION"`. The script should be downloaded to a file first, checked, and then run as a separate step.

Locations:

- `action.yml:158`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, unsafe-shell

**Notes:**

I changed two steps in hardened/action/action.yml. Nothing has been run or tested.

- **Unsafe shell (both places in 'Install Claude Code'):** the installer was being piped straight from claude.ai into bash. It is now downloaded to a temp file made with mktemp, checked that the file is not empty, then run as `bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"`. The `-s --` from the pipe form was dropped, so the script still gets the version as its first argument. The 3-attempt retry is unchanged and the temp file is deleted after each attempt.
- **Timeout change:** upstream's single 120s limit covered both the download and the install. Now the download has its own 60s limit and the install keeps 120s, so one attempt can take up to about 180s instead of 120s. The --foreground and --kill-after=10 options are kept.
- **GitHub PATH injection:** in 'Setup Custom Bun Path' (BUN_DIR) and in the custom-executable branch of 'Install Claude Code' (CLAUDE_DIR), newlines are now removed with `printf '%s' | tr -d '\n\r'` before the folder is added to $GITHUB_PATH.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'Install Claude Code' step, the $HOME/.local/bin path is now passed through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_PATH. This matches how the other two $GITHUB_PATH writes in the file are already cleaned. No other part of the step changed.

### Iteration 3

**Fixes applied:** script-injection

**Notes:**

Added double quotes around the two GITHUB_ACTION_PATH expansions in action.yml. The 'Install Dependencies' step now runs cd "${GITHUB_ACTION_PATH}". The 'Run Claude Code Action' step now runs exec bun run "${GITHUB_ACTION_PATH}/src/index.ts". Both steps use bash, so the quoting is correct. Nothing else changed, and I didn't run the action to test it.

