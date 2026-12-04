<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.295

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.295** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path': BUN_DIR is computed with dirname from the PATH_TO_BUN_EXECUTABLE env var (set from inputs.path_to_bun_executable) and written to $GITHUB_PATH with no newline strip (`echo "$BUN_DIR" >> "$GITHUB_PATH"`). A value containing a newline can add any directory to PATH. Fix: `safe=$(printf '%s' "$BUN_DIR" | tr -d '\n\r')` before the write.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code': CLAUDE_DIR is computed with dirname from the PATH_TO_CLAUDE_CODE_EXECUTABLE env var (set from inputs.path_to_claude_code_executable) and written to $GITHUB_PATH with no newline strip (`echo "$CLAUDE_DIR" >> "$GITHUB_PATH"`). Line 169 also writes `"$HOME/.local/bin"`, and HOME is inherited from the process environment. Fix: apply `printf '%s' ... | tr -d '\n\r'` before each write.

Locations:

- `action.yml:174`
- `action.yml:169`

### script-injection (severity: high)

Rule (b), unquoted env-var expansion in step 'Install Dependencies': `cd ${GITHUB_ACTION_PATH}`. Quote it: `cd "${GITHUB_ACTION_PATH}"`.

Locations:

- `action.yml:141`

### script-injection (severity: high)

Rule (b), unquoted env-var expansion in step 'Run Claude Code Action': `exec bun run ${GITHUB_ACTION_PATH}/src/index.ts`. Quote it: `"${GITHUB_ACTION_PATH}/src/index.ts"`.

Locations:

- `action.yml:189`

### unsafe-shell (severity: high)

Remote script piped straight to a shell: `timeout ... bash -c "curl -fsSL https://claude.ai/install.sh | bash -s -- $CLAUDE_CODE_VERSION"`. Download the installer to a file, check it, then run it.

Locations:

- `action.yml:156`

### unsafe-shell (severity: high)

Remote script piped straight to a shell: `curl -fsSL https://claude.ai/install.sh | bash -s -- "$CLAUDE_CODE_VERSION"`. Download the installer to a file, check it, then run it.

Locations:

- `action.yml:158`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, unsafe-shell

**Notes:**

All fixes are in action.yml. Every value written to $GITHUB_PATH now has newlines stripped first (printf '%s' ... | tr -d '\n\r'). That covers BUN_DIR, CLAUDE_DIR and $HOME/.local/bin. The ${GITHUB_ACTION_PATH} uses in the 'cd' and 'exec bun run' lines are now double-quoted. The Claude Code installer is no longer piped into bash. Each try downloads it to a mktemp file and checks the file is non-empty and starts with a '#!' line. It then runs it with 'bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"', dropping the '-s --' so the version arrives as $1. The 120s timeout (--foreground --kill-after=10) and the 3-try retry loop are unchanged. The timeout now covers only running the installer, so I added a 60s limit (--max-time 60) to the download. I haven't run the changed action.

