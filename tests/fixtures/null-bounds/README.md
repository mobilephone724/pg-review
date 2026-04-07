# null-bounds fixture

Purpose: verify the reviewer catches a local unchecked pointer or obvious bounds issue.

Patch shape:
- one new helper calls a function that may return `NULL`
- the next added line dereferences the result without a check

Expected findings:
- one `null` category finding on the dereference line or the missing-check site
