---
generated_by: calltree
---
# Petal · internal/runs/retention_test.go

## TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns
Petal · `internal/runs/retention_test.go:10` · go
- Calls: `Open` (internal/runs/store.go:90)
- Guessed: `Store.Add`? (internal/runs/store.go:158), `Store.AppendEvent`? (internal/runs/store.go:320), `Store.Compact`? (internal/runs/retention.go:75), `Store.Exists`? (internal/runs/retention.go:66), `Store.PruneFinished`? (internal/runs/retention.go:15), `Store.Size`? (internal/runs/retention.go:90)
- Libraries: context, path, time
