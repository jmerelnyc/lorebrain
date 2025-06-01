# Lorebrain Workflow Pack (Codex, Claude, OpenCode)

Workflow Pack defines a consistent activation path for assistants without platform rewrites.

## Goal

Get users to one visible success loop in under 15 minutes:
1. Clarify and approve a plan.
2. Start one scoped task with context.
3. Complete with verification evidence.

## Distribution Defaults

- Install slash commands via bootstrap for all supported assistants.
- Install session hooks/plugins where supported (`lorebrain hook session-init`, `continue-check`, `session-end`).
- Keep MCP setup canonical (`lorebrain mcp install <assistant>`).

## First-Run Activation Path

1. `lorebrain bootstrap`
2. `/lorebrain:plan`
3. `/lorebrain:next`
4. Implement scoped change
5. `/lorebrain:done`

Expected first-run success signal:
- One completed task with explicit verification evidence.

## Platform Notes

- Codex/Claude: command files + hooks from Lorebrain bootstrap.
- OpenCode: command files + `.opencode/plugins/lorebrain-hooks.js`.
- Copilot/Cursor/Gemini: command generation + local MCP config path.

## Reliability Requirements

- Prompt contracts in core commands are hard gates.
- Trigger-focused command descriptions (`Use when ...`) are required.
- Cross-assistant command description parity must remain true.

