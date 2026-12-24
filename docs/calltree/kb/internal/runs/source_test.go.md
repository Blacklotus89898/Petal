---
generated_by: calltree
---
# Petal · internal/runs/source_test.go

## TestAddRecordsRepoAndRef
Petal · `internal/runs/source_test.go:10` · go
- Calls: `openTestStore` (internal/runs/store_test.go:9)
- Guessed: `Store.Add`? (internal/runs/store.go:158), `Store.Enqueue`? (internal/runs/store.go:144), `Store.Get`? (internal/runs/store.go:232), `Store.ListFiltered`? (internal/runs/store.go:257)
- Libraries: context

## TestOpenMigratesPreRepoSchema
Petal · `internal/runs/source_test.go:45` · go
- Calls: `Open` (internal/runs/store.go:90)
- Guessed: `Store.Get`? (internal/runs/store.go:232)
- Libraries: context, database, path

## TestFailOrphaned
Petal · `internal/runs/source_test.go:79` · go
- Calls: `openTestStore` (internal/runs/store_test.go:9)
- Guessed: `Store.ClaimNext`? (internal/runs/store.go:189), `Store.Enqueue`? (internal/runs/store.go:144), `Store.FailOrphaned`? (internal/runs/store.go:370), `Store.Get`? (internal/runs/store.go:232)
- Libraries: context

## TestCancelQueued
Petal · `internal/runs/source_test.go:101` · go
- Calls: `openTestStore` (internal/runs/store_test.go:9)
- Guessed: `Store.CancelQueued`? (internal/runs/store.go:397), `Store.ClaimNext`? (internal/runs/store.go:189), `Store.Enqueue`? (internal/runs/store.go:144), `Store.Get`? (internal/runs/store.go:232)
- Libraries: context
