---
generated_by: calltree
---
# Petal · internal/api/pipelines.go

## Server.listPipelines
Petal · `internal/api/pipelines.go:18` · go
- Calls: `List` (internal/pipeline/pipeline.go:433), `writeError` (internal/api/api.go:248), `writeJSON` (internal/api/api.go:242)
- Libraries: strconv

## Server.pipelineExists
Petal · `internal/api/pipelines.go:52` · go
- Called by: `Server.createRun` (internal/api/api.go:133)
- Calls: `List` (internal/pipeline/pipeline.go:433)

## Server.stepLogs
Petal · `internal/api/pipelines.go:70` · go
- Calls: `ValidName` (internal/pipeline/pipeline.go:47), `validRunID`, `writeError` (internal/api/api.go:248)
- Libraries: errors, io, os, path

## validRunID
Petal · `internal/api/pipelines.go:96` · go
- Called by: `Server.cancelRun` (internal/api/cancel.go:13), `Server.stepLogs` (internal/api/pipelines.go:70)
- Tests: `TestValidRunID` (internal/api/pipelines_test.go:85)
- Libraries: strings
