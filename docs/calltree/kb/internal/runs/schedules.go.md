---
generated_by: calltree
---
# Petal · internal/runs/schedules.go

## Store.CreateSchedule
Petal · `internal/runs/schedules.go:39` · go
- Calls: `Store.AddSchedule`
- Tests: `TestFireDueDisablesBadCron`? (internal/scheduler/cron_test.go:70), `TestFireDueEnqueuesOncePerMinute`? (internal/scheduler/cron_test.go:28), `TestSyncDeclaredSchedules`? (internal/runs/declared_test.go:8)

## Store.AddSchedule
Petal · `internal/runs/schedules.go:50` · go
- Called by: `Server.createSchedule`? (internal/api/schedules.go:35), `Store.CreateSchedule` (internal/runs/schedules.go:39)
- Calls: `Store.GetSchedule`
- Tests: `TestFireDueCarriesRepo`? (internal/scheduler/cron_test.go:92)
- Libraries: crypto, encoding

## Store.SyncDeclaredSchedules
Petal · `internal/runs/schedules.go:83` · go
- Called by: `syncDeclaredSchedules`? (main.go:160)
- Tests: `TestSyncDeclaredSchedules`? (internal/runs/declared_test.go:8)

## Store.GetSchedule
Petal · `internal/runs/schedules.go:141` · go
- Called by: `Server.toggleSchedule`? (internal/api/schedules.go:87), `Store.AddSchedule` (internal/runs/schedules.go:50)
- Calls: `scanSchedule`
- Tests: `TestSyncDeclaredSchedules`? (internal/runs/declared_test.go:8)

## Store.ListSchedules
Petal · `internal/runs/schedules.go:147` · go
- Called by: `Server.listSchedules`? (internal/api/schedules.go:23)
- Calls: `scanSchedule`
- Tests: `TestFireDueDisablesBadCron`? (internal/scheduler/cron_test.go:70), `TestFireDueEnqueuesOncePerMinute`? (internal/scheduler/cron_test.go:28)

## Store.DueSchedules
Petal · `internal/runs/schedules.go:165` · go
- Called by: `Pool.fireDue`? (internal/scheduler/cron.go:32)
- Calls: `nowRFCFrom`, `scanSchedule`

## Store.MarkScheduleRan
Petal · `internal/runs/schedules.go:183` · go
- Called by: `Pool.fireDue`? (internal/scheduler/cron.go:32)
- Calls: `nowRFCFrom`

## Store.SetScheduleEnabled
Petal · `internal/runs/schedules.go:189` · go
- Called by: `Pool.fireDue`? (internal/scheduler/cron.go:32), `Server.toggleSchedule`? (internal/api/schedules.go:87)
- Tests: `TestSyncDeclaredSchedules`? (internal/runs/declared_test.go:8)

## Store.DeleteSchedule
Petal · `internal/runs/schedules.go:195` · go
- Called by: `Server.deleteSchedule`? (internal/api/schedules.go:79)

## scanSchedule
Petal · `internal/runs/schedules.go:202` · go
- Called by: `Store.DueSchedules` (internal/runs/schedules.go:165), `Store.GetSchedule` (internal/runs/schedules.go:141), `Store.ListSchedules` (internal/runs/schedules.go:147)

## nowRFCFrom
Petal · `internal/runs/schedules.go:212` · go
- Called by: `Store.DueSchedules` (internal/runs/schedules.go:165), `Store.MarkScheduleRan` (internal/runs/schedules.go:183)
