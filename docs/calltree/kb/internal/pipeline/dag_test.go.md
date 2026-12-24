---
generated_by: calltree
---
# Petal · internal/pipeline/dag_test.go

## writeLib
Petal · `internal/pipeline/dag_test.go:13` · go
- Tests: `TestUsesRejects` (internal/pipeline/dag_test.go:77), `TestUsesResolvesLibraryStep` (internal/pipeline/dag_test.go:39)
- Libraries: os, path

## TestUsesResolvesLibraryStep
Petal · `internal/pipeline/dag_test.go:39` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeLib`, `writeRepo` (internal/pipeline/pipeline_test.go:11)
- Libraries: strings

## TestUsesRejects
Petal · `internal/pipeline/dag_test.go:77` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeLib`, `writeRepo` (internal/pipeline/pipeline_test.go:11)
- Libraries: errors, strings

## TestNeedsModes
Petal · `internal/pipeline/dag_test.go:100` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeRepo` (internal/pipeline/pipeline_test.go:11)

## TestNeedsRejects
Petal · `internal/pipeline/dag_test.go:126` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeRepo` (internal/pipeline/pipeline_test.go:11)
- Libraries: errors
