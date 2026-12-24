---
generated_by: calltree
---
# Petal · internal/executor/dag.go

## TimeoutError.Error
Petal · `internal/executor/dag.go:32` · go
- Libraries: fmt

## runOutcome
Petal · `internal/executor/dag.go:40` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103), `Stub.Execute` (internal/executor/executor.go:36)
- Libraries: context, errors

## Steps.runSteps
Petal · `internal/executor/dag.go:67` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Calls: `Steps.emit` (internal/executor/steps.go:410), `Steps.execStep`
- Libraries: context

## Steps.execStep
Petal · `internal/executor/dag.go:153` · go
- Called by: `Steps.runSteps` (internal/executor/dag.go:67)
- Calls: `Steps.emit` (internal/executor/steps.go:410)
- Libraries: context, errors, fmt
