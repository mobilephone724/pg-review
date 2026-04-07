# pg-review

Prototype PostgreSQL patch reviewer built on OpenCode.

## Scope

- Reviews exactly one commit: `HEAD` vs `HEAD~1`
- Focuses on code style and best-effort correctness
- Outputs inline diff annotations plus a summary
- Flags hard correctness cases as `needs-human-review`

## Layout

- `.opencode/command/review-patch.md` - orchestrator command
- `.opencode/agent/*.md` - reviewer subagents
- `tests/fixtures/` - manual fixture repos with known patches
- `tests/smoke/README.md` - smoke-test procedure

## Requirements

- `opencode` installed and configured with a working model
- `git` available on PATH
- A local PostgreSQL repo or a fixture repo with one patch at `HEAD`

## Run

```bash
opencode run --command review-patch -- /absolute/path/to/postgres-repo
```

## Current limits

- Prototype only: merge and deduplication are prompt-driven, not deterministic code
- No support for multi-commit reviews
- No CI or PR integration

## First milestone

At this stage only the `style` reviewer is fully implemented.

Run it end-to-end through the orchestrator:

```bash
opencode run --command review-patch -- /absolute/path/to/fixture-or-postgres-repo
```

Expected behavior:
- style findings may appear inline
- unimplemented reviewers should return empty arrays
- the command should still produce a merged review output

## Fixture model

Each fixture should be a tiny git repository with at least two commits:

1. base commit with a small PostgreSQL-like C file
2. patch commit introducing exactly one review target

The review command always compares `HEAD~1` to `HEAD`.

Recommended fixture domains:
- style-violation
- memory-leak
- null-bounds
- concurrency
- wal-crash
- signal
- resource-leak
- clean
