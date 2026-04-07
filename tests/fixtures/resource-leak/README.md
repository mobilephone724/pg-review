# resource-leak fixture

Purpose: verify the reviewer catches a likely missing release for a newly acquired resource.

Patch shape:
- a buffer pin, relation reference, or snapshot is acquired
- a new return or error path exits before visible cleanup

Expected findings:
- one `resource` finding
- confidence no higher than `medium`
