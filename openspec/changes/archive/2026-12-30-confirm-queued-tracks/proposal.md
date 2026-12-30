## Why

A song request is sometimes announced as queued and then never plays. Request Song treats any 2xx from
`POST /me/player/queue` as success, but Spotify documents that response only as "Command received".
When Spotify drops the add, the viewer is told it worked and the cooldowns block a retry.

## What Changes

- After an accepted add, the effect reads `GET /me/player/queue` until the track appears, up to three
  times. If it never does, the request fails with a new `errorReason`, `not-queued`.
- A `not-queued` request leaves no trace in the ledger, so it starts no cooldown.
- When the check cannot give an answer, the add's acceptance stands and the request succeeds.

## Capabilities

### Modified Capabilities
- `song-requests`: adds queue confirmation; `Queue Failure Reporting` covers the new failure.

## Impact

- `src/services/api.ts` (`confirmQueued`), `src/services/ledger.ts` (`record` returns an undo), the
  Request Song effect, and the error text.
- No new OAuth scope: `user-read-playback-state` is already requested.
- A successful request takes about 0.5s longer; a `not-queued` one takes up to about 4s.
