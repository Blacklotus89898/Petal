---
generated_by: calltree
---
# Petal · internal/api/api_test.go

## TestMutatingEndpointsRequireToken
Petal · `internal/api/api_test.go:15` · go
- Calls: `newTestMux` (internal/api/webhook_test.go:18)
- Libraries: net, strings

## TestMutatingEndpointsDisabledWithoutConfiguredToken
Petal · `internal/api/api_test.go:47` · go
- Calls: `Open` (internal/runs/store.go:90), `Register` (internal/api/api.go:69)
- Libraries: context, net, path, strings

## TestCreateRunTriggerKinds
Petal · `internal/api/api_test.go:65` · go
- Calls: `authed` (internal/api/webhook_test.go:34), `newTestMux` (internal/api/webhook_test.go:18)
- Libraries: encoding, net, strings

## TestCreateRunValidatesPipelineAgainstCatalog
Petal · `internal/api/api_test.go:97` · go
- Calls: `authed` (internal/api/webhook_test.go:34), `newCatalogTestMux` (internal/api/pipelines_test.go:15)
- Libraries: net, strings

## TestListRunsFilters
Petal · `internal/api/api_test.go:113` · go
- Calls: `authed` (internal/api/webhook_test.go:34), `newTestMux` (internal/api/webhook_test.go:18)
- Libraries: encoding, net, strings
