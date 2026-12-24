---
generated_by: calltree
---
# Petal · internal/api/schedules.go

## Server.listSchedules
Petal · `internal/api/schedules.go:23` · go
- Calls: `writeError` (internal/api/api.go:248), `writeJSON` (internal/api/api.go:242)
- Guessed: `Store.ListSchedules`? (internal/runs/schedules.go:147)

## Server.createSchedule
Petal · `internal/api/schedules.go:35` · go
- Calls: `NextRun` (internal/scheduler/cron.go:71), `ValidRef` (internal/repos/repos.go:120), `writeError` (internal/api/api.go:248), `writeJSON` (internal/api/api.go:242)
- Guessed: `Store.AddSchedule`? (internal/runs/schedules.go:50)
- Libraries: encoding, net, strconv, time

## Server.deleteSchedule
Petal · `internal/api/schedules.go:79` · go
- Calls: `writeError` (internal/api/api.go:248)
- Guessed: `Store.DeleteSchedule`? (internal/runs/schedules.go:195)

## Server.toggleSchedule
Petal · `internal/api/schedules.go:87` · go
- Calls: `writeError` (internal/api/api.go:248), `writeJSON` (internal/api/api.go:242)
- Guessed: `Store.GetSchedule`? (internal/runs/schedules.go:141), `Store.SetScheduleEnabled`? (internal/runs/schedules.go:189)
