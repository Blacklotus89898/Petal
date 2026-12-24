---
generated_by: calltree
---
# Petal · internal/notify/notify.go

## New
Petal · `internal/notify/notify.go:35` · go
- Called by: `main` (main.go:34)
- Tests: `TestCanceledIsSilentAndNilIsSafe` (internal/notify/notify_test.go:68), `TestFailedRunNotifiesWithLink` (internal/notify/notify_test.go:36), `TestServerErrorIsSwallowed` (internal/notify/notify_test.go:78), `TestSuccessOnlyWhenOptedIn` (internal/notify/notify_test.go:50)
- Libraries: strings

## Notifier.RunFinished
Petal · `internal/notify/notify.go:48` · go
- Called by: `main`? (main.go:34)
- Calls: `FormatOutput`, `Notifier.post`
- Tests: `TestCanceledIsSilentAndNilIsSafe`? (internal/notify/notify_test.go:68), `TestFailedRunNotifiesWithLink`? (internal/notify/notify_test.go:36), `TestSuccessOnlyWhenOptedIn`? (internal/notify/notify_test.go:50)
- Libraries: strings

## Notifier.post
Petal · `internal/notify/notify.go:72` · go
- Called by: `Notifier.RunFinished` (internal/notify/notify.go:48)
- Calls: `asciiOnly`, `truncate`
- Libraries: context, io, net, strings

## truncate
Petal · `internal/notify/notify.go:107` · go
- Called by: `Notifier.post` (internal/notify/notify.go:72)
- Tests: `TestTruncateKeepsFenceAndUTF8` (internal/notify/notify_test.go:86)
- Libraries: strings, unicode

## asciiOnly
Petal · `internal/notify/notify.go:123` · go
- Called by: `Notifier.post` (internal/notify/notify.go:72)

## FormatOutput
Petal · `internal/notify/notify.go:138` · go
- Called by: `Notifier.RunFinished` (internal/notify/notify.go:48)
- Tests: `TestFormatOutput` (internal/notify/notify_test.go:97)
- Libraries: encoding, sort, strings
