---
generated_by: calltree
---
# Petal · internal/retention/retention.go

## Janitor.Pruned
Petal · `internal/retention/retention.go:33` · go
- Called by: `Server.metrics`? (internal/api/metrics.go:23)
- Tests: `TestSweepPrunesRunsAndLogsIncludingOrphans`? (internal/retention/retention_test.go:15)

## Janitor.LastSweep
Petal · `internal/retention/retention.go:36` · go
- Called by: `Server.metrics`? (internal/api/metrics.go:23)
- Tests: `TestDisabledWhenMaxAgeZero`? (internal/retention/retention_test.go:69), `TestSweepPrunesRunsAndLogsIncludingOrphans`? (internal/retention/retention_test.go:15)
- Libraries: time

## Janitor.now
Petal · `internal/retention/retention.go:43` · go
- Called by: `Janitor.Sweep` (internal/retention/retention.go:67)
- Libraries: time

## Janitor.Run
Petal · `internal/retention/retention.go:51` · go
- Called by: `main`? (main.go:34)
- Calls: `Janitor.Sweep`
- Tests: `TestBuildGraph`? (internal/runs/graph_test.go:27), `TestPlanEventRecordsTheGraph`? (internal/executor/dag_test.go:241)
- Libraries: time

## Janitor.Sweep
Petal · `internal/retention/retention.go:67` · go
- Called by: `Janitor.Run` (internal/retention/retention.go:51)
- Calls: `Janitor.now`, `Janitor.removeLogs`, `Janitor.removeOrphanLogs`
- Guessed: `Store.Add`? (internal/runs/store.go:158), `Store.Compact`? (internal/runs/retention.go:75), `Store.PruneFinished`? (internal/runs/retention.go:15)
- Tests: `TestDisabledWhenMaxAgeZero`? (internal/retention/retention_test.go:69), `TestSweepPrunesRunsAndLogsIncludingOrphans`? (internal/retention/retention_test.go:15)

## Janitor.removeLogs
Petal · `internal/retention/retention.go:92` · go
- Called by: `Janitor.Sweep` (internal/retention/retention.go:67)
- Calls: `validRunDir`
- Libraries: os, path

## Janitor.removeOrphanLogs
Petal · `internal/retention/retention.go:105` · go
- Called by: `Janitor.Sweep` (internal/retention/retention.go:67)
- Calls: `validRunDir`
- Guessed: `Store.Exists`? (internal/runs/retention.go:66)
- Ambiguous: `internal/executor/executor.go::Stub.Name`??, `internal/executor/steps.go::Steps.Name`??
- Libraries: os, path

## validRunDir
Petal · `internal/retention/retention.go:133` · go
- Called by: `Janitor.removeLogs` (internal/retention/retention.go:92), `Janitor.removeOrphanLogs` (internal/retention/retention.go:105)
