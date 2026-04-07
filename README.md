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

## Validation notes

- The prototype was smoke-tested on 2026-04-07 against eight disposable two-commit fixture repos outside `pg-review`, each run from the fixture repo with a symlinked `.opencode` pointing at this project's command and agents.
- `style-violation`: the command produced two inline `style` warnings at `high` confidence for `DoThingFast` and `fastValue`, but the run ended with `Error: Tool execution aborted` after printing the annotated diff instead of exiting cleanly.
- `memory-leak`: the command completed and reported the expected `memory` category at `medium` confidence, but it also added a `null` `high` finding about validating `size` before `palloc()` and multiple `style` warnings for dead code and a vague commit message.
- `null-bounds`: the command completed and reported one `null` finding at `high` confidence on the unchecked dereference with no extra correctness noise.
- `concurrency`: the command completed and reported one `concurrency` finding at `medium` confidence with `needs-human-review`, which matches the intended confidence cap, but it also added `style` warnings for an unused helper, explicit zero-pointer style, and the vague commit message.
- `wal-crash`: the command completed and reported one `wal` finding at `low` confidence with `needs-human-review`, so the WAL confidence cap held, but the same patch also attracted extra `concurrency` and dead-code/style noise.
- `signal`: the command completed and found the unsafe signal-handler call at `high` confidence, but the inline annotation was labeled `[correctness]` instead of `[signal]`.
- `resource-leak`: the command completed, but the early-return buffer leak was emitted as `[memory][high]` instead of a `resource` finding at `medium` or lower, so this fixture exposed a repeatable category/confidence mismatch in the merged output.
- `clean`: the command completed successfully with `0 findings`; this fixture stayed quiet in the observed run.
- Confidence caps were respected for the fixtures that surfaced the intended categories directly: `null` stayed at `high`, `concurrency` stayed at `medium`, and `wal` stayed at `low`. The main validation issues were one runtime abort and a few category-labeling or extra-noise cases rather than cap violations on the intended reviewer outputs.
- The merge step remains prompt-driven, and the observed output shows that cross-reviewer deduplication can still leave dead-code or vague-commit-message noise on focused correctness fixtures.
