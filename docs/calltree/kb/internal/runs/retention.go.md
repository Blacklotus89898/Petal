---
generated_by: calltree
---
# Petal · internal/runs/retention.go

## Store.PruneFinished
Petal · `internal/runs/retention.go:15` · go
- Called by: `Janitor.Sweep`? (internal/retention/retention.go:67)
- Tests: `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns`? (internal/runs/retention_test.go:10)

## Store.Exists
Petal · `internal/runs/retention.go:66` · go
- Called by: `Janitor.removeOrphanLogs`? (internal/retention/retention.go:105)
- Tests: `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns`? (internal/runs/retention_test.go:10)

## Store.Compact
Petal · `internal/runs/retention.go:75` · go
- Called by: `Janitor.Sweep`? (internal/retention/retention.go:67)
- Tests: `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns`? (internal/runs/retention_test.go:10)

## Store.Size
Petal · `internal/runs/retention.go:90` · go
- Called by: `Server.metrics`? (internal/api/metrics.go:23)
- Tests: `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns`? (internal/runs/retention_test.go:10)
