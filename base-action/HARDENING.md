<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.298

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.298** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes a value derived from inputs.path_to_bun_executable (via env PATH_TO_BUN_EXECUTABLE -> BUN_DIR=$(dirname ...)) to $GITHUB_PATH without the sanitization step: `echo "$BUN_DIR" >> "$GITHUB_PATH"`. A newline in the input would add extra PATH entries. Apply `printf '%s' "$BUN_DIR" | tr -d '\n\r'` before the write.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code' writes a value derived from inputs.path_to_claude_code_executable (via env PATH_TO_CLAUDE_CODE_EXECUTABLE -> CLAUDE_DIR=$(dirname ...)) to $GITHUB_PATH without sanitization: `echo "$CLAUDE_DIR" >> "$GITHUB_PATH"`. Apply `printf '%s' "$CLAUDE_DIR" | tr -d '\n\r'` before the write.

Locations:

- `action.yml:174`

### unsafe-shell (severity: high)

Remote script piped directly to a shell inside a timeout wrapper: `timeout --foreground --kill-after=10 120 bash -c "curl -fsSL https://claude.ai/install.sh | bash -s -- $CLAUDE_CODE_VERSION"`. Download the installer to a file (and ideally verify a checksum) and then run it separately.

Locations:

- `action.yml:156`

### unsafe-shell (severity: high)

Remote script piped directly to a shell: `curl -fsSL https://claude.ai/install.sh | bash -s -- "$CLAUDE_CODE_VERSION"`. Download it to a file first and run it as a separate step.

Locations:

- `action.yml:158`

### script-injection (severity: high)

Rule (b): an inherited env var in the composite step 'Install Dependencies' is expanded without quotes: `cd ${GITHUB_ACTION_PATH}`. Quote it as `cd "${GITHUB_ACTION_PATH}"`.

Locations:

- `action.yml:141`

### script-injection (severity: high)

Rule (b): an inherited env var in the composite step 'Run Claude Code Action' is expanded without quotes: `exec bun run ${GITHUB_ACTION_PATH}/src/index.ts`. Quote it as `exec bun run "${GITHUB_ACTION_PATH}/src/index.ts"`.

Locations:

- `action.yml:189`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, unsafe-shell, script-injection

**Notes:**

I fixed all six findings in hardened/action/action.yml. Nothing was run or tested.

- **github-env-injection (2):** In both steps, the folder path (BUN_DIR and CLAUDE_DIR) now has newline and carriage-return characters removed (`printf '%s' | tr -d '\n\r'`) before it is written to $GITHUB_PATH.
- **unsafe-shell (2):** The installer is no longer piped into bash. Each try now downloads https://claude.ai/install.sh to a temporary file with `curl --max-time 120`, checks the file is not empty, and runs `bash "$INSTALL_SCRIPT" "$CLAUDE_CODE_VERSION"`. I dropped the `-s --` from the pipe version, so the script still gets the version as its first argument. The 120s `timeout --foreground --kill-after=10` wrapper and the 3-try retry loop are kept. One difference from upstream: the download now has its own 120-second limit, so a single try can take a little longer overall.
- **No checksum check:** The finding suggested checking a checksum, but there is no published hash to compare against, so the downloaded installer is not verified.
- **script-injection (2):** `GITHUB_ACTION_PATH` is now in double quotes in `cd` and in `exec bun run .../src/index.ts`.

