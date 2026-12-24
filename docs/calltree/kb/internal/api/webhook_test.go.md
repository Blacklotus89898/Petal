---
generated_by: calltree
---
# Petal · internal/api/webhook_test.go

## newTestMux
Petal · `internal/api/webhook_test.go:18` · go
- Calls: `Open` (internal/runs/store.go:90), `Register` (internal/api/api.go:69)
- Tests: `TestCreateRunTriggerKinds` (internal/api/api_test.go:65), `TestCreateScheduleValidatesCron` (internal/api/schedules_test.go:10), `TestListAndDeleteSchedule` (internal/api/schedules_test.go:35), `TestListRunsFilters` (internal/api/api_test.go:113), `TestMutatingEndpointsRequireToken` (internal/api/api_test.go:15), `TestWebhookDisabledWithoutToken` (internal/api/webhook_test.go:99), `TestWebhookRejectsBadSignature` (internal/api/webhook_test.go:87), `TestWebhookTriggerCreatesRun` (internal/api/webhook_test.go:49), `TestWebhookTriggerDedupesSameSHA` (internal/api/webhook_test.go:70)
- Libraries: context, net, path

## authed
Petal · `internal/api/webhook_test.go:34` · go
- Tests: `TestCreateRunTriggerKinds` (internal/api/api_test.go:65), `TestCreateRunValidatesPipelineAgainstCatalog` (internal/api/api_test.go:97), `TestCreateScheduleValidatesCron` (internal/api/schedules_test.go:10), `TestListAndDeleteSchedule` (internal/api/schedules_test.go:35), `TestListRunsFilters` (internal/api/api_test.go:113)

## signedRequest
Petal · `internal/api/webhook_test.go:39` · go
- Tests: `TestWebhookDisabledWithoutToken` (internal/api/webhook_test.go:99), `TestWebhookRejectsBadSignature` (internal/api/webhook_test.go:87), `TestWebhookTriggerCreatesRun` (internal/api/webhook_test.go:49), `TestWebhookTriggerDedupesSameSHA` (internal/api/webhook_test.go:70)
- Libraries: bytes, crypto, encoding, net

## TestWebhookTriggerCreatesRun
Petal · `internal/api/webhook_test.go:49` · go
- Calls: `newTestMux`, `signedRequest`
- Libraries: encoding, net

## TestWebhookTriggerDedupesSameSHA
Petal · `internal/api/webhook_test.go:70` · go
- Calls: `newTestMux`, `signedRequest`
- Libraries: encoding, net

## TestWebhookRejectsBadSignature
Petal · `internal/api/webhook_test.go:87` · go
- Calls: `newTestMux`, `signedRequest`
- Libraries: net

## TestWebhookDisabledWithoutToken
Petal · `internal/api/webhook_test.go:99` · go
- Calls: `newTestMux`, `signedRequest`
- Libraries: net
