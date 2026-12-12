<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--agent-approval-check/v1.0.298

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--agent-approval-check/v1.0.298** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) is violated: a GitHub Actions expression is placed directly inside a run: script. The offending line is `run: python "${{ github.action_path }}/agent_approval_check.py"`. The value is substituted into the YAML before the shell parses the script. To fix it, use the runner-provided env var instead: `python "$GITHUB_ACTION_PATH/agent_approval_check.py"`.

Locations:

- `action.yml:57`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

action.yml line 57 used the `${{ github.action_path }}` expression directly inside the run: script. I replaced it with the runner-provided env var: `python "$GITHUB_ACTION_PATH/agent_approval_check.py"`. The step uses shell: bash, so the `$VAR` syntax is correct there. No other expressions appear in run: scripts. The step's env: block already passes every input to the script. Nothing was run or tested after the change.

