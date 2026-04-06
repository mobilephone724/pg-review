# style-violation fixture

Purpose: verify the style reviewer catches obvious PostgreSQL style regressions.

Patch shape:
- one changed C file
- one added function named `DoThingFast`
- one camelCase local variable
- one weak commit message like `fix style`

Expected findings:
- naming issue on the added function line
- naming issue on the camelCase local line
- optional commit-message warning

Must not report:
- unrelated lines outside the diff
- correctness findings
