---
generated_by: calltree
---
# Petal · internal/pipeline/pipeline_test.go

## writeRepo
Petal · `internal/pipeline/pipeline_test.go:11` · go
- Tests: `TestInvalidSpecs` (internal/pipeline/pipeline_test.go:87), `TestListAndGet` (internal/pipeline/pipeline_test.go:46), `TestNeedsModes` (internal/pipeline/dag_test.go:100), `TestNeedsRejects` (internal/pipeline/dag_test.go:126), `TestResolveParams` (internal/pipeline/pipeline_test.go:114), `TestResolveRequiredParam` (internal/pipeline/pipeline_test.go:145), `TestUsesRejects` (internal/pipeline/dag_test.go:77), `TestUsesResolvesLibraryStep` (internal/pipeline/dag_test.go:39)
- Libraries: os, path

## TestListAndGet
Petal · `internal/pipeline/pipeline_test.go:46` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `List` (internal/pipeline/pipeline.go:433), `writeRepo`
- Libraries: errors

## TestListMissingDir
Petal · `internal/pipeline/pipeline_test.go:80` · go
- Calls: `List` (internal/pipeline/pipeline.go:433)

## TestInvalidSpecs
Petal · `internal/pipeline/pipeline_test.go:87` · go
- Calls: `List` (internal/pipeline/pipeline.go:433), `writeRepo`
- Libraries: errors

## TestResolveParams
Petal · `internal/pipeline/pipeline_test.go:114` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeRepo`
- Guessed: `Pipeline.ResolveParams`? (internal/pipeline/pipeline.go:489)
- Libraries: errors

## TestResolveRequiredParam
Petal · `internal/pipeline/pipeline_test.go:145` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeRepo`
- Guessed: `Pipeline.ResolveParams`? (internal/pipeline/pipeline.go:489)
- Libraries: errors, strings

## TestEnvKey
Petal · `internal/pipeline/pipeline_test.go:161` · go
- Calls: `EnvKey` (internal/pipeline/pipeline.go:513)

## writeFile
Petal · `internal/pipeline/pipeline_test.go:173` · go
- Tests: `TestDockerFlagMergesFromLibrary` (internal/pipeline/pipeline_test.go:214), `TestStepSecrets` (internal/pipeline/pipeline_test.go:184)
- Libraries: os, path

## TestStepSecrets
Petal · `internal/pipeline/pipeline_test.go:184` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `SecretEnvKey` (internal/pipeline/pipeline.go:527), `writeFile`

## TestDockerFlagMergesFromLibrary
Petal · `internal/pipeline/pipeline_test.go:214` · go
- Calls: `Get` (internal/pipeline/pipeline.go:459), `writeFile`
