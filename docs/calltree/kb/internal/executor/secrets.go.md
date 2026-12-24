---
generated_by: calltree
---
# Petal · internal/executor/secrets.go

## Steps.ConfigureSecrets
Petal · `internal/executor/secrets.go:22` · go
- Called by: `main`? (main.go:34)
- Tests: `newSecretsHarness`? (internal/executor/secrets_test.go:59)

## Steps.grantFor
Petal · `internal/executor/secrets.go:35` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Guessed: `Repo.GrantsAt`? (internal/repos/repos.go:46)
- Libraries: fmt

## Steps.loadSecrets
Petal · `internal/executor/secrets.go:50` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Libraries: fmt, os, path, strings

## withMasker
Petal · `internal/executor/secrets.go:89` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Libraries: context

## maskerFrom
Petal · `internal/executor/secrets.go:93` · go
- Called by: `Steps.runStep` (internal/executor/steps.go:325)

## newMasker
Petal · `internal/executor/secrets.go:108` · go
- Called by: `Steps.Execute` (internal/executor/steps.go:103)
- Tests: `TestMaskWriterMasksWholeAndSplitValues` (internal/executor/secrets_test.go:18), `TestMaskerLongestFirstAndMultiline` (internal/executor/secrets_test.go:36)
- Libraries: sort, strings

## masker.active
Petal · `internal/executor/secrets.go:129` · go
- Called by: `maskWriter.Write`? (internal/executor/secrets.go:156), `masker.String` (internal/executor/secrets.go:139)

## masker.replace
Petal · `internal/executor/secrets.go:131` · go
- Called by: `maskWriter.Flush`? (internal/executor/secrets.go:171), `maskWriter.Write`? (internal/executor/secrets.go:156), `masker.String` (internal/executor/secrets.go:139)
- Libraries: bytes

## masker.String
Petal · `internal/executor/secrets.go:139` · go
- Calls: `masker.active`, `masker.replace`

## masker.writer
Petal · `internal/executor/secrets.go:154` · go
- Tests: `TestMaskWriterMasksWholeAndSplitValues`? (internal/executor/secrets_test.go:18)

## maskWriter.Write
Petal · `internal/executor/secrets.go:156` · go
- Guessed: `masker.active`?, `masker.replace`?

## maskWriter.Flush
Petal · `internal/executor/secrets.go:171` · go
- Called by: `Steps.runStep`? (internal/executor/steps.go:325)
- Guessed: `masker.replace`?
- Tests: `TestMaskWriterMasksWholeAndSplitValues`? (internal/executor/secrets_test.go:18)
