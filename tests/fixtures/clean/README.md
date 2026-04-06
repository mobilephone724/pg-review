# clean fixture

Purpose: verify reviewers can return no findings for a small clean patch.

Patch shape:
- one changed file
- one small helper with PostgreSQL-style naming
- clear commit message
- no obvious correctness issues

Expected findings:
- empty array from the style reviewer
- later correctness reviewers should also stay quiet
