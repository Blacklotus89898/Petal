---
generated_by: calltree
---
# Petal · internal/executor/secrets_test.go

## TestMaskWriterMasksWholeAndSplitValues
Petal · `internal/executor/secrets_test.go:18` · go
- Calls: `newMasker` (internal/executor/secrets.go:108)
- Guessed: `maskWriter.Flush`? (internal/executor/secrets.go:171), `masker.writer`? (internal/executor/secrets.go:154)

## TestMaskerLongestFirstAndMultiline
Petal · `internal/executor/secrets_test.go:36` · go
- Calls: `newMasker` (internal/executor/secrets.go:108)
- Libraries: strings

## newSecretsHarness
Petal · `internal/executor/secrets_test.go:59` · go
- Calls: `NewSteps` (internal/executor/steps.go:70), `Open` (internal/runs/store.go:90)
- Guessed: `Steps.ConfigureSecrets`? (internal/executor/secrets.go:22)
- Tests: `TestDockerIsAGrant` (internal/executor/secrets_test.go:157), `TestGrantedSecretAtProtectedRef` (internal/executor/secrets_test.go:109), `TestSecretsRefusedOffProtectedRefs` (internal/executor/secrets_test.go:123), `TestStepsWithoutSecretsNeedNoGrant` (internal/executor/secrets_test.go:150), `TestUngrantedAndMissingSecrets` (internal/executor/secrets_test.go:136)
- Libraries: context, os, path

## secretsHarness.run
Petal · `internal/executor/secrets_test.go:91` · go
- Guessed: `Store.Add`? (internal/runs/store.go:158)
- Ambiguous: `internal/executor/executor.go::Stub.Execute`??, `internal/executor/steps.go::Steps.Execute`??
- Tests: `TestDockerIsAGrant`?? (internal/executor/secrets_test.go:157), `TestGrantedSecretAtProtectedRef`?? (internal/executor/secrets_test.go:109), `TestSecretsRefusedOffProtectedRefs`?? (internal/executor/secrets_test.go:123), `TestStepsWithoutSecretsNeedNoGrant`?? (internal/executor/secrets_test.go:150), `TestUngrantedAndMissingSecrets`?? (internal/executor/secrets_test.go:136)
- Libraries: context

## TestGrantedSecretAtProtectedRef
Petal · `internal/executor/secrets_test.go:109` · go
- Calls: `newSecretsHarness`
- Ambiguous: `internal/executor/dag_test.go::fakeRunner.run`??, `internal/executor/secrets_test.go::secretsHarness.run`??
- Libraries: strings

## TestSecretsRefusedOffProtectedRefs
Petal · `internal/executor/secrets_test.go:123` · go
- Calls: `newSecretsHarness`
- Ambiguous: `internal/executor/dag_test.go::fakeRunner.run`??, `internal/executor/secrets_test.go::secretsHarness.run`??
- Libraries: strings

## TestUngrantedAndMissingSecrets
Petal · `internal/executor/secrets_test.go:136` · go
- Calls: `newSecretsHarness`
- Ambiguous: `internal/executor/dag_test.go::fakeRunner.run`??, `internal/executor/secrets_test.go::secretsHarness.run`??
- Libraries: strings

## TestStepsWithoutSecretsNeedNoGrant
Petal · `internal/executor/secrets_test.go:150` · go
- Calls: `newSecretsHarness`
- Ambiguous: `internal/executor/dag_test.go::fakeRunner.run`??, `internal/executor/secrets_test.go::secretsHarness.run`??

## TestDockerIsAGrant
Petal · `internal/executor/secrets_test.go:157` · go
- Calls: `newSecretsHarness`
- Ambiguous: `internal/executor/dag_test.go::fakeRunner.run`??, `internal/executor/secrets_test.go::secretsHarness.run`??
- Libraries: strings

## TestContainerSpecGivesTheDaemonOnlyToDockerSteps
Petal · `internal/executor/secrets_test.go:170` · go
- Guessed: `Steps.containerSpec`? (internal/executor/steps.go:297)
- Libraries: strings
