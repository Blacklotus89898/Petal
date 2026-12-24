---
generated_by: calltree
---
# Petal · internal/executor/dag_test.go

## fakeRunner.run
Petal · `internal/executor/dag_test.go:31` · go
- Guessed: `Store.Add`? (internal/runs/store.go:158)
- Tests: `TestDockerIsAGrant`?? (internal/executor/secrets_test.go:157), `TestGrantedSecretAtProtectedRef`?? (internal/executor/secrets_test.go:109), `TestSecretsRefusedOffProtectedRefs`?? (internal/executor/secrets_test.go:123), `TestStepsWithoutSecretsNeedNoGrant`?? (internal/executor/secrets_test.go:150), `TestUngrantedAndMissingSecrets`?? (internal/executor/secrets_test.go:136)
- Libraries: time

## newDAGHarness
Petal · `internal/executor/dag_test.go:64` · go
- Calls: `NewSteps` (internal/executor/steps.go:70), `Open` (internal/runs/store.go:90)
- Tests: `TestCancelRequestCancelsTheRunAndKeepsTheAuditTrail` (internal/executor/dag_test.go:223), `TestDAGConcurrencyCap` (internal/executor/dag_test.go:157), `TestDAGFailFastCancelsSiblingsAndSkipsDependents` (internal/executor/dag_test.go:172), `TestDAGRunsRootsConcurrentlyAndHonoursNeeds` (internal/executor/dag_test.go:130), `TestFileOrderIsSequential` (internal/executor/dag_test.go:117), `TestPlanEventRecordsTheGraph` (internal/executor/dag_test.go:241), `TestRunTimeout` (internal/executor/dag_test.go:215), `TestStepTimeoutFailsTheRun` (internal/executor/dag_test.go:203)
- Libraries: context, os, path

## dagHarness.execute
Petal · `internal/executor/dag_test.go:84` · go
- Guessed: `Store.Enqueue`? (internal/runs/store.go:144)
- Ambiguous: `internal/executor/executor.go::Stub.Execute`??, `internal/executor/steps.go::Steps.Execute`??
- Tests: `TestCancelRequestCancelsTheRunAndKeepsTheAuditTrail`?? (internal/executor/dag_test.go:223), `TestDAGConcurrencyCap`?? (internal/executor/dag_test.go:157), `TestDAGFailFastCancelsSiblingsAndSkipsDependents`?? (internal/executor/dag_test.go:172), `TestDAGRunsRootsConcurrentlyAndHonoursNeeds`?? (internal/executor/dag_test.go:130), `TestFileOrderIsSequential`?? (internal/executor/dag_test.go:117), `TestPlanEventRecordsTheGraph`?? (internal/executor/dag_test.go:241), `TestRunTimeout`?? (internal/executor/dag_test.go:215), `TestStepTimeoutFailsTheRun`?? (internal/executor/dag_test.go:203)
- Libraries: context

## dagHarness.events
Petal · `internal/executor/dag_test.go:93` · go
- Guessed: `Store.ListEvents`? (internal/runs/store.go:302)
- Tests: `TestCancelRequestCancelsTheRunAndKeepsTheAuditTrail`? (internal/executor/dag_test.go:223), `TestDAGFailFastCancelsSiblingsAndSkipsDependents`? (internal/executor/dag_test.go:172), `TestPlanEventRecordsTheGraph`? (internal/executor/dag_test.go:241), `TestStepTimeoutFailsTheRun`? (internal/executor/dag_test.go:203)
- Libraries: context

## indexOf
Petal · `internal/executor/dag_test.go:106` · go
- Tests: `TestDAGRunsRootsConcurrentlyAndHonoursNeeds` (internal/executor/dag_test.go:130)

## TestFileOrderIsSequential
Petal · `internal/executor/dag_test.go:117` · go
- Calls: `newDAGHarness`
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context, strings

## TestDAGRunsRootsConcurrentlyAndHonoursNeeds
Petal · `internal/executor/dag_test.go:130` · go
- Calls: `indexOf`, `newDAGHarness`
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context

## TestDAGConcurrencyCap
Petal · `internal/executor/dag_test.go:157` · go
- Calls: `newDAGHarness`
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context

## TestDAGFailFastCancelsSiblingsAndSkipsDependents
Petal · `internal/executor/dag_test.go:172` · go
- Calls: `newDAGHarness`
- Guessed: `dagHarness.events`?
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context, strings, time

## TestStepTimeoutFailsTheRun
Petal · `internal/executor/dag_test.go:203` · go
- Calls: `newDAGHarness`
- Guessed: `dagHarness.events`?
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context, strings

## TestRunTimeout
Petal · `internal/executor/dag_test.go:215` · go
- Calls: `newDAGHarness`
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context

## TestCancelRequestCancelsTheRunAndKeepsTheAuditTrail
Petal · `internal/executor/dag_test.go:223` · go
- Calls: `newDAGHarness`
- Guessed: `dagHarness.events`?
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context, strings, time

## TestPlanEventRecordsTheGraph
Petal · `internal/executor/dag_test.go:241` · go
- Calls: `newDAGHarness`
- Guessed: `Janitor.Run`? (internal/retention/retention.go:51), `dagHarness.events`?
- Ambiguous: `internal/executor/dag_test.go::dagHarness.execute`??, `internal/scheduler/pool.go::Pool.execute`??
- Libraries: context, strings

## TestPlanPayloadHangsRootsOffCheckout
Petal · `internal/executor/dag_test.go:270` · go
- Calls: `planPayload` (internal/executor/plan.go:19)
- Libraries: strings
