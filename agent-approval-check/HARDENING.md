<!-- markdownlint-disable -->

# Hardening Report: anthropics--claude-code-action--agent-approval-check/v1.0.296

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **anthropics--claude-code-action--agent-approval-check/v1.0.296** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), an expression placed directly in a run: block. The step runs `python "${{ github.action_path }}/agent_approval_check.py"`. GitHub inserts the value into the script text before the shell reads it, and every ${{ }} inside run: counts as a finding under this rule. Fix: use the runner's $GITHUB_ACTION_PATH variable instead, written as `python "$GITHUB_ACTION_PATH/agent_approval_check.py"`, or pass the value in through env: and quote it.

Locations:

- `action.yml:57`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Replaced ${{ github.action_path }} in the run: step with the runner-provided $GITHUB_ACTION_PATH (quoted, bash shell).

