---
generated_by: calltree
---
# Petal · internal/pipeline/pipeline.go

## ValidName
Petal · `internal/pipeline/pipeline.go:47` · go
- Called by: `Server.stepLogs` (internal/api/pipelines.go:70)
- Calls: `validName`

## validName
Petal · `internal/pipeline/pipeline.go:51` · go
- Called by: `ValidName` (internal/pipeline/pipeline.go:47), `checkSecretNames` (internal/pipeline/pipeline.go:370), `fileSpec.validate` (internal/pipeline/pipeline.go:248), `library.get` (internal/pipeline/pipeline.go:165), `resolveUses` (internal/pipeline/pipeline.go:206)

## pinned
Petal · `internal/pipeline/pipeline.go:143` · go
- Called by: `fileSpec.validate` (internal/pipeline/pipeline.go:248), `library.get` (internal/pipeline/pipeline.go:165)
- Libraries: path, strings

## parseTimeout
Petal · `internal/pipeline/pipeline.go:148` · go
- Called by: `fileSpec.validate` (internal/pipeline/pipeline.go:248), `library.get` (internal/pipeline/pipeline.go:165)
- Libraries: fmt, time

## library.get
Petal · `internal/pipeline/pipeline.go:165` · go
- Called by: `resolveUses`? (internal/pipeline/pipeline.go:206)
- Calls: `parseTimeout`, `pinned`, `validName`
- Libraries: errors, fmt, gopkg.in/yaml.v3, os, path, strings

## resolveUses
Petal · `internal/pipeline/pipeline.go:206` · go
- Called by: `fileSpec.validate` (internal/pipeline/pipeline.go:248)
- Calls: `InputEnvKey`, `mergeNames`, `validName`
- Guessed: `library.get`?
- Libraries: fmt

## fileSpec.validate
Petal · `internal/pipeline/pipeline.go:248` · go
- Called by: `loadFile`? (internal/pipeline/pipeline.go:472)
- Calls: `checkDAG`, `checkSecretNames`, `parseTimeout`, `pinned`, `resolveUses`, `validName`
- Libraries: fmt, path, strings

## mergeNames
Petal · `internal/pipeline/pipeline.go:353` · go
- Called by: `resolveUses` (internal/pipeline/pipeline.go:206)

## checkSecretNames
Petal · `internal/pipeline/pipeline.go:370` · go
- Called by: `fileSpec.validate` (internal/pipeline/pipeline.go:248)
- Calls: `validName`
- Libraries: fmt

## checkDAG
Petal · `internal/pipeline/pipeline.go:385` · go
- Called by: `fileSpec.validate` (internal/pipeline/pipeline.go:248)
- Libraries: errors, fmt

## List
Petal · `internal/pipeline/pipeline.go:433` · go
- Called by: `Get` (internal/pipeline/pipeline.go:459), `Server.listPipelines` (internal/api/pipelines.go:18), `Server.pipelineExists` (internal/api/pipelines.go:52), `Steps.fetchCatalog` (internal/executor/catalog.go:63)
- Calls: `loadFile`
- Ambiguous: `internal/executor/executor.go::Stub.Name`??, `internal/executor/steps.go::Steps.Name`??
- Tests: `TestInvalidSpecs` (internal/pipeline/pipeline_test.go:87), `TestListAndGet` (internal/pipeline/pipeline_test.go:46), `TestListMissingDir` (internal/pipeline/pipeline_test.go:80)
- Libraries: errors, os, path, sort

## Get
Petal · `internal/pipeline/pipeline.go:459` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Calls: `List`
- Tests: `TestDockerFlagMergesFromLibrary` (internal/pipeline/pipeline_test.go:214), `TestListAndGet` (internal/pipeline/pipeline_test.go:46), `TestNeedsModes` (internal/pipeline/dag_test.go:100), `TestNeedsRejects` (internal/pipeline/dag_test.go:126), `TestResolveParams` (internal/pipeline/pipeline_test.go:114), `TestResolveRequiredParam` (internal/pipeline/pipeline_test.go:145), `TestStepSecrets` (internal/pipeline/pipeline_test.go:184), `TestUsesRejects` (internal/pipeline/dag_test.go:77), `TestUsesResolvesLibraryStep` (internal/pipeline/dag_test.go:39)
- Libraries: fmt

## loadFile
Petal · `internal/pipeline/pipeline.go:472` · go
- Called by: `List` (internal/pipeline/pipeline.go:433)
- Guessed: `fileSpec.validate`?
- Libraries: fmt, gopkg.in/yaml.v3, os, path, strings

## Pipeline.ResolveParams
Petal · `internal/pipeline/pipeline.go:489` · go
- Called by: `Steps.Execute`? (internal/executor/steps.go:103)
- Tests: `TestResolveParams`? (internal/pipeline/pipeline_test.go:114), `TestResolveRequiredParam`? (internal/pipeline/pipeline_test.go:145)
- Libraries: fmt, strings

## EnvKey
Petal · `internal/pipeline/pipeline.go:513` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Tests: `TestEnvKey` (internal/pipeline/pipeline_test.go:161)
- Libraries: strings

## InputEnvKey
Petal · `internal/pipeline/pipeline.go:518` · go
- Called by: `resolveUses` (internal/pipeline/pipeline.go:206)
- Libraries: strings

## SecretEnvKey
Petal · `internal/pipeline/pipeline.go:527` · go
- Called by: `Steps.containerSpec` (internal/executor/steps.go:297)
- Tests: `TestStepSecrets` (internal/pipeline/pipeline_test.go:184)
- Libraries: strings
