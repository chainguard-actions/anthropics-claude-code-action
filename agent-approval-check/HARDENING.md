<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--agent-approval-check/v1.0.294

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--agent-approval-check/v1.0.294** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), direct expression interpolation: the run: block puts a GitHub Actions expression straight into the shell command: `run: python "${{ github.action_path }}/agent_approval_check.py"`. The value is substituted into the script text before the shell parses it. To fix it, use the runner-provided env var instead: `python "$GITHUB_ACTION_PATH/agent_approval_check.py"`.

Locations:

- `action.yml:57`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, the step at line 57 now runs `python "$GITHUB_ACTION_PATH/agent_approval_check.py"` in place of `python "${{ github.action_path }}/agent_approval_check.py"`. The runner sets that variable itself, and the step runs under bash, so the quoted reference points to the same file. Nothing else was changed. I haven't run the action or a new analysis pass to confirm the finding is gone.

