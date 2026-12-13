## Lightweight, Efficient and Non-Intrusive Behaviour

Foo Scrobbler is designed to remain effectively invisible during normal operation. It does not alter playback behavior, timing, or metadata flow beyond what is strictly required for scrobbling.

There are no background services, helper applications, or persistent UI elements. The component exists entirely within foobar2000’s process and follows its lifecycle exactly.

### Playback Safety

All playback-related callbacks are treated as read-only observation points.

- No network requests are performed from playback callbacks
- No blocking operations are executed on playback-related threads
- No additional latency is introduced into the audio pipeline

All time-consuming or failure-prone operations are deferred and handled asynchronously.

### Threading Discipline

The component uses a bounded and predictable threading model.

- No detached or fire-and-forget threads
- No unbounded thread creation
- No busy-waiting or polling loops

Each service uses at most one worker thread; the statistics window uses one more, joined at shutdown.

Background work is scheduled only in response to explicit events. When idle, the component consumes no CPU time.

### Network Restraint

Network activity is strictly demand-driven.

- No periodic polling
- No keep-alive traffic
- No speculative retries

Requests are issued only when a submission is eligible and permitted. On failure, retries are deferred and rate-limited according to internal backoff rules.

### Shutdown and Failure Behaviour

On application shutdown or component unload:

- Pending work is safely terminated
- No blocking shutdown hooks are executed
- No background threads outlive the component

Unexpected termination does not corrupt cached data or cause duplicate submissions on restart.

---

## Abstract - Modular Design

Foo Scrobbler is built from a small number of clearly separated parts, each responsible for one job only. This keeps behavior predictable and makes problems easier to isolate and recover from when something goes wrong.

![Foo Scrobbler Architecture](diagrams/arch.svg)

Rather than acting as a single monolithic system, the component behaves as a set of cooperating pieces with clear boundaries between playback tracking, user interaction, network communication, and data storage.

### Clear Separation of Responsibilities

Different aspects of scrobbling are handled independently:

- Playback is observed and tracked without affecting audio output
- User commands and preferences control behavior explicitly
- Communication with Last.fm and ListenBrainz is isolated from playback logic
- Pending scrobbles are stored safely until submission succeeds
- Background work and retries are handled in a controlled way

Because each part has a single responsibility, changes or failures in one area do not cascade into others.

### One-Way, Predictable Data Flow

![Foo Scrobbler Data Flow](diagrams/flow.svg)

Information moves through the component in a single, well-defined direction:

1. Playback events update internal tracking state
2. Tracks that become eligible are recorded as submission entries in each authenticated service's queue
3. These entries are submitted to each service
4. Local storage is updated when pending scrobbles are cached and again after successful submission to remove or reconcile stored entries

Network or storage state never feeds back into playback behavior.

### Metadata Pipelines

How metadata is handled depends on where the track comes from. Local files and network streams are processed by two separate pipelines, each applying its own ordered sequence of reading, cleaning, and filtering before a track becomes eligible for submission. The source is determined once, at the start of playback, from the URL scheme, and is not reconsidered while the track plays.

![Foo Scrobbler Metadata Pipelines](diagrams/metadata_activity.svg)

The order of these stages is deliberate. Metadata is read and normalised first, exclusion rules are applied next, and only a track that passes every stage is sent as a Now Playing update or recorded as a queued scrobble. A few stages belong to a single path: combined-title splitting and the per-file opt-out tag apply only to local files, while station-branding detection and update de-duplication apply only to streams. Despite these differences, both paths converge on the same submission queue.

### Failures Stay Contained

Errors are handled where they occur and do not leak into unrelated parts of the system:

- Network issues do not interrupt playback tracking
- Authentication problems do not damage cached data
- Storage issues do not block playback or menu interaction
- Failures of one service do not affect the other

Each part can pause, fail, or recover independently without forcing a full reset or requiring user intervention.

### Predictable and Inspectable Behavior

All internal state changes are explicit and event-driven.

