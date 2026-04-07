# concurrency fixture

Purpose: verify the reviewer flags a likely lock or shared-state problem and marks uncertainty honestly.

Patch shape:
- one function writes shared state without an obvious lock in the diff
- caller context is ambiguous

Expected findings:
- one `concurrency` finding
- `confidence` no higher than `medium`
- `needs_human_review` usually `true`
