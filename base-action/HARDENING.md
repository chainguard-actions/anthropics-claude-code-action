<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.291

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.291** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") to $GITHUB_PATH. The value comes from inputs.path_to_bun_executable and is not passed through printf '%s' ... | tr -d '\n\r' first. A value containing a newline can add extra PATH entries.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code' writes CLAUDE_DIR=$(dirname "$PATH_TO_CLAUDE_CODE_EXECUTABLE") to $GITHUB_PATH with `echo "$CLAUDE_DIR" >> "$GITHUB_PATH"`. The value comes from inputs.path_to_claude_code_executable and its newlines are not stripped first.

Locations:

- `action.yml:174`

### script-injection (severity: high)

Rule (b), unquoted variable expansion. Step 'Install Dependencies' runs `cd ${GITHUB_ACTION_PATH}` and step 'Run Claude Code Action' runs `exec bun run ${GITHUB_ACTION_PATH}/src/index.ts`. Both expand the env var without double quotes, so the shell splits the value on whitespace and expands globs. Quote them: "${GITHUB_ACTION_PATH}".

Locations:

- `action.yml:141`
- `action.yml:189`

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

**Fixes applied:** github-env-injection, script-injection, unsafe-shell

**Notes:**

All five findings are fixed in action.yml. I haven't run the action to check the changes.

- **PATH writes:** the custom Bun and Claude Code directories now have newlines and carriage returns removed (`printf '%s' | tr -d '\n\r'`) before they are written to $GITHUB_PATH.
- **Unquoted paths:** `${GITHUB_ACTION_PATH}` is now in double quotes in both places, the `cd` in 'Install Dependencies' and the `exec bun run .../src/index.ts` in 'Run Claude Code Action'.
- **Piped installer:** in both branches (with and without `timeout`), install.sh is now downloaded to a mktemp file, checked to be non-empty, and run as `bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"`. I dropped the `-s --`, so the script still gets the version as $1. The temp file is deleted after each attempt, and the 3-attempt retry loop is unchanged.
- **Timeout change:** the `timeout ... 120` limit now applies only to running the script. Before, it also covered the download. The download in that branch now has its own `curl --max-time 60`, so one attempt can take up to about 3 minutes where it used to be capped at 2.

