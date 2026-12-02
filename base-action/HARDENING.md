<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.292

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.292** was hardened automatically. 4 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") (from inputs.path_to_bun_executable) to $GITHUB_PATH with `echo "$BUN_DIR" >> "$GITHUB_PATH"`. The value is not passed through printf '%s' ... | tr -d '\n\r' first. dirname keeps embedded newlines, so a multi-line input can add arbitrary PATH entries.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code' writes CLAUDE_DIR=$(dirname "$PATH_TO_CLAUDE_CODE_EXECUTABLE") (from inputs.path_to_claude_code_executable) to $GITHUB_PATH with `echo "$CLAUDE_DIR" >> "$GITHUB_PATH"`. Newlines are not stripped first with printf '%s' ... | tr -d '\n\r'.

Locations:

- `action.yml:174`

### unsafe-shell (severity: high)

Remote script piped straight into a shell: `timeout ... bash -c "curl -fsSL https://claude.ai/install.sh | bash -s -- $CLAUDE_CODE_VERSION"`.

Locations:

- `action.yml:156`

### unsafe-shell (severity: high)

Remote script piped straight into a shell: `curl -fsSL https://claude.ai/install.sh | bash -s -- "$CLAUDE_CODE_VERSION"`.

Locations:

- `action.yml:158`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, unsafe-shell

**Notes:**

I fixed all four findings in action.yml. Nothing has been run or re-scanned yet.

- **github-env-injection (2 findings):** the Bun and Claude Code directories now go through `printf '%s' | tr -d '\n\r'` before they are written to $GITHUB_PATH. A multi-line input can no longer add extra PATH entries.
- **unsafe-shell (2 findings):** the Claude Code installer is no longer piped into bash. On each attempt it is downloaded to a temp file made with mktemp under $RUNNER_TEMP, then run as `bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"`. I dropped the `-s --` from the pipe form, so the installer still gets the version as its first argument.

When the `timeout` command is available, the download and the run both happen inside one `timeout ... bash -c` call, with the file path and version passed in as arguments rather than built into the command string. As before, the 120-second limit and the 3-attempt retry cover the download as well as the install.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'Install Claude Code' step of action.yml, the $HOME/.local/bin value is now passed through printf '%s' | tr -d '\n\r' before it is written to $GITHUB_PATH. This matches the other two $GITHUB_PATH writes in the file.

### Iteration 3

**Fixes applied:** script-injection

**Notes:**

Put double quotes around ${GITHUB_ACTION_PATH} in two places in action.yml: `cd` in the 'Install Dependencies' step and `exec bun run` in the 'Run Claude Code Action' step. I made no other changes and did not run the action to test them.

