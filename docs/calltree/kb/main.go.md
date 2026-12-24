---
generated_by: calltree
---
# Petal · main.go

## main
Petal · `main.go:34` · go
- Calls: `LoadConfig` (internal/repos/repos.go:138), `NewPool` (internal/scheduler/pool.go:52), `NewSteps` (internal/executor/steps.go:70), `New` (internal/notify/notify.go:35), `NotifiesSuccess` (internal/repos/repos.go:35), `Open` (internal/runs/store.go:90), `Register` (internal/api/api.go:69), `spaHandler`, `syncDeclaredSchedules`
- Guessed: `Janitor.Run`? (internal/retention/retention.go:51), `Notifier.RunFinished`? (internal/notify/notify.go:48), `Pool.RunCronLoop`? (internal/scheduler/cron.go:19), `Pool.Start`? (internal/scheduler/pool.go:61), `Steps.ConfigureSecrets`? (internal/executor/secrets.go:22), `Store.FailOrphaned`? (internal/runs/store.go:370)
- Ambiguous: `internal/executor/executor.go::Stub.Name`??, `internal/executor/steps.go::Steps.Name`??
- Libraries: context, flag, log, net, os, path

## syncDeclaredSchedules
Petal · `main.go:160` · go
- Called by: `main` (main.go:34)
- Calls: `NextRun` (internal/scheduler/cron.go:71)
- Guessed: `Store.SyncDeclaredSchedules`? (internal/runs/schedules.go:83)
- Libraries: encoding, fmt, time

## spaHandler
Petal · `main.go:187` · go
- Called by: `main` (main.go:34)
- Libraries: io, net, strings
