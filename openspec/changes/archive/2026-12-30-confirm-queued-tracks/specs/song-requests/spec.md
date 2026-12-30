## ADDED Requirements

### Requirement: Queue Confirmation
After Spotify accepts a queue request, the Request Song effect SHALL read the playback queue back
before reporting success. The track SHALL count as confirmed when it is the currently playing item or
an upcoming item, matched by URI or by identical title and primary artist id. An absent track SHALL be
looked for again, up to three reads in total. The effect SHALL NOT add the track a second time.

When the check is inconclusive, the effect SHALL report success. It is inconclusive when the queue
cannot be read, or when a full page of upcoming items ends on a track recorded in the ledger.

#### Scenario: Track appears in the queue
- **WHEN** a read shows the track as playing or upcoming
- **THEN** the effect outputs `success: true` without further reads

#### Scenario: Queue is slow to update
- **WHEN** the first read does not show the track and a later one does
- **THEN** the effect outputs `success: true`

#### Scenario: Track never appears
- **WHEN** three reads succeed and none shows the track
- **THEN** the effect outputs `success: false` and `errorReason: not-queued`

#### Scenario: Queue cannot be read
- **WHEN** reading the queue fails
- **THEN** the effect outputs `success: true` and logs a warning

#### Scenario: Queue is longer than Spotify reports
- **WHEN** the track is absent from a full page whose last item is a recorded request
- **THEN** the effect outputs `success: true`

## MODIFIED Requirements

### Requirement: Queue Failure Reporting
When moderation passes but the track cannot be queued, the Request Song effect SHALL report the
failure without leaving the track recorded in the ledger. The track SHALL be recorded while its
confirmation is pending, so that concurrent requests observe its cooldowns, and the record SHALL be
undone if the track is found missing. Undoing SHALL restore the entries it replaced and SHALL NOT
disturb entries written since.

#### Scenario: No active device or not Premium
- **WHEN** moderation passes but no active device is available, or the account is not Premium
- **THEN** the effect outputs `success: false` and `errorReason` of `no-active-device` or `not-premium`
- **AND** nothing is written to the ledger

#### Scenario: Missing track starts no cooldown
- **WHEN** a request fails with `errorReason: not-queued`
- **THEN** the same track can be requested again immediately

#### Scenario: Duplicate request during confirmation
- **WHEN** a track is requested again while its first request is still being confirmed
- **THEN** the second request is subject to the cooldowns the first one started
