---
generated_by: calltree
---
# Petal · internal/api/api.go

## Register
Petal · `internal/api/api.go:69` · go
- Called by: `main` (main.go:34)
- Guessed: `Server.requireToken`?
- Tests: `TestCancelRun` (internal/api/cancel_test.go:13), `TestListPipelinesForRepo` (internal/api/repos_test.go:101), `TestMutatingEndpointsDisabledWithoutConfiguredToken` (internal/api/api_test.go:47), `newCatalogTestMux` (internal/api/pipelines_test.go:15), `newRepoMux` (internal/api/repos_test.go:17), `newTestMux` (internal/api/webhook_test.go:18)

## Server.health
Petal · `internal/api/api.go:91` · go
- Calls: `writeJSON`

## Server.listRuns
Petal · `internal/api/api.go:98` · go
- Calls: `writeError`, `writeJSON`
- Guessed: `Store.Get`? (internal/runs/store.go:232), `Store.ListFiltered`? (internal/runs/store.go:257)
- Libraries: strconv

## Server.createRun
Petal · `internal/api/api.go:133` · go
- Calls: `Server.pipelineExists` (internal/api/pipelines.go:52), `ValidRef` (internal/repos/repos.go:120), `writeError`, `writeJSON`
- Guessed: `Store.Add`? (internal/runs/store.go:158)
- Libraries: encoding, net, strconv

## Server.listRepos
Petal · `internal/api/api.go:197` · go
- Calls: `writeJSON`
- Ambiguous: `internal/repos/repos.go::Allowlist.List`??, `internal/runs/store.go::Store.List`??

## Server.getRun
Petal · `internal/api/api.go:201` · go
- Calls: `BuildGraph` (internal/runs/graph.go:60), `writeError`, `writeJSON`
- Guessed: `Store.Get`? (internal/runs/store.go:232), `Store.ListEvents`? (internal/runs/store.go:302)

## Server.requireToken
Petal · `internal/api/api.go:226` · go
- Called by: `Register`? (internal/api/api.go:69)
- Calls: `writeError`
- Guessed: `Store.Get`? (internal/runs/store.go:232)
- Libraries: crypto, strings

## writeJSON
Petal · `internal/api/api.go:242` · go
- Called by: `Server.cancelRun` (internal/api/cancel.go:13), `Server.createRun` (internal/api/api.go:133), `Server.createSchedule` (internal/api/schedules.go:35), `Server.getRun` (internal/api/api.go:201), `Server.handleGitHubTrigger` (internal/api/webhook.go:31), `Server.health` (internal/api/api.go:91), `Server.listPipelines` (internal/api/pipelines.go:18), `Server.listRepos` (internal/api/api.go:197), `Server.listRuns` (internal/api/api.go:98), `Server.listSchedules` (internal/api/schedules.go:23), `Server.toggleSchedule` (internal/api/schedules.go:87), `writeError` (internal/api/api.go:248)
- Libraries: encoding

## writeError
Petal · `internal/api/api.go:248` · go
- Called by: `Server.cancelRun` (internal/api/cancel.go:13), `Server.createRun` (internal/api/api.go:133), `Server.createSchedule` (internal/api/schedules.go:35), `Server.deleteSchedule` (internal/api/schedules.go:79), `Server.getRun` (internal/api/api.go:201), `Server.handleGitHubTrigger` (internal/api/webhook.go:31), `Server.listPipelines` (internal/api/pipelines.go:18), `Server.listRuns` (internal/api/api.go:98), `Server.listSchedules` (internal/api/schedules.go:23), `Server.requireToken` (internal/api/api.go:226), `Server.stepLogs` (internal/api/pipelines.go:70), `Server.toggleSchedule` (internal/api/schedules.go:87)
- Calls: `writeJSON`
