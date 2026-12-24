---
generated_by: calltree
---
# Petal · internal/scheduler/cron_test.go

## discardLogger
Petal · `internal/scheduler/cron_test.go:15` · go
- Tests: `TestFireDueCarriesRepo` (internal/scheduler/cron_test.go:92), `TestFireDueDisablesBadCron` (internal/scheduler/cron_test.go:70), `TestFireDueEnqueuesOncePerMinute` (internal/scheduler/cron_test.go:28)
- Libraries: log

## TestNextRunValidAndInvalid
Petal · `internal/scheduler/cron_test.go:19` · go
- Calls: `NextRun` (internal/scheduler/cron.go:71)
- Libraries: time

## TestFireDueEnqueuesOncePerMinute
Petal · `internal/scheduler/cron_test.go:28` · go
- Calls: `NewPool` (internal/scheduler/pool.go:52), `Open` (internal/runs/store.go:90), `discardLogger`
- Guessed: `Pool.fireDue`? (internal/scheduler/cron.go:32), `Store.CreateSchedule`? (internal/runs/schedules.go:39), `Store.ListSchedules`? (internal/runs/schedules.go:147)
- Ambiguous: `internal/repos/repos.go::Allowlist.List`??, `internal/runs/store.go::Store.List`??
- Libraries: context, path, time

## TestFireDueDisablesBadCron
Petal · `internal/scheduler/cron_test.go:70` · go
- Calls: `NewPool` (internal/scheduler/pool.go:52), `Open` (internal/runs/store.go:90), `discardLogger`
- Guessed: `Pool.fireDue`? (internal/scheduler/cron.go:32), `Store.CreateSchedule`? (internal/runs/schedules.go:39), `Store.ListSchedules`? (internal/runs/schedules.go:147)
- Libraries: context, path

## TestFireDueCarriesRepo
Petal · `internal/scheduler/cron_test.go:92` · go
- Calls: `NewPool` (internal/scheduler/pool.go:52), `Open` (internal/runs/store.go:90), `discardLogger`
- Guessed: `Pool.fireDue`? (internal/scheduler/cron.go:32), `Store.AddSchedule`? (internal/runs/schedules.go:50), `Store.ListFiltered`? (internal/runs/store.go:257)
- Libraries: context, path
