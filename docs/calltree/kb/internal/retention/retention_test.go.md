---
generated_by: calltree
---
# Petal · internal/retention/retention_test.go

## TestSweepPrunesRunsAndLogsIncludingOrphans
Petal · `internal/retention/retention_test.go:15` · go
- Calls: `Open` (internal/runs/store.go:90)
- Guessed: `Janitor.LastSweep`? (internal/retention/retention.go:36), `Janitor.Pruned`? (internal/retention/retention.go:33), `Janitor.Sweep`? (internal/retention/retention.go:67), `Store.Add`? (internal/runs/store.go:158), `Store.ClaimNext`? (internal/runs/store.go:189), `Store.Finish`? (internal/runs/store.go:217)
- Libraries: context, log, os, path, time

## TestDisabledWhenMaxAgeZero
Petal · `internal/retention/retention_test.go:69` · go
- Guessed: `Janitor.LastSweep`? (internal/retention/retention.go:36), `Janitor.Sweep`? (internal/retention/retention.go:67)
- Libraries: context
