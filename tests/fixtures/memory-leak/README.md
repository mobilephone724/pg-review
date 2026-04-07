# memory-leak fixture

Purpose: verify the memory reviewer catches a likely leak or bad allocation lifetime.

Patch shape:
- one function adds `palloc(size)`
- the function can hit `elog(ERROR)` after allocation
- no visible cleanup in the new path

Expected findings:
- one memory finding on the `palloc` line or the new error-path line

Allowed confidence:
- `high` if the leak is local and obvious
- `medium` or `needs-human-review` if cleanup may happen indirectly
