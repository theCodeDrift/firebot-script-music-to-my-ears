## Decisions

- **Presence, not a before/after diff.** A track already coming up in the playlist counts as
  confirmed. The viewer will hear it, and a diff would cost another read and break when the playing
  track changes between reads.
- **No automatic re-add.** A late first add would then play twice. The viewer can retry instead.
- **Uncertain means success.** A false failure refunds a song that then plays. An unreadable queue is
  therefore `unverified`. So is a full page (20 items, observed rather than documented) whose last item
  is one of our requests, because explicitly queued items come before playlist items. A full page alone
  is not enough, since a playlist nearly always fills it.
- **Record first, undo on failure.** Recording only after confirming would open a window of seconds in
  which a duplicate request passes the cooldowns.
- **Match on URI, or title plus primary artist id.** Spotify may substitute another release's URI.

## Risks

- A track added more than 20 deep behind items the streamer queued by hand is reported `not-queued`,
  because the script cannot tell those items from playlist ones.
- A track that enters the queue and is later skipped by the player still reports success.