State transitions occur only in response to:
- Playback boundaries
- User commands
- Explicit network responses

There are no hidden behavioural modes, and no timer-driven playback logic. Time-based scheduling is used only for bounded retry and cache-drain control.

---

## Network Error Handling

Network interaction is treated as an unreliable external dependency.  
Failures are expected, classified, and handled explicitly without affecting playback, UI responsiveness, or internal state consistency.

![Foo Scrobbler Network Errors](diagrams/error.svg)

Network errors never alter playback tracking, timing, or eligibility logic.

### Authentication Failures

Authentication errors are treated as a hard stop.

When credentials are invalid, expired, or revoked:

- All scrobble submission to that service halts immediately
- Cached scrobbles are preserved without modification
- Now Playing updates are suppressed entirely
- No retry attempts are made using invalid credentials

The component does not attempt to refresh or repair credentials automatically.  
Recovery occurs only after the user successfully completes re-authentication via Preferences → Tools → Foo Scrobbler → Services. ListenBrainz **401** responses are handled the same way.

### Transport and Network Failures

Transient network failures such as connection errors, timeouts, or unreachable hosts are handled conservatively:

- The current submission attempt is aborted
- The affected scrobble remains cached
- No further submissions are attempted in the same cycle

Playback tracking continues uninterrupted while network activity is paused. 

If Last.fm returns **error 29** (rate limit exceeded), Foo Scrobbler enters a **queue cooldown** state. During this period, cached scrobbles are retained but submission is temporarily throttled to reduce repeated failures and avoid aggressive retry behaviour. Once the cooldown window expires, submission may resume on the next eligible drain opportunity. ListenBrainz **429** responses are handled the same way.

Last.fm errors **8**, **10**, **11**, **16**, **26**, and **33** are treated as temporary, and cached scrobbles are kept. For **10** and **26** (API key rejected), the Services tab shows it.

This behaviour affects only outbound submission. It does not interrupt playback observation, eligibility tracking, or local cache preservation.

### Unclassified API responses (bounded retry, then discard)

- Some Last.fm responses contain valid JSON and an API error code that is not mapped to a specific handling category (anything other than the known handled cases like invalid session and selected temporary conditions); these are treated as “unclassified” results (internally treated as `OTHER_ERROR`).
- For ListenBrainz, any **4xx** response other than **401** and **429** is unclassified; **5xx** responses are temporary.
- For cached scrobbles, retries follow the normal backoff policy, but are bounded by a small fixed ceiling:
  - The queue entry is discarded after 5 consecutive unclassified responses for that same scrobble.
  - This prevents endless retry loops when Last.fm or ListenBrainz repeatedly returns the same unclassified response, or when API changes / undocumented conditions are encountered.
- If a later attempt returns a temporary or transport-level failure, the “unclassified” streak is reset (so transient network issues do not push an entry toward discard).
- Applies to persistently queued scrobbles only; Now Playing remains best-effort and non-persistent.
- Logs indicate discard after repeated unclassified responses, including the counter.

### Backoff and Retry Discipline

Retries are bounded, state-driven, and rate-aware.

- Retry attempts use linear backoff with an upper time cap
- Only one submission attempt per service is active at a time
- Failures immediately pause further drain activity for that service
- Retries are additionally bounded when Last.fm or ListenBrainz repeatedly returns unclassified API responses for a specific queued scrobble.

There are no aggressive retry loops, retry storms, or parallel submission attempts to the same service.

### Recovery Conditions

Submission resumes only in response to explicit recovery events:

- Successful re-authentication
- Explicit user action (resuming scrobbling)
- Restoration of network availability during a scheduled drain opportunity

There are no background probes, heartbeat timers, or speculative retries.

### Failure Isolation Guarantees

Network and authentication failures are isolated from the rest of the component:

- Playback behavior is unchanged
- UI state remains stable and responsive
- Cached data is not corrupted or reordered

Failures do not cascade into unrelated subsystems and do not require application restart or manual cleanup.
