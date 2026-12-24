---
generated_by: calltree
---
# Petal · internal/api/pipelines_test.go

## newCatalogTestMux
Petal · `internal/api/pipelines_test.go:15` · go
- Calls: `Open` (internal/runs/store.go:90), `Register` (internal/api/api.go:69)
- Tests: `TestCreateRunValidatesPipelineAgainstCatalog` (internal/api/api_test.go:97), `TestListPipelines` (internal/api/pipelines_test.go:45), `TestStepLogs` (internal/api/pipelines_test.go:57)
- Libraries: context, net, os, path

## TestListPipelines
Petal · `internal/api/pipelines_test.go:45` · go
- Calls: `newCatalogTestMux`
- Libraries: net, strings

## TestStepLogs
Petal · `internal/api/pipelines_test.go:57` · go
- Calls: `newCatalogTestMux`
- Libraries: net

## TestValidRunID
Petal · `internal/api/pipelines_test.go:85` · go
- Calls: `validRunID` (internal/api/pipelines.go:96)
