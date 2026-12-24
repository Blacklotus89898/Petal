---
generated_by: calltree
---
# Petal · internal/runs/store.go

## Open
Petal · `internal/runs/store.go:90` · go
- Called by: `main` (main.go:34)
- Calls: `migrate`
- Tests: `TestCancelRun` (internal/api/cancel_test.go:13), `TestExecuteRepoRunWithoutDocker` (internal/executor/checkout_test.go:16), `TestExecuteWithoutDocker` (internal/executor/steps_test.go:54), `TestFireDueCarriesRepo` (internal/scheduler/cron_test.go:92), `TestFireDueDisablesBadCron` (internal/scheduler/cron_test.go:70), `TestFireDueEnqueuesOncePerMinute` (internal/scheduler/cron_test.go:28), `TestListPipelinesForRepo` (internal/api/repos_test.go:101), `TestMutatingEndpointsDisabledWithoutConfiguredToken` (internal/api/api_test.go:47), `TestOpenMigratesPreRepoSchema` (internal/runs/source_test.go:45), `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns` (internal/runs/retention_test.go:10), `TestSweepPrunesRunsAndLogsIncludingOrphans` (internal/retention/retention_test.go:15), `newCatalogTestMux` (internal/api/pipelines_test.go:15), `newDAGHarness` (internal/executor/dag_test.go:64), `newRepoMux` (internal/api/repos_test.go:17), `newSecretsHarness` (internal/executor/secrets_test.go:59), `newTestMux` (internal/api/webhook_test.go:18), `openTestStore` (internal/runs/store_test.go:9)
- Libraries: database

## migrate
Petal · `internal/runs/store.go:121` · go
- Called by: `Open` (internal/runs/store.go:90)

## Store.Close
Petal · `internal/runs/store.go:139` · go

## Store.Enqueue
Petal · `internal/runs/store.go:144` · go
- Called by: `Server.handleGitHubTrigger`? (internal/api/webhook.go:31)
- Calls: `Store.Add`
- Tests: `TestAddRecordsRepoAndRef`? (internal/runs/source_test.go:10), `TestCancelQueued`? (internal/runs/source_test.go:101), `TestCancelRun`? (internal/api/cancel_test.go:13), `TestEnqueueClaimFinish`? (internal/runs/store_test.go:19), `TestEnqueueDedup`? (internal/runs/store_test.go:55), `TestExecuteWithoutDocker`? (internal/executor/steps_test.go:54), `TestFailOrphaned`? (internal/runs/source_test.go:79), `TestListEvents`? (internal/runs/store_test.go:77), `TestListFiltered`? (internal/runs/store_test.go:91), `TestMetrics`? (internal/api/metrics_test.go:13), `dagHarness.execute`? (internal/executor/dag_test.go:84)

## Store.Add
Petal · `internal/runs/store.go:158` · go
- Called by: `Janitor.Sweep`? (internal/retention/retention.go:67), `Pool.Start`? (internal/scheduler/pool.go:61), `Pool.fireDue`? (internal/scheduler/cron.go:32), `Server.createRun`? (internal/api/api.go:133), `Store.Enqueue` (internal/runs/store.go:144)
- Calls: `Store.Get`, `Store.appendEvent`, `Store.byDedupKey`, `newID`, `nowRFC`
- Tests: `TestAddRecordsRepoAndRef`? (internal/runs/source_test.go:10), `TestExecuteRepoRunWithoutDocker`? (internal/executor/checkout_test.go:16), `TestMetrics`? (internal/api/metrics_test.go:13), `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns`? (internal/runs/retention_test.go:10), `TestSweepPrunesRunsAndLogsIncludingOrphans`? (internal/retention/retention_test.go:15), `fakeRunner.run`? (internal/executor/dag_test.go:31), `secretsHarness.run`? (internal/executor/secrets_test.go:91)

## Store.ClaimNext
Petal · `internal/runs/store.go:189` · go
- Called by: `Pool.worker`? (internal/scheduler/pool.go:73)
- Calls: `nowRFC`, `scanRun`
- Tests: `TestCancelQueued`? (internal/runs/source_test.go:101), `TestCancelRun`? (internal/api/cancel_test.go:13), `TestEnqueueClaimFinish`? (internal/runs/store_test.go:19), `TestFailOrphaned`? (internal/runs/source_test.go:79), `TestMetrics`? (internal/api/metrics_test.go:13), `TestSweepPrunesRunsAndLogsIncludingOrphans`? (internal/retention/retention_test.go:15)

## Store.Finish
Petal · `internal/runs/store.go:217` · go
- Called by: `Pool.worker`? (internal/scheduler/pool.go:73), `Store.FailOrphaned` (internal/runs/store.go:370)
- Calls: `Store.appendEvent`, `nowRFC`
- Tests: `TestEnqueueClaimFinish`? (internal/runs/store_test.go:19), `TestMetrics`? (internal/api/metrics_test.go:13), `TestSweepPrunesRunsAndLogsIncludingOrphans`? (internal/retention/retention_test.go:15)

