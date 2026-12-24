---
generated_by: calltree
---
# Petal · internal/executor/executor.go

## Stub.Name
Petal · `internal/executor/executor.go:33` · go
- Called by: `Janitor.removeOrphanLogs`?? (internal/retention/retention.go:105), `List`?? (internal/pipeline/pipeline.go:433), `Pool.worker`?? (internal/scheduler/pool.go:73), `main`?? (main.go:34)

## Stub.Execute
Petal · `internal/executor/executor.go:36` · go
- Called by: `Pool.execute`?? (internal/scheduler/pool.go:114)
- Calls: `runOutcome` (internal/executor/dag.go:40)
- Tests: `TestExecuteRepoRunWithoutDocker`?? (internal/executor/checkout_test.go:16), `TestExecuteWithoutDocker`?? (internal/executor/steps_test.go:54), `dagHarness.execute`?? (internal/executor/dag_test.go:84), `secretsHarness.run`?? (internal/executor/secrets_test.go:91)
- Libraries: encoding, time
