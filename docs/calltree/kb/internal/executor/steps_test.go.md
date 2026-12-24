---
generated_by: calltree
---
# Petal · internal/executor/steps_test.go

## TestStepNetworkMode
Petal · `internal/executor/steps_test.go:14` · go
- Calls: `stepNetworkMode` (internal/executor/steps.go:279)

## TestParseArgs
Petal · `internal/executor/steps_test.go:33` · go
- Calls: `parseArgs` (internal/executor/steps.go:421)

## TestExecuteWithoutDocker
Petal · `internal/executor/steps_test.go:54` · go
- Calls: `NewSteps` (internal/executor/steps.go:70), `Open` (internal/runs/store.go:90)
- Guessed: `Store.Enqueue`? (internal/runs/store.go:144)
- Ambiguous: `internal/executor/executor.go::Stub.Execute`??, `internal/executor/steps.go::Steps.Execute`??
- Libraries: context, os, path, strings