## Store.SetGitSHA
Petal · `internal/runs/store.go:226` · go
- Called by: `Server.handleGitHubTrigger`? (internal/api/webhook.go:31), `Steps.checkout`? (internal/executor/steps.go:198)

## Store.Get
Petal · `internal/runs/store.go:232` · go
- Called by: `Server.cancelRun`? (internal/api/cancel.go:13), `Server.getRun`? (internal/api/api.go:201), `Server.handleGitHubTrigger`? (internal/api/webhook.go:31), `Server.listRuns`? (internal/api/api.go:98), `Server.requireToken`? (internal/api/api.go:226), `Store.Add` (internal/runs/store.go:158)
- Calls: `scanRun`
- Tests: `TestAddRecordsRepoAndRef`? (internal/runs/source_test.go:10), `TestCancelQueued`? (internal/runs/source_test.go:101), `TestCancelRun`? (internal/api/cancel_test.go:13), `TestEnqueueClaimFinish`? (internal/runs/store_test.go:19), `TestFailOrphaned`? (internal/runs/source_test.go:79), `TestFailedRunNotifiesWithLink`? (internal/notify/notify_test.go:36), `TestOpenMigratesPreRepoSchema`? (internal/runs/source_test.go:45), `TestSuccessOnlyWhenOptedIn`? (internal/notify/notify_test.go:50)

## Store.List
Petal · `internal/runs/store.go:242` · go
- Called by: `Server.listRepos`?? (internal/api/api.go:197)
- Calls: `Store.ListFiltered`
- Tests: `TestEnqueueDedup`?? (internal/runs/store_test.go:55), `TestFireDueEnqueuesOncePerMinute`?? (internal/scheduler/cron_test.go:28), `TestLoad`?? (internal/repos/repos_test.go:18)

## Store.ListFiltered
Petal · `internal/runs/store.go:257` · go
- Called by: `Server.listRuns`? (internal/api/api.go:98), `Store.List` (internal/runs/store.go:242)
- Calls: `scanRun`
- Tests: `TestAddRecordsRepoAndRef`? (internal/runs/source_test.go:10), `TestFireDueCarriesRepo`? (internal/scheduler/cron_test.go:92), `TestListFiltered`? (internal/runs/store_test.go:91)
- Libraries: unicode

## Store.ListEvents
Petal · `internal/runs/store.go:302` · go
- Called by: `Server.getRun`? (internal/api/api.go:201)
- Tests: `TestExecuteRepoRunWithoutDocker`? (internal/executor/checkout_test.go:16), `TestListEvents`? (internal/runs/store_test.go:77), `dagHarness.events`? (internal/executor/dag_test.go:93)

## Store.AppendEvent
Petal · `internal/runs/store.go:320` · go
- Called by: `Pool.worker`? (internal/scheduler/pool.go:73), `Steps.emit`? (internal/executor/steps.go:410)
- Calls: `Store.appendEvent`
- Tests: `TestMetrics`? (internal/api/metrics_test.go:13), `TestPruneFinishedKeepsNewestPerPipelineAndActiveRuns`? (internal/runs/retention_test.go:10)

## Store.appendEvent
Petal · `internal/runs/store.go:325` · go
- Called by: `Store.Add` (internal/runs/store.go:158), `Store.AppendEvent` (internal/runs/store.go:320), `Store.CancelQueued` (internal/runs/store.go:397), `Store.FailOrphaned` (internal/runs/store.go:370), `Store.Finish` (internal/runs/store.go:217)
- Calls: `nowRFC`

## Store.byDedupKey
Petal · `internal/runs/store.go:332` · go
- Called by: `Store.Add` (internal/runs/store.go:158)
- Calls: `scanRun`

## scanRun
Petal · `internal/runs/store.go:345` · go
- Called by: `Store.ClaimNext` (internal/runs/store.go:189), `Store.Get` (internal/runs/store.go:232), `Store.ListFiltered` (internal/runs/store.go:257), `Store.byDedupKey` (internal/runs/store.go:332)

## newID
Petal · `internal/runs/store.go:356` · go
- Called by: `Store.Add` (internal/runs/store.go:158)
- Libraries: crypto, encoding

## nowRFC
Petal · `internal/runs/store.go:364` · go
- Called by: `Store.Add` (internal/runs/store.go:158), `Store.CancelQueued` (internal/runs/store.go:397), `Store.ClaimNext` (internal/runs/store.go:189), `Store.Finish` (internal/runs/store.go:217), `Store.appendEvent` (internal/runs/store.go:325)
- Libraries: time

## Store.FailOrphaned
Petal · `internal/runs/store.go:370` · go
- Called by: `main`? (main.go:34)
- Calls: `Store.Finish`, `Store.appendEvent`
- Tests: `TestFailOrphaned`? (internal/runs/source_test.go:79)

## Store.CancelQueued
Petal · `internal/runs/store.go:397` · go
- Called by: `Server.cancelRun`? (internal/api/cancel.go:13)
- Calls: `Store.appendEvent`, `nowRFC`
- Tests: `TestCancelQueued`? (internal/runs/source_test.go:101)
