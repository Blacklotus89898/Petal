---
generated_by: calltree
---
# Petal · internal/scheduler/cron.go

## Pool.RunCronLoop
Petal · `internal/scheduler/cron.go:19` · go
- Called by: `main`? (main.go:34)
- Calls: `Pool.fireDue`
- Libraries: time

## Pool.fireDue
Petal · `internal/scheduler/cron.go:32` · go
- Called by: `Pool.RunCronLoop` (internal/scheduler/cron.go:19)
- Calls: `NextRun`
- Guessed: `Store.Add`? (internal/runs/store.go:158), `Store.DueSchedules`? (internal/runs/schedules.go:165), `Store.MarkScheduleRan`? (internal/runs/schedules.go:183), `Store.SetScheduleEnabled`? (internal/runs/schedules.go:189)
- Tests: `TestFireDueCarriesRepo`? (internal/scheduler/cron_test.go:92), `TestFireDueDisablesBadCron`? (internal/scheduler/cron_test.go:70), `TestFireDueEnqueuesOncePerMinute`? (internal/scheduler/cron_test.go:28)
- Libraries: time

## NextRun
Petal · `internal/scheduler/cron.go:71` · go
- Called by: `Pool.fireDue` (internal/scheduler/cron.go:32), `Server.createSchedule` (internal/api/schedules.go:35), `syncDeclaredSchedules` (main.go:160)
- Tests: `TestNextRunValidAndInvalid` (internal/scheduler/cron_test.go:19)
- Libraries: github.com/robfig/cron

## validateCron
Petal · `internal/scheduler/cron.go:80` · go
- Libraries: github.com/robfig/cron
