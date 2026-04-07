# wal-crash fixture

Purpose: verify the reviewer raises low-confidence crash-safety questions without pretending to prove correctness.

Patch shape:
- one new storage modification path
- no nearby WAL call in the diff

Expected findings:
- one `wal` finding
- `confidence` is `low`
- `needs_human_review` is `true`
