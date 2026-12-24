---
generated_by: calltree
---
# Petal · internal/api/metrics.go

## lbl
Petal · `internal/api/metrics.go:13` · go
- Called by: `Server.metrics` (internal/api/metrics.go:23)

## repoLabel
Petal · `internal/api/metrics.go:16` · go
- Called by: `Server.metrics` (internal/api/metrics.go:23)

## Server.metrics
Petal · `internal/api/metrics.go:23` · go
- Calls: `lbl`, `repoLabel`
- Guessed: `Janitor.LastSweep`? (internal/retention/retention.go:36), `Janitor.Pruned`? (internal/retention/retention.go:33), `Store.ScheduleCounts`? (internal/runs/stats.go:42), `Store.Size`? (internal/runs/retention.go:90), `Store.Stats`? (internal/runs/stats.go:17), `Store.StepStats`? (internal/runs/stats.go:59)
- Libraries: fmt, net
