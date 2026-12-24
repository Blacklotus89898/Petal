---
generated_by: calltree
---
# Petal · internal/scheduler/pool.go

## Pool.Cancel
Petal · `internal/scheduler/pool.go:41` · go

## NewPool
Petal · `internal/scheduler/pool.go:52` · go
- Called by: `main` (main.go:34)
- Tests: `TestFireDueCarriesRepo` (internal/scheduler/cron_test.go:92), `TestFireDueDisablesBadCron` (internal/scheduler/cron_test.go:70), `TestFireDueEnqueuesOncePerMinute` (internal/scheduler/cron_test.go:28)

## Pool.Start
Petal · `internal/scheduler/pool.go:61` · go
- Called by: `main`? (main.go:34)
- Calls: `Pool.worker`
- Guessed: `Store.Add`? (internal/runs/store.go:158)

## Pool.worker
Petal · `internal/scheduler/pool.go:73` · go
- Called by: `Pool.Start` (internal/scheduler/pool.go:61)
- Calls: `Pool.execute`, `sleep`
- Guessed: `Store.AppendEvent`? (internal/runs/store.go:320), `Store.ClaimNext`? (internal/runs/store.go:189), `Store.Finish`? (internal/runs/store.go:217)
- Ambiguous: `internal/executor/executor.go::Stub.Name`??, `internal/executor/steps.go::Steps.Name`??
- Libraries: context, encoding

## Pool.execute
Petal · `internal/scheduler/pool.go:114` · go
- Called by: `Pool.worker` (internal/scheduler/pool.go:73)
- Ambiguous: `internal/executor/executor.go::Stub.Execute`??, `internal/executor/steps.go::Steps.Execute`??
- Tests: `TestCancelRequestCancelsTheRunAndKeepsTheAuditTrail`?? (internal/executor/dag_test.go:223), `TestDAGConcurrencyCap`?? (internal/executor/dag_test.go:157), `TestDAGFailFastCancelsSiblingsAndSkipsDependents`?? (internal/executor/dag_test.go:172), `TestDAGRunsRootsConcurrentlyAndHonoursNeeds`?? (internal/executor/dag_test.go:130), `TestFileOrderIsSequential`?? (internal/executor/dag_test.go:117), `TestPlanEventRecordsTheGraph`?? (internal/executor/dag_test.go:241), `TestRunTimeout`?? (internal/executor/dag_test.go:215), `TestStepTimeoutFailsTheRun`?? (internal/executor/dag_test.go:203)
- Libraries: context

## sleep
Petal · `internal/scheduler/pool.go:138` · go
- Called by: `Pool.worker` (internal/scheduler/pool.go:73)
- Libraries: time
