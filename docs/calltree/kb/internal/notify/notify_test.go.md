---
generated_by: calltree
---
# Petal · internal/notify/notify_test.go

## fakeNtfy
Petal · `internal/notify/notify_test.go:19` · go
- Tests: `TestCanceledIsSilentAndNilIsSafe` (internal/notify/notify_test.go:68), `TestFailedRunNotifiesWithLink` (internal/notify/notify_test.go:36), `TestServerErrorIsSwallowed` (internal/notify/notify_test.go:78), `TestSuccessOnlyWhenOptedIn` (internal/notify/notify_test.go:50)
- Libraries: io, net

## TestFailedRunNotifiesWithLink
Petal · `internal/notify/notify_test.go:36` · go
- Calls: `New` (internal/notify/notify.go:35), `fakeNtfy`
- Guessed: `Notifier.RunFinished`? (internal/notify/notify.go:48), `Store.Get`? (internal/runs/store.go:232)
- Libraries: context, strings

## TestSuccessOnlyWhenOptedIn
Petal · `internal/notify/notify_test.go:50` · go
- Calls: `New` (internal/notify/notify.go:35), `fakeNtfy`
- Guessed: `Notifier.RunFinished`? (internal/notify/notify.go:48), `Store.Get`? (internal/runs/store.go:232)
- Libraries: context, strings

## TestCanceledIsSilentAndNilIsSafe
Petal · `internal/notify/notify_test.go:68` · go
- Calls: `New` (internal/notify/notify.go:35), `fakeNtfy`
- Guessed: `Notifier.RunFinished`? (internal/notify/notify.go:48)
- Libraries: context

## TestServerErrorIsSwallowed
Petal · `internal/notify/notify_test.go:78` · go
- Calls: `New` (internal/notify/notify.go:35), `fakeNtfy`
- Libraries: context

## TestTruncateKeepsFenceAndUTF8
Petal · `internal/notify/notify_test.go:86` · go
- Calls: `truncate` (internal/notify/notify.go:107)
- Libraries: strings

## TestFormatOutput
Petal · `internal/notify/notify_test.go:97` · go
- Calls: `FormatOutput` (internal/notify/notify.go:138)
