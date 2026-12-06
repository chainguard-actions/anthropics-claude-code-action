<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--base-action/v1.0.296

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--base-action/v1.0.296** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Setup Custom Bun Path' writes a value taken from inputs.path_to_bun_executable to $GITHUB_PATH without stripping newlines first: BUN_DIR=$(dirname "$PATH_TO_BUN_EXECUTABLE"); echo "$BUN_DIR" >> "$GITHUB_PATH". dirname keeps embedded newlines, so a crafted input can add more PATH entries. Fix: safe=$(printf '%s' "$BUN_DIR" | tr -d '\n\r') before the write.

Locations:

- `action.yml:136`

### github-env-injection (severity: high)

Step 'Install Claude Code' writes a value taken from inputs.path_to_claude_code_executable to $GITHUB_PATH without stripping newlines first: CLAUDE_DIR=$(dirname "$PATH_TO_CLAUDE_CODE_EXECUTABLE"); echo "$CLAUDE_DIR" >> "$GITHUB_PATH". Fix: apply printf '%s' ... | tr -d '\n\r' before the write.

Locations:

- `action.yml:174`

### unsafe-shell (severity: high)

Remote script piped straight into a shell: timeout ... bash -c "curl -fsSL https://claude.ai/install.sh | bash -s -- $CLAUDE_CODE_VERSION". Download the script to a file, verify it, then run it.

Locations:

- `action.yml:156`

### unsafe-shell (severity: high)

Remote script piped straight into a shell: curl -fsSL https://claude.ai/install.sh | bash -s -- "$CLAUDE_CODE_VERSION". Download the script to a file, verify it, then run it.

Locations:

- `action.yml:158`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, unsafe-shell

**Notes:**

I fixed both findings in action.yml.

- **`github-env-injection`:** The 'Setup Custom Bun Path' and 'Install Claude Code' steps now remove newline and carriage-return characters (`printf '%s' | tr -d '\n\r'`) from the dirname result before writing it to `$GITHUB_PATH`.
- **`unsafe-shell`:** Both places that ran curl piped into bash now save `install.sh` to a mktemp file first. The step stops if the download fails or the file is empty; otherwise it runs `bash "$file" "$CLAUDE_CODE_VERSION"`. I dropped the `-s --`, so the installer gets the version as `$1`. In the timeout branch the download and install both run inside `timeout`'s `bash -c` and the version is passed as an argument, not pasted into the command text. The temp file is deleted after each attempt, and the retry and break logic works as before.

Nothing has been run to test these changes.

