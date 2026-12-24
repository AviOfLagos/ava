# Quality checklist

Run it against every change that alters behaviour: when building it, and again
when reviewing it. Answer each line **pass**, **fail** or **n/a**, from the code
or from the running app. A line you did not check is **unchecked**, never pass.

## State

- [ ] One source of truth: nothing stored that can be derived.
- [ ] After a write, every view of that data updates.
- [ ] Refresh, back and a shared link land in the same place.
- [ ] A slow earlier response cannot overwrite a newer one.
- [ ] Signing out or switching account clears the previous user's data.

## Screens

- [ ] Empty: says why, and offers the next action.
- [ ] "No results" for a search or filter differs from "nothing yet".
- [ ] Loading: visible, and never flashes the empty state first.
- [ ] Error: says what failed, keeps what was typed, offers a retry.
- [ ] Long text, many rows and a narrow screen still work.

## Writes

- [ ] Idempotent: a double click, retry or redelivered webhook acts once.
- [ ] Submit is disabled while in flight.
- [ ] Two people editing at once cannot silently lose one edit.
- [ ] A multi-step write fully happens or leaves nothing behind.
- [ ] A failed optimistic update is rolled back and said.

## Edges

- [ ] Input is validated on the server, not only in the form.
- [ ] Another owner's record is refused, with a test proving it.
- [ ] Lists are paginated and public actions rate limited.
- [ ] Offline or timed out is reported, never shown as success.
- [ ] Failures are logged with enough to find the request.
