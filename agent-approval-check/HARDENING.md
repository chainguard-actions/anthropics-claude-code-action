<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--agent-approval-check/v1.0.293

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--agent-approval-check/v1.0.293** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed directly inside a run: script. The offending line is `run: python "${{ github.action_path }}/agent_approval_check.py"`. The value is pasted into the script text before bash parses it. Fix: use the runner-provided env var instead, e.g. `run: python "$GITHUB_ACTION_PATH/agent_approval_check.py"`.

Locations:

- `action.yml:58`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, the step's run line `python "${{ github.action_path }}/agent_approval_check.py"` now reads `python "$GITHUB_ACTION_PATH/agent_approval_check.py"`. The runner sets that variable itself, and the step runs under bash, so the path is still quoted the same way and resolves to the same place. Nothing else in the file was changed.

