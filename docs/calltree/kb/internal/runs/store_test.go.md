---
generated_by: calltree
---
# Petal · internal/runs/store_test.go

## openTestStore
Petal · `internal/runs/store_test.go:9` · go
- Calls: `Open` (internal/runs/store.go:90)
- Tests: `TestAddRecordsRepoAndRef` (internal/runs/source_test.go:10), `TestCancelQueued` (internal/runs/source_test.go:101), `TestEnqueueClaimFinish` (internal/runs/store_test.go:19), `TestEnqueueDedup` (internal/runs/store_test.go:55), `TestFailOrphaned` (internal/runs/source_test.go:79), `TestListEvents` (internal/runs/store_test.go:77), `TestListFiltered` (internal/runs/store_test.go:91), `TestSyncDeclaredSchedules` (internal/runs/declared_test.go:8)
- Libraries: context, path

## TestEnqueueClaimFinish
Petal · `internal/runs/store_test.go:19` · go
- Calls: `openTestStore`
- Guessed: `Store.ClaimNext`? (internal/runs/store.go:189), `Store.Enqueue`? (internal/runs/store.go:144), `Store.Finish`? (internal/runs/store.go:217), `Store.Get`? (internal/runs/store.go:232)
- Libraries: context

## TestEnqueueDedup
Petal · `internal/runs/store_test.go:55` · go
- Calls: `openTestStore`
- Guessed: `Store.Enqueue`? (internal/runs/store.go:144)
- Ambiguous: `internal/repos/repos.go::Allowlist.List`??, `internal/runs/store.go::Store.List`??
- Libraries: context

## TestListEvents
Petal · `internal/runs/store_test.go:77` · go
- Calls: `openTestStore`
- Guessed: `Store.Enqueue`? (internal/runs/store.go:144), `Store.ListEvents`? (internal/runs/store.go:302)
- Libraries: context

## TestListFiltered
Petal · `internal/runs/store_test.go:91` · go
- Calls: `openTestStore`
- Guessed: `Store.Enqueue`? (internal/runs/store.go:144), `Store.ListFiltered`? (internal/runs/store.go:257)
- Libraries: context
