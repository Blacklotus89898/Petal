---
generated_by: calltree
---
# Petal · internal/api/repos_test.go

## newRepoMux
Petal · `internal/api/repos_test.go:17` · go
- Calls: `Open` (internal/runs/store.go:90), `Register` (internal/api/api.go:69)
- Tests: `TestCreateRunForAllowlistedRepo` (internal/api/repos_test.go:43), `TestCreateRunRejectsBadSources` (internal/api/repos_test.go:69), `TestListRepos` (internal/api/repos_test.go:88), `TestMetrics` (internal/api/metrics_test.go:13)
- Libraries: context, net, path

## postRun
Petal · `internal/api/repos_test.go:35` · go
- Tests: `TestCreateRunForAllowlistedRepo` (internal/api/repos_test.go:43), `TestCreateRunRejectsBadSources` (internal/api/repos_test.go:69)
- Libraries: net, strings

## TestCreateRunForAllowlistedRepo
Petal · `internal/api/repos_test.go:43` · go
- Calls: `newRepoMux`, `postRun`
- Libraries: encoding, net

## TestCreateRunRejectsBadSources
Petal · `internal/api/repos_test.go:69` · go
- Calls: `newRepoMux`, `postRun`

## TestListRepos
Petal · `internal/api/repos_test.go:88` · go
- Calls: `newRepoMux`
- Libraries: encoding, net

## TestListPipelinesForRepo
Petal · `internal/api/repos_test.go:101` · go
- Calls: `Open` (internal/runs/store.go:90), `Register` (internal/api/api.go:69)
- Libraries: context, net, path, strings
