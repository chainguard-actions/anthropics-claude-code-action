<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.293

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.293** was hardened automatically. 4 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE"), which comes from inputs.path_to_bun_executable, to $GITHUB_PATH with `echo "$BUN_DIR" >> "$GITHUB_PATH"`. Nothing strips newlines first (no printf '%s' ... | tr -d '\n\r'). A value with embedded newlines can add arbitrary PATH entries.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code' writes CLAUDE_DIR=$(dirname "$PATH_TO_CLAUDE_CODE_EXECUTABLE"), which comes from inputs.path_to_claude_code_executable, to $GITHUB_PATH with `echo "$CLAUDE_DIR" >> "$GITHUB_PATH"`. Nothing strips newlines first (no printf '%s' ... | tr -d '\n\r').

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

I fixed all four findings in hardened/action/action.yml. I haven't run the action, so none of these changes are tested yet.

- **PATH writes (github-env-injection, 2 findings):** the 'Setup Custom Bun Path' and 'Install Claude Code' steps now remove CR/LF characters from the directory (`printf '%s' | tr -d '\n\r'`) before writing it to $GITHUB_PATH. A path value containing newlines can no longer add extra PATH entries.
- **Installer (unsafe-shell, 2 findings):** both `curl ... | bash -s -- VERSION` forms now download install.sh to a temporary file made with mktemp, check that it isn't empty, and run it as `bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"`. I dropped the `-s --` from the pipe form, so the script still gets the version as its first argument. When `timeout` is available, the download and the install each get their own 120-second limit with the same options as before. Upstream had one limit for both together, so the slowest case can now take up to about twice as long per attempt. The temporary file is deleted after each attempt, and the 3-attempt retry loop is unchanged.

The download is checked only for being non-empty. Nothing verifies its contents, because upstream doesn't publish a checksum for install.sh. A search found no other piped installers or $GITHUB_PATH writes from inputs in action.yml.

### Iteration 2

**Fixes applied:** script-injection, github-env-injection

**Notes:**

Fixed both findings in action.yml. In the Install Dependencies and Run Claude Code Action steps, $GITHUB_ACTION_PATH is now double-quoted: cd "${GITHUB_ACTION_PATH}" and exec bun run "${GITHUB_ACTION_PATH}/src/index.ts". In the Install Claude Code step, the $HOME/.local/bin entry now has newlines and carriage returns stripped before it is written to $GITHUB_PATH. Nothing else changed, and I didn't run the action to test these edits.

