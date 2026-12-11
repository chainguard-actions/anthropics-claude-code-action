<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.297

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.297** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE") to $GITHUB_PATH. The value comes from inputs.path_to_bun_executable and has no newline strip (printf '%s' ... | tr -d '\n\r') before the write. A value with an embedded newline adds extra PATH entries.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code' writes CLAUDE_DIR=$(dirname "$PATH_TO_CLAUDE_CODE_EXECUTABLE") to $GITHUB_PATH (line 174). The value comes from inputs.path_to_claude_code_executable and has no newline strip (printf '%s' ... | tr -d '\n\r') before the write. It also writes "$HOME/.local/bin" (line 169), which uses the inherited HOME variable, also without the newline strip.

Locations:

- `action.yml:174`
- `action.yml:169`

### unsafe-shell (severity: high)

Remote script piped straight to a shell inside a timeout wrapper: timeout ... bash -c "curl -fsSL https://claude.ai/install.sh | bash -s -- $CLAUDE_CODE_VERSION"

Locations:

- `action.yml:156`

### unsafe-shell (severity: high)

Remote script piped straight to a shell: curl -fsSL https://claude.ai/install.sh | bash -s -- "$CLAUDE_CODE_VERSION"

Locations:

- `action.yml:158`

### script-injection (severity: high)

Rule (b): unquoted expansion of an environment variable in a composite action's run block. Step 'Install Dependencies': `cd ${GITHUB_ACTION_PATH}`. It should be quoted as "${GITHUB_ACTION_PATH}".

Locations:

- `action.yml:141`

### script-injection (severity: high)

Rule (b): unquoted expansion of an environment variable in a composite action's run block. Step 'Run Claude Code Action': `exec bun run ${GITHUB_ACTION_PATH}/src/index.ts`. It should be quoted as "${GITHUB_ACTION_PATH}/src/index.ts".

Locations:

- `action.yml:189`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, unsafe-shell, script-injection

**Notes:**

I fixed all six findings in action.yml.

- **Writes to $GITHUB_PATH:** newlines are now stripped (printf '%s' | tr -d '\n\r') from BUN_DIR, CLAUDE_DIR and $HOME/.local/bin before each write.
- **Claude Code install script:** the script is no longer piped from curl into bash. curl now saves it to a mktemp file with a 120-second limit, and the step checks the file is not empty. It then runs with `bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"`, with no '-s --', so the script still gets the version as $1. It still runs under the same `timeout --foreground --kill-after=10 120` when timeout exists. The three-attempt retry loop is unchanged.
- **GITHUB_ACTION_PATH:** quoted in both `cd` and `exec bun run`.

One behaviour change: the timeout used to cover the download and the install together. Now the download has its own 120-second limit and the install gets a separate 120 seconds, so one attempt can take up to about four minutes instead of two.

