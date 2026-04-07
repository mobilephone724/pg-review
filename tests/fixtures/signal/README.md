# signal fixture

Purpose: verify the reviewer catches a direct async-signal-safety rule violation.

Patch shape:
- a signal handler now calls a clearly unsafe helper such as allocation or logging

Expected findings:
- one `signal` finding with `high` confidence
