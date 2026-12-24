---
generated_by: calltree
---
# Petal · internal/repos/repos.go

## NotifiesSuccess
Petal · `internal/repos/repos.go:35` · go
- Called by: `main` (main.go:34)
- Tests: `TestLoadConfigNotifySuccess` (internal/repos/repos_test.go:174)

## Repo.GrantsAt
Petal · `internal/repos/repos.go:46` · go
- Called by: `Steps.grantFor`? (internal/executor/secrets.go:35)
- Tests: `TestSecretGrants`? (internal/repos/repos_test.go:113)

## checkSecretNames
Petal · `internal/repos/repos.go:104` · go
- Called by: `LoadConfig` (internal/repos/repos.go:138)
- Libraries: fmt

## ValidRef
Petal · `internal/repos/repos.go:120` · go
- Called by: `LoadConfig` (internal/repos/repos.go:138), `Server.createRun` (internal/api/api.go:133), `Server.createSchedule` (internal/api/schedules.go:35), `Steps.checkout` (internal/executor/steps.go:198)
- Tests: `TestValidRef` (internal/repos/repos_test.go:65)
- Libraries: strings

## Load
Petal · `internal/repos/repos.go:126` · go
- Calls: `LoadConfig`
- Tests: `TestLoadMissingFileIsEmpty` (internal/repos/repos_test.go:41), `TestLoadRejects` (internal/repos/repos_test.go:50), `TestLoad` (internal/repos/repos_test.go:18)

## LoadConfig
Petal · `internal/repos/repos.go:138` · go
- Called by: `Load` (internal/repos/repos.go:126), `main` (main.go:34)
- Calls: `ValidRef`, `checkSecretNames`
- Tests: `TestLoadConfigNotifySuccess` (internal/repos/repos_test.go:174), `TestLoadConfigSchedules` (internal/repos/repos_test.go:80), `TestSecretGrants` (internal/repos/repos_test.go:113)
- Libraries: errors, fmt, gopkg.in/yaml.v3, os, strings

## Allowlist.List
Petal · `internal/repos/repos.go:221` · go
- Called by: `Server.listRepos`?? (internal/api/api.go:197)
- Tests: `TestEnqueueDedup`?? (internal/runs/store_test.go:55), `TestFireDueEnqueuesOncePerMinute`?? (internal/scheduler/cron_test.go:28), `TestLoad`?? (internal/repos/repos_test.go:18)
- Libraries: sort
