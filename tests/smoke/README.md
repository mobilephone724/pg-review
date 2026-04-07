# Smoke tests

Run the prototype from the `pg-review` project root.

## Basic command

```bash
opencode run --command review-patch -- /absolute/path/to/fixture
```

## What to verify

- the command prints the raw diff
- findings are anchored to added lines only
- categories match the responsible reviewer
- confidence caps are respected:
  - style, memory, null, signal <= high
  - resource <= medium
  - concurrency <= medium
  - wal <= low
- uncertain concurrency and WAL findings use `needs-human-review`
- the clean fixture can complete with no findings

## Failure checklist

- invalid JSON from a subagent
- annotations on removed lines
- category mismatch
- high-confidence WAL finding
- crash when one subagent returns an empty array
