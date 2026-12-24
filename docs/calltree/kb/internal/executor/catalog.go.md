---
generated_by: calltree
---
# Petal · internal/executor/catalog.go

## Steps.RepoPipelines
Petal · `internal/executor/catalog.go:39` · go
- Calls: `Steps.fetchCatalog`
- Libraries: fmt, time

## Steps.fetchCatalog
Petal · `internal/executor/catalog.go:63` · go
- Called by: `Steps.RepoPipelines` (internal/executor/catalog.go:39)
- Calls: `List` (internal/pipeline/pipeline.go:433), `stepNetworkMode` (internal/executor/steps.go:279)
- Libraries: context, fmt, github.com/docker/docker, io, os, path, strconv, time
