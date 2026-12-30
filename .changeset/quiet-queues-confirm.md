---
"firebot-script-music-to-my-ears": minor
---

Confirm a requested song really landed in the Spotify queue before reporting success. Spotify
answers a queue request with "command received", which is not a promise that the track was added, so
a request could be announced as queued and then never play.

Request Song now reads the queue back and, if the track never appears, fails with the new
`errorReason` `not-queued` (with matching `errorText`) and starts no cooldowns, so the viewer can try
again. The check adds about half a second to a normal request and up to about four seconds to one
that fails. If the queue can't be read, or is too long for Spotify to show in full, the request is
still reported as queued.
