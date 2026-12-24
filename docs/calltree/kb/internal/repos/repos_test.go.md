---
generated_by: calltree
---
# Petal · internal/repos/repos_test.go

## write
Petal · `internal/repos/repos_test.go:9` · go
- Tests: `TestLoadConfigNotifySuccess` (internal/repos/repos_test.go:174), `TestLoadConfigSchedules` (internal/repos/repos_test.go:80), `TestLoadRejects` (internal/repos/repos_test.go:50), `TestLoad` (internal/repos/repos_test.go:18), `TestSecretGrants` (internal/repos/repos_test.go:113)
- Libraries: os, path

## TestLoad
Petal · `internal/repos/repos_test.go:18` · go
- Calls: `Load` (internal/repos/repos.go:126), `write`
- Ambiguous: `internal/repos/repos.go::Allowlist.List`??, `internal/runs/store.go::Store.List`??

## TestLoadMissingFileIsEmpty
Petal · `internal/repos/repos_test.go:41` · go
- Calls: `Load` (internal/repos/repos.go:126)
- Libraries: path

## TestLoadRejects
Petal · `internal/repos/repos_test.go:50` · go
- Calls: `Load` (internal/repos/repos.go:126), `write`

## TestValidRef
Petal · `internal/repos/repos_test.go:65` · go
- Calls: `ValidRef` (internal/repos/repos.go:120)

## TestLoadConfigSchedules
Petal · `internal/repos/repos_test.go:80` · go
- Calls: `LoadConfig` (internal/repos/repos.go:138), `write`

## TestSecretGrants
Petal · `internal/repos/repos_test.go:113` · go
- Calls: `LoadConfig` (internal/repos/repos.go:138), `write`
- Guessed: `Repo.GrantsAt`? (internal/repos/repos.go:46)

## TestLoadConfigNotifySuccess
Petal · `internal/repos/repos_test.go:174` · go
- Calls: `LoadConfig` (internal/repos/repos.go:138), `NotifiesSuccess` (internal/repos/repos.go:35), `write`
