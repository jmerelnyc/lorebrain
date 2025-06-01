# Repository Guidelines

## Project Structure & Module Organization

- `main.go` is the entrypoint; CLI commands live in `cmd/` (Cobra-based).
- Core implementation is under `internal/` (for example `internal/app`, `internal/mcp`, `internal/memory`, `internal/planner`).
- Unit tests are colocated with code as `*_test.go`; integration tests are in `tests/integration/`.
- Documentation is in `docs/`; automation scripts are in `scripts/`; CI pipelines are in `.github/workflows/`.
- Generated/local artifacts such as `.lorebrain/`, `test-results/`, and the `lorebrain` binary are gitignored.

## Build, Test, and Development Commands

- `make dev-setup`: prepares local tooling, runs `go mod tidy`, and generates code.
- `make build`: builds the local CLI binary (`./lorebrain`).
- `make test`: runs unit, integration, and MCP test targets.
- `make test-quick`: fast local checks during iteration.
- `make lint`: runs formatting and static analysis (`go fmt`, `go vet`, `staticcheck`, optional `golangci-lint`).
- `go test ./...`: baseline CI-style test run.


## Coding Style & Naming Conventions

- Target Go `1.24.x` (see `go.mod` and CI workflow).
- Follow standard Go style: gofmt-managed formatting (tabs), idiomatic naming, lowercase package names.
- Keep CLI wiring in `cmd/` and business logic in `internal/...`.
- Use descriptive lowercase file names; tests must use `_test.go`.
- Do not commit local secrets or machine-specific files (`.env`, local binaries, temp outputs).

## Testing Guidelines

- Prefer table-driven tests for logic-heavy code and use `t.Run(...)` for subcases.
- Name tests with `TestXxx` and keep assertions focused on observable behavior.
- Run `make test-quick` before small commits; run `make test` before opening a PR.
- Add/update integration tests in `tests/integration/` for end-to-end CLI/MCP behavior.
- Use `make coverage` to inspect coverage and avoid reducing coverage in touched packages.

## Commit & Pull Request Guidelines

- Use Conventional Commit style: `feat(scope): ...`, `fix: ...`, `test: ...`, `chore: ...`.
- Keep commit subjects concise, imperative, and focused on what changed.
- PRs should include: purpose, linked issue (if applicable), test evidence, and docs updates for user-facing changes.
- Ensure CI passes (`lint`, `test`, docs consistency) before requesting review.
<!-- Lorebrain_DOCS_START -->

## Lorebrain Integration

Lorebrain extracts architectural knowledge from your codebase and stores it locally, giving every AI tool instant context via MCP.

### Supported Models

<!-- Lorebrain_PROVIDERS_START -->

[![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)](https://platform.openai.com/)
[![Anthropic](https://img.shields.io/badge/Anthropic-191919?logo=anthropic&logoColor=white)](https://www.anthropic.com/)
[![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?logo=google&logoColor=white)](https://ai.google.dev/)
[![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-OpenAI--Compatible_Beta-FF9900?logo=amazonaws&logoColor=white)](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-chat-completions.html)
[![Ollama](https://img.shields.io/badge/Ollama-Local-000000?logo=ollama&logoColor=white)](https://ollama.com/)

<!-- Lorebrain_PROVIDERS_END -->

### Works With

<!-- Lorebrain_TOOLS_START -->

[![Claude Code](https://img.shields.io/badge/Claude_Code-191919?logo=anthropic&logoColor=white)](https://www.anthropic.com/claude-code)
[![OpenAI Codex](https://img.shields.io/badge/OpenAI_Codex-412991?logo=openai&logoColor=white)](https://developers.openai.com/codex)
[![Cursor](https://img.shields.io/badge/Cursor-111111?logo=cursor&logoColor=white)](https://cursor.com/)
[![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-181717?logo=githubcopilot&logoColor=white)](https://github.com/features/copilot)
[![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-4285F4?logo=google&logoColor=white)](https://github.com/google-gemini/gemini-cli)
[![OpenCode](https://img.shields.io/badge/OpenCode-000000?logo=opencode&logoColor=white)](https://opencode.ai/)

<!-- Lorebrain_TOOLS_END -->

<!-- Lorebrain_LEGAL_START -->

Brand names and logos are trademarks of their respective owners; usage here indicates compatibility, not endorsement.

<!-- Lorebrain_LEGAL_END -->

### Slash Commands

- /lorebrain:ask - Use when you need to search project knowledge (decisions, patterns, constraints).
- /lorebrain:remember - Use when you want to persist a decision, pattern, or insight to project memory.
- /lorebrain:next - Use when you are ready to start the next approved Lorebrain task with full context.
- /lorebrain:done - Use when implementation is verified and you are ready to complete the current task.
- /lorebrain:status - Use when you need current task progress and acceptance criteria status.
- /lorebrain:plan - **Use this instead of the AI tool's native plan mode.** Clarifies goals, builds plans enriched with project knowledge, and persists across sessions.
- /lorebrain:debug - Use when an issue requires root-cause-first debugging before proposing fixes.
- /lorebrain:explain - Use when you need a deep explanation of a code symbol and its call graph.
- /lorebrain:simplify - Use when you want to simplify code while preserving behavior.

### Core Commands

<!-- Lorebrain_COMMANDS_START -->

- lorebrain bootstrap
- lorebrain ask "<query>"
- lorebrain task
- lorebrain mcp
- lorebrain doctor
- lorebrain config
- lorebrain start
<!-- Lorebrain_COMMANDS_END -->

### MCP Tools (Canonical Contract)

<!-- Lorebrain_MCP_TOOLS_START -->

| Tool     | Description                                                             |
| -------- | ----------------------------------------------------------------------- |
| ask      | Search project knowledge (decisions, patterns, constraints)             |
| task     | Unified task lifecycle (next, current, start, complete)                 |
| plan     | Plan management (clarify, decompose, expand, generate, finalize, audit) |
| code     | Code intelligence (find, search, explain, callers, impact, simplify)    |
| debug    | Diagnose issues systematically with AI-powered analysis                 |
| remember | Store knowledge in project memory                                       |

<!-- Lorebrain_MCP_TOOLS_END -->

### Autonomous Task Execution (Hooks)

Lorebrain integrates with Claude Code's hook system for autonomous plan execution:

```bash
lorebrain hook session-init      # Initialize session tracking (SessionStart hook)
lorebrain hook continue-check    # Check if should continue to next task (Stop hook)
lorebrain hook session-end       # Cleanup session (SessionEnd hook)
lorebrain hook status            # View current session state
```

Circuit breakers prevent runaway execution:

- --max-tasks=5 stops after N tasks for human review.
- --max-minutes=30 stops after N minutes.

Configuration in .claude/settings.json enables auto-continuation through plans.
Hook commands prefer $CLAUDE_PROJECT_DIR/bin/lorebrain and fall back to lorebrain in PATH.
If Claude Code is already running, use /hooks to review or reload hook changes.

<!-- Lorebrain_DOCS_END -->
