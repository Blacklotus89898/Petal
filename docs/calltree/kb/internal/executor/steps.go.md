---
generated_by: calltree
---
# Petal · internal/executor/steps.go

## NewSteps
Petal · `internal/executor/steps.go:70` · go
- Called by: `main` (main.go:34)
- Tests: `TestExecuteRepoRunWithoutDocker` (internal/executor/checkout_test.go:16), `TestExecuteWithoutDocker` (internal/executor/steps_test.go:54), `newDAGHarness` (internal/executor/dag_test.go:64), `newSecretsHarness` (internal/executor/secrets_test.go:59)
- Libraries: github.com/docker/docker, log

## Steps.Name
Petal · `internal/executor/steps.go:97` · go
- Called by: `Janitor.removeOrphanLogs`?? (internal/retention/retention.go:105), `List`?? (internal/pipeline/pipeline.go:433), `Pool.worker`?? (internal/scheduler/pool.go:73), `main`?? (main.go:34)

## Steps.Execute
Petal · `internal/executor/steps.go:103` · go
- Called by: `Pool.execute`?? (internal/scheduler/pool.go:114)
- Calls: `EnvKey` (internal/pipeline/pipeline.go:513), `Get` (internal/pipeline/pipeline.go:459), `Steps.checkout`, `Steps.emit`, `Steps.grantFor` (internal/executor/secrets.go:35), `Steps.loadSecrets` (internal/executor/secrets.go:50), `Steps.runSteps` (internal/executor/dag.go:67), `Steps.sweep`, `newMasker` (internal/executor/secrets.go:108), `parseArgs`, `planPayload` (internal/executor/plan.go:19), `runOutcome` (internal/executor/dag.go:40), `withMasker` (internal/executor/secrets.go:89)
- Guessed: `Pipeline.ResolveParams`? (internal/pipeline/pipeline.go:489)
- Tests: `TestExecuteRepoRunWithoutDocker`?? (internal/executor/checkout_test.go:16), `TestExecuteWithoutDocker`?? (internal/executor/steps_test.go:54), `dagHarness.execute`?? (internal/executor/dag_test.go:84), `secretsHarness.run`?? (internal/executor/secrets_test.go:91)
- Libraries: context, encoding, fmt, os, path, strings

## Steps.checkout
Petal · `internal/executor/steps.go:198` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Calls: `Steps.emit`, `ValidRef` (internal/repos/repos.go:120)
- Guessed: `Store.SetGitSHA`? (internal/runs/store.go:226)
- Libraries: context, fmt, os, path, strings

## Steps.sweep
Petal · `internal/executor/steps.go:252` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Libraries: context, github.com/docker/docker

## stepNetworkMode
Petal · `internal/executor/steps.go:279` · go
- Called by: `Steps.containerSpec` (internal/executor/steps.go:297), `Steps.fetchCatalog` (internal/executor/catalog.go:63)
- Tests: `TestStepNetworkMode` (internal/executor/steps_test.go:14)
- Libraries: net

## Steps.containerSpec
Petal · `internal/executor/steps.go:297` · go
- Called by: `Steps.runStep` (internal/executor/steps.go:325)
- Calls: `SecretEnvKey` (internal/pipeline/pipeline.go:527), `stepNetworkMode`
- Tests: `TestContainerSpecGivesTheDaemonOnlyToDockerSteps`? (internal/executor/secrets_test.go:170)
- Libraries: path

## Steps.runStep
Petal · `internal/executor/steps.go:325` · go
- Calls: `Steps.containerSpec`, `Steps.emit`, `maskerFrom` (internal/executor/secrets.go:93)
- Guessed: `maskWriter.Flush`? (internal/executor/secrets.go:171)
- Libraries: context, fmt, github.com/docker/docker, io, os, path

## Steps.emit
Petal · `internal/executor/steps.go:410` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103), `Steps.checkout` (internal/executor/steps.go:198), `Steps.execStep` (internal/executor/dag.go:153), `Steps.runStep` (internal/executor/steps.go:325), `Steps.runSteps` (internal/executor/dag.go:67)
- Guessed: `Store.AppendEvent`? (internal/runs/store.go:320)
- Libraries: context, encoding

## parseArgs
Petal · `internal/executor/steps.go:421` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Tests: `TestParseArgs` (internal/executor/steps_test.go:33)
- Libraries: encoding, fmt, strings
