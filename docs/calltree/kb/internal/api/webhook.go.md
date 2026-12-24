---
generated_by: calltree
---
# Petal · internal/api/webhook.go

## Server.handleGitHubTrigger
Petal · `internal/api/webhook.go:31` · go
- Calls: `verifyHMAC`, `writeError` (internal/api/api.go:248), `writeJSON` (internal/api/api.go:242)
- Guessed: `Store.Enqueue`? (internal/runs/store.go:144), `Store.Get`? (internal/runs/store.go:232), `Store.SetGitSHA`? (internal/runs/store.go:226)
- Libraries: encoding, io, net

## verifyHMAC
Petal · `internal/api/webhook.go:78` · go
- Called by: `Server.handleGitHubTrigger` (internal/api/webhook.go:31)
- Libraries: crypto, encoding
