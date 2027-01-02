# Sága's cumulative repository improvement ideas

**Author: Sága | RuneForgeAI Research Skald**

Historical daily review proposals for this repository only. These are research and maintenance suggestions, not approved implementation tasks, completed changes, or test results. Source pins are recorded where the originating report provided them; early editions may not include a pin. Later work may supersede proposals. Zero-idea entries mark the absence of a qualifying new proposal, not an assertion that no improvements exist.

## 2026-12-16

Head `86435fe2`; scope: README and packaging only; implementation not reviewed.

1. gpa-worker: installed wheel smoke with temporary config.
2. gpa-arq-worker: test actionable missing-extra diagnostic without Redis.
3. gpa-mcp: bound stdio smoke test and separate routine status from protocol output.
4. worker variants: share synthetic job contract fixture for result and retry classification.

## 2026-12-17

Source pin not recorded in the originating report.

1. pyproject.toml: test installed worker and MCP entry points with --help from outside the checkout.
2. pyproject.toml: validate minimum and newest supported Python by building a common wheel and comparing import outcomes.
3. pyproject.toml: narrow blanket DeprecationWarning suppression to named dependencies; assert one fixture warning from project code remains visible.
4. pyproject.toml queue extra: add an installed-artifact matrix with the default queue and the optional Redis backend.
5. README architecture: add a local vs split-worker failure-mode table; validate examples with a disposable fixture deployment.
6. README human review flow: publish a fixture showing two contradictory proposals and the reviewer's disposition, useful for docs regression.
7. pyproject.toml: distinguish type-checking source from generated artifacts explicitly; prove CI checks the wheel package paths.
8. README operator flow: record what to expect before and after restarting a worker during pending tasks; verify through a synthetic queue lifecycle.

## 2026-12-18

Source pin not recorded in the originating report.

1. worker.py main: split dependency creation from lifecycle into a named entry seam; check with a local fake worker.
2. worker.py main: add deterministic startup diagnostics for selected worker mode; compare fixtures with distinct supported settings.
3. worker.py main: inject clock for reproducible pending-work latency measurement; exercise a controlled idle-to-ready test.
4. worker.py main: report startup and shutdown events with a shared run ID; verify a fake lifecycle emits paired records.
5. worker.py main: distinguish a normal stop from an initialization failure in exit results; stub both paths.
6. worker.py main: ensure shutdown cleanup executes exactly once on a startup fault after dependencies initialize; use a counting fake.
7. worker.py main: separate metrics initialization from job handling to enable core lifecycle unit tests without a metrics runtime.
8. worker.py main: add an in-memory lifecycle example to the module docs; check it uses the same configuration seam as production.
9. gpa/__init__.py: expose build version through installed package metadata for operator diagnostics; compare editable and wheel metadata fixtures.
10. gpa/__init__.py: add an import-light contract check for processes using only package metadata; assert import performs no worker startup.

## 2026-12-19

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. In pyproject.toml verify each declared extra independently with a minimal import job to catch accidental cross-extra dependencies.
2. From README Run it add a startup-success transcript with platform-neutral expected output; exercise a documented sample on both supported OS families.
3. From README Architecture add one pure-feature example with an in-memory dependency; confirm it can be reused without starting HTTP.

## 2026-12-20

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. pyproject.toml project.scripts: inspect built wheel entry-point targets against callable objects using import-safe stubs so renamed worker or MCP entry points are caught before deployment.
2. pyproject.toml coverage exclusions: publish a list of ignored patterns alongside ordinary aggregate totals so a newly excluded package is visible in review; render a fixture containing an unmatched pattern.
3. README OpenAPI section: put paths and schema totals in generated documentation rather than maintaining counts by hand; compare after adding and removing a synthetic schema.
4. pyproject.toml pytest and wheel sections: run an isolated installed-wheel test collection that does not depend on imports from src in the working checkout; detect a packaging fixture missing a module.

## 2026-12-21

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. pyproject.toml requires-python: establish a scheduled minimum-supported-version job distinct from newest-Python testing, so dependency upgrades cannot silently strand Python 3.12; exercise metadata resolution on both interpreter fixtures.
2. pyproject.toml dependencies: document and generate a package capability summary distinguishing always-available database support from opt-in worker backend; verify against wheel metadata without connecting any service.
3. pyproject.toml project metadata: verify the distributable license metadata against the packaged license file and catch accidental omissions at the release gate; inspect wheel and source artifact text.

## 2026-12-22

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. src/gpa/main.py _configure_logging: replace string-interpolated production JSON lines with a formatter that serializes a field dictionary using JSON escaping; parse a synthetic message containing newline and quotation characters as exactly one event.
2. src/gpa/main.py _RequestIdFilter: make the filter's docstring and behavior align by defining which middleware owns attaching request context, then test a log record inside and outside an independently constructed request.
3. src/gpa/main.py create_app: make build-seal announcement an injectable callback, preserving production output but allowing test instances to have independent deterministic startup logs; construct two offline app fixtures.
4. src/gpa/main.py create_app: move dependency assembly into a documented registry object to make app-owned versus process-owned clients obvious; verify separate mock settings cannot accidentally share a wrong driver in an isolated fixture.
5. src/gpa/main.py create_app: generate a router inclusion manifest from registered route objects at startup in dev tooling; compare that manifest to the frozen contract for a fixture containing an intentionally unregistered route.
6. src/gpa/main.py _configure_logging: preserve explicitly installed test or embedding-host sinks via an opt-in setup mode rather than always replacing root handlers; verify two factory calls neither duplicate records nor discard a supplied sink.
7. src/gpa/main.py create_app: centralize the publicly displayed product name and API version separately from legacy package identifiers so a rebrand does not produce conflicting generated OpenAPI titles; snapshot a local contract without changing imports.

## 2026-12-23

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. src/gpa/deps.py _principal_from_api_key: separate accepted credential last-use accounting from the principal lookup transaction so unrelated pending writes cannot be committed by an authentication helper. Test with a disposable session containing an uncommitted sentinel record.
2. src/gpa/deps.py Principal: make the callers' scope collection immutable once authentication completes, preventing accidental mutation among shared dependent route handlers. Test a mock dependency chain attempting to modify a scope set.
3. src/gpa/deps.py get_principal: document and explicitly test precedence if both credential mechanisms arrive in a request, including an intentionally unmatched secondary credential, so client interoperability is predictable.
4. src/gpa/deps.py get_group_context: factor the shared no-role/private-visibility result into a named helper while preserving the invited-person distinction. Table-test active member, invited member, unrelated principal and missing group with internal fixtures.
5. src/gpa/deps.py require_group_role: validate the declared minimum role at dependency construction, so a programmer typo fails startup or route registration rather than only a later request. Test a legitimate role and a misspelled constant.
6. src/gpa/deps.py Principal.label: enforce mutual exclusivity of person and seat identity fields at construction so audit labels cannot accidentally contain a missing identifier. Unit-test synthetic contradictory inputs.

## 2026-12-24

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. src/gpa/durability.py WriteTracker.attach: track writes by transaction depth so committing or rolling back a nested savepoint does not erase outstanding writes in the outer transaction; test each inner outcome with a disposable database.
2. src/gpa/durability.py WriteTracker.attach: account for ORM bulk DML executed without a flush event, enabling the same commit-before-response guarantee across supported write APIs; test an UPDATE issued through a synthetic session.
3. src/gpa/durability.py track: provide an explicit scope teardown for the context-variable registration, avoiding stale tracker references in reused task contexts; verify independent consecutive request fixtures with cleanup exceptions.
4. src/gpa/db.py get_db: move tracker installation within the session's cleanup region so attach failures cannot leak a session; assert close is called with a fake failing tracker.
5. src/gpa/db.py Database._install_sqlite_pragmas: close the cursor in a finally block and record the negotiated journal mode separately from the requested mode, improving startup diagnostics; test a stub connection that rejects a pragma and one that reports a different journal mode.
6. src/gpa/db.py Database._ensure_sqlite_parent_dir: classify ordinary filesystem SQLite URLs, URI-memory URLs and ordinary memory databases before creating directory paths, preventing surprising folder creation; test the URL parser against a temporary-directory matrix.

## 2026-12-25

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. src/gpa/ratelimit.py TokenBucketLimiter.__init__: reject nonpositive configured rates explicitly so invalid startup values cannot reach refill arithmetic; test zero, negative and valid integer rates.
2. src/gpa/ratelimit.py TokenBucketLimiter.allow: use an injectable monotonic clock for exact refill and retry assertions without sleeps; test a sequence of one-second advances and a fresh bucket.
3. src/gpa/ratelimit.py TokenBucketLimiter.allow: constrain retention of inactive fully replenished buckets with an idle-reaping policy, preserving existing debt during housekeeping; simulate old and recent synthetic principals with a fake clock.
4. src/gpa/ratelimit.py TokenBucketLimiter.allow: make the per-key read/refill/consume sequence atomic for the documented in-process implementation; verify ordinary concurrent independent calls against a small synthetic count budget.
5. src/gpa/ratelimit.py TokenBucketLimiter.allow: use an explicit ceiling of retry duration rather than truncation plus one, preventing an unnecessarily long wait at exact integer boundaries; check an exact and fractional delay.
6. src/gpa/errors.py install_error_handlers _http: retain framework-supplied response headers while mapping the error body, preserving protocol-required method information; verify a harmless unsupported-method request in an isolated app.
7. src/gpa/errors.py AppError: distinguish omitted optional human detail from intentionally empty detail instead of truthiness fallback, and document the choice in response contract tests.
8. src/gpa/errors.py problem_body: add a schema golden fixture for every registered status/code combination, checking code uniqueness and status consistency so registry changes do not silently break client branching.

## 2026-12-26

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. scripts/check_mermaid.py extract_blocks: track enclosing fence type and length rather than treat the first triple backtick inside a longer example fence as the end; check a Markdown example containing nested Mermaid source.
2. scripts/check_mermaid.py extract_blocks: match the complete language info string token so a similarly prefixed language does not produce a phantom diagram; fixture Mermaid, differently named language and empty fences.
3. scripts/check_mermaid.py check_block: retain a lexer distinction between comment delimiters inside quoted labels and real comment tails, avoiding false unterminated quotes; check a quoted literal containing two percent characters and a real trailing comment.
4. scripts/check_mermaid.py iter_markdown: report an explicitly requested file or directory that is absent instead of a misleading successful zero-diagram run; check a mistyped candidate, an intentional empty directory, and a valid document.
5. scripts/check_mermaid.py main: read each document once and reuse the extracted block results for both total and validation, reducing filesystem work and inconsistent counts for concurrently edited docs; use an instrumented reader counting reads.
6. scripts/comment_gate.py _check_prompts: parse exact front-matter key boundaries and nonempty values rather than matching arbitrary occurrences of name or version substrings; check similarly named keys, empty values and valid metadata.
7. scripts/comment_gate.py _check_python_file: count unique physical documentation line positions rather than summing overlapping docstring and comment-like content, keeping ratchet density interpretable; test a multi-line docstring with literal hash-prefixed examples.
8. scripts/comment_gate.py _check_python_file: distinguish malformed UTF-8 from valid replacement characters instead of lossy decoding before AST analysis; test a small invalid-byte fixture and a normal source file.

## 2026-12-27

Default branch `main` at [`86435fe2f021`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/86435fe2f0217e4b72faebeafd3a3e24e891601b); active.

1. scripts/build_file_atlas.py first_commit: check subprocess return status before interpreting an empty history as a generated file, preserving an explicit distinction between unavailable history and no history; stub a Git failure and a genuinely new file.
2. scripts/build_file_atlas.py public_symbols: include annotated top-level uppercase assignments alongside plain ast.Assign nodes to keep the documented API complete; compare small AST fixtures declaring the same constant two ways.
3. scripts/build_file_atlas.py entry: use parsed class assignments for table ownership rather than scanning literal text, avoiding false ownership from comments and supporting either style of string quote; use a synthetic model and its quoted documentation example.
4. scripts/build_file_atlas.py entry: replace substring-only test-name associations with parsed import and identifier references, reporting unqualified textual matches separately; check two unrelated fixture modules with overlapping stems.
5. scripts/build_file_atlas.py main: compare the generated text to the previous artifact before atomically replacing it, eliminating needless file churn and preserving the old atlas on write failure; mock interrupted publication and unchanged output.
6. scripts/build_file_atlas.py main: normalize repository-relative paths with as_posix before layer classification, ensuring the same layer and atlas headings on Windows and Linux; test equivalent Windows/POSIX fixture paths.
7. scripts/make_release_zip.py _zip_info: handle timestamps outside the ZIP format range deliberately and document local timezone sensitivity, improving portability for checked-out historical files; test pre-1980 and supported mock timestamps.
8. scripts/make_release_zip.py _write_sidecar: hash the finished artifact in bounded chunks rather than read the entire archive into RAM, reducing peak release-builder memory without altering digest semantics; compare the hash for several synthetic block boundaries.
9. scripts/make_release_zip.py _tree_files: require archive candidates to be regular files inside the release root and explicitly handle symbolic links, keeping release ownership and membership predictable; test normal files and a benign temporary linked fixture.
10. scripts/build_file_atlas.py first_commit: derive the history map once per invocation rather than launch a Git process per code file, making atlas regeneration cheaper; compare outputs against a tiny local synthetic history and subprocess count.

## 2026-12-28

Default branch `main` at [`14434196f45d`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/14434196f45d7ee24f176e00da48865fc38bc632); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned source modules and cumulative ideas reviewed statically..

1. src/gpa/services/attendance.py mark_attendance: recover the existing row after a concurrent unique-pair insertion rather than returning a database error from an otherwise idempotent operation; fixture two isolated sessions marking one fictional member simultaneously, exactly one record and audit event.
2. src/gpa/services/attendance.py attendance_summary: batch group counts for selected event IDs instead of one count query per event, retaining zero-count events and aggregate-only privacy; compare query count and results across three fictional events.
3. src/gpa/services/budget.py event_budget: separate historical payer label from stable member ID in aggregation so a member rename does not split their paid total; test two fictional labels for one ID plus distinct guest labels; review intended guest grouping.
4. src/gpa/services/budget.py add_cost_line: explicitly diagnose out-of-range cents before database flush using the actual column/backend bounds, without changing allowed refund semantics; exercise integer limits, bool, and valid negative/positive amounts.
5. src/gpa/services/availability.py ranked_availability: eagerly fetch all marks for selected slot IDs and member display records in groups, avoiding repeated per-slot/person queries; verify equal ranking and bounded query count on synthetic slots.
6. src/gpa/services/availability.py mark_slot: make re-marking robust to concurrent inserts using the existing unique constraint, preserving exactly one mark and accurate resulting audit; test two concurrent disposable session operations.
7. src/gpa/services/calendar_views.py _decode_cursor: after decoding JSON, require an actual three-element list of string fields instead of accepting any unpackable object then coercing its members; test three-key object, numeric list, malformed token and valid encoded agenda cursor.

Limitations: Proposal only; no tests executed or code changes. No padding; historical overlap checks applied.

## 2026-12-29

Default branch `main` at [`c65c39f319a0`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/c65c39f319a0ce23dd89da46bb64150aa3f5754e); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: src/gpa/services/calendar_views.py and budget/availability.

1. src/gpa/services/calendar_views.py expand_group: fetch recurrence records for selected visible events in a single batch, preserving subgroup checks before expansion; compare output and query count on five mock events.
2. src/gpa/services/calendar_views.py agenda: normalize decoded cursor timestamps into typed UTC/local comparison values rather than compare raw ISO spelling; test valid equal timestamps with differing fractional precision and a forged malformed cursor.
3. src/gpa/services/calendar_views.py month_grid: ensure grouping uses the documented home-zone date rather than an occurrence's event-zone wall date if these differ; test a fictional event across midnight in two named zones.
4. src/gpa/services/calendar_views.py flyer_view call sites: memoize flyer metadata per event within one projection request, reducing repeated reads across recurrence instances; test repeated event occurrences and exact per-event output.
5. src/gpa/services/calendar_views.py tonight: accept an offset-aware now_utc without replacing its timezone blindly, normalize to UTC first; compare two representations of the same instant.
6. src/gpa/services/calendar_views.py _haversine_km: clamp rounding residue in the intermediate a to [0,1] before square root/arcsine, preserving valid antipodal calculations; verify antipodal and near-identical finite coordinate fixtures.
7. src/gpa/services/calendar_views.py month_grid: validate year/month and timezone at service boundary with typed error rather than raw calendar exceptions; exercise invalid month and legitimate leap-year February.
8. src/gpa/services/calendar_views.py conflicts: precompute host/place/resource keys and use sweep-line overlap candidates instead of revisiting all pairs for overlap-only flags, retaining separate host travel comparisons; compare exact flags with the current algorithm on synthetic windows with touching and overlapping intervals.
9. src/gpa/services/budget.py event_budget: build line and summary queries in one consistent read snapshot, preventing a concurrent cost insertion from appearing only in the totals; check with two disposable DB sessions and synchronized insertion.

Limitations: Static proposal-only; no execution or changes. Limited to inspected source and compared cumulative ledger; no padding.


## 2026-12-30

Default branch `main` at [`22ec9b9009e7`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/22ec9b9009e71b8b2250791cf433a985a523e3c3); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static source sampling at verified default commit: src/gpa/services/availability.py, src/gpa/services/polls.py, src/gpa/services/checklists.py, src/gpa/services/shifts.py. Cumulative SAGA_IDEAS.md read and compared, including prior dated sections. No execution or exhaustive audit.

1. **src/gpa/services/availability.py propose_slot** — Reject mixed aware/naive timestamps explicitly before comparing end and start
   - Payoff: Clear input error instead of comparison exception
   - Check: Offset-aware and mixed-awareness fixture
2. **src/gpa/services/polls.py poll_results** — Aggregate vote counts with GROUP BY instead of materializing all votes
   - Payoff: Bound memory for long polls
   - Check: Compare zero/tied/nonzero counts against current output
3. **src/gpa/services/polls.py apply_winner** — Persist event application and applied_event_id in one unit of work; use durable idempotency key for new event
   - Payoff: Retry cannot mint a duplicate after interrupted write
   - Check: Inject failure between event creation and acknowledgement
4. **src/gpa/services/polls.py apply_winner** — Require a frozen tally or explicitly preview an open poll rather than apply a moving winner
   - Payoff: Avoid organizer unknowingly applying stale outcome
   - Check: Concurrent final vote fixture
5. **src/gpa/services/checklists.py add_role_slots** — Use typed positive bounded slot-count validation before allocating rows
   - Payoff: Avoid accidental very large allocation
   - Check: Boundary and boolean input fixture
6. **src/gpa/services/checklists.py claim_slot** — Compare stable actor identities for seat users whose user_id is null
   - Payoff: Avoid treating distinct seats as same claimant
   - Check: Two seat labels with no user ID
7. **src/gpa/services/checklists.py merged_supplies** — Batch retrieve checklist rows for all events instead of per-event queries
   - Payoff: Bound query count
   - Check: Fixture with 50 events, identical ordering and totals
8. **src/gpa/services/shifts.py gap_report** — Batch retrieve role slots for eligible event IDs
   - Payoff: Avoid N+1 queries while preserving first-opened role ordering
   - Check: Compare statement count and output on 20 events
9. **src/gpa/services/shifts.py gap_report** — Retain timestamp offset when deriving day of week, only attach UTC to naive stored timestamps
   - Payoff: Correct day at timezone boundaries
   - Check: Same instant with differing offsets
10. **src/gpa/services/shifts.py _needs_phrase** — Return explicit structured count and avoid mechanically appending s for irregular nouns
   - Payoff: Readable summaries for arbitrary role names
   - Check: One role, plural irregular and multiword cases



## 2026-12-31

Default branch `main` at [`dfd9844b64d2`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/dfd9844b64d2d1392b1b415f3e7bd92fe908ea96); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/gpa/services/reminders.py rules_for** — Deduplicate identical normalized rule labels and preserve original order.
   - Payoff: Avoid duplicate reminders from repeated settings.
   - Check: Set two identical day-before entries and one morning entry; verify one per distinct rule.
2. **src/gpa/services/reminders.py rules_for** — Reject bool-valued days rather than Python int subclass coercion.
   - Payoff: Makes configuration validation accurately reflect whole days.
   - Check: Compare true, false, integer 1 and 365, and out-of-range values.
3. **src/gpa/services/reminders.py rules_for** — Expose fallback reason in settings preview rather than silently interpreting malformed or empty rules as defaults.
   - Payoff: Helps organizer understand effective schedule before publication.
   - Check: Preview malformed JSON, empty set and explicit valid defaults.
4. **src/gpa/services/reminders.py facts_preserved** — Keep title and changes in a deterministic template section; permit AI elaboration in separate structured prose.
   - Payoff: Preserves factual event changes even when optional wording diverges.
   - Check: Stub draft omitting title/change and verify template facts remain unchanged.
5. **src/gpa/services/reminders.py _format_start** — Inject a locale-independent display formatter or group locale setting rather than relying on process-dependent strftime names.
   - Payoff: Predictable user-facing time across hosts.
   - Check: Compare fixture expected weekday/month strings under two explicitly selected locale adapters.
6. **src/gpa/services/reminders.py _reminder_moment** — Centralize handling of naive persisted UTC and already offset-aware event starts instead of blindly assigning UTC.
   - Payoff: Prevents future storage-adapter migration from shifting send times.
   - Check: Feed equivalent UTC and offset-aware instants and compare on DST-adjacent dates.
7. **src/gpa/services/reminders.py schedule_reminders** — Validate published state and usable future rule moments before invoking optional AI wording.
   - Payoff: Avoids unnecessary model call for past-only schedules.
   - Check: Mock all reminder times past and ensure zero model calls, then compare one pending rule.
8. **src/gpa/services/events.py clone_event** — Add an explicit date-required review marker to the draft if copied original dates are retained.
   - Payoff: Makes it harder to mistake cloned historical schedule for a new confirmed schedule.
   - Check: Clone a past event and verify draft carries date review status until changed.
9. **src/gpa/services/events.py generate_event_image** — Validate returned image and normalized image format before publishing the stored binary asset.
   - Payoff: Avoids orphan storage on ordinary invalid provider output and inconsistent extension.
   - Check: Stub non-image bytes and valid JPEG/PNG; verify storage effects only after validation.
10. **src/gpa/services/events.py generate_event_image** — Use event-local date for the generated prompt instead of UTC calendar date.
   - Payoff: Matches organizer's calendar at day boundaries.
   - Check: Construct event whose local date differs from UTC and inspect prompt through an inert generator stub.

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`3ec1eb6eb9cb`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/3ec1eb6eb9cbb4d37b448efe7938e8a48ba6beb6); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/gpa/services/budget.py event_budget** — Deterministic balance tie breaker: Sort equal amount and display label by stable payer ID with documented missing-ID handling.
   - Payoff: Repeatable summary order.
   - Check: Two invented member IDs sharing label and amount..
2. **src/gpa/services/availability.py propose_slot** — Slot label overflow feedback: Report when input label exceeds established 240-character cap instead of silently trimming its meaning.
   - Payoff: Better meeting planning feedback.
   - Check: Boundary-length labels and whitespace..
3. **src/gpa/services/availability.py ranked_availability** — Include explicit count of unmarked members: Compute eligible members without a mark separately from negative marks, without private calendar access.
   - Payoff: Avoid treating silence as inability.
   - Check: Fixture group with two marked and one unmarked member..
4. **src/gpa/services/budget.py add_cost_line** — Normalize payer display text: Trim whitespace-only payer labels before selecting the caller-default behavior.
   - Payoff: Avoid meaningless guest labels.
   - Check: Blank, space-only and explicit fictional guest labels..
5. **src/gpa/services/attendance.py attendance_summary** — Label empty mean: Represent no considered events explicitly as insufficient sample instead of inferring real zero attendance from zero mean.
   - Payoff: Avoid misleading planning aggregate.
   - Check: Empty and one zero-headcount event..
6. **src/gpa/services/attendance.py attendance_summary** — Validate sample bound: Require positive integer recent with a documented maximum before querying.
   - Payoff: Keeps planning read costs bounded.
   - Check: Synthetic zero, negative and valid recent parameter..
7. **src/gpa/services/calendar_views.py conflicts** — Add interval sweep for overlap-only checks: Group candidate intervals by relevant resource/host/place then compare with bounded sweep rather than every pair; keep travel checks separate.
   - Payoff: Reduce wasted comparisons on large windows.
   - Check: Compare exact conflict-set parity on 100 synthetic events..
8. **src/gpa/services/calendar_views.py conflicts** — Record normalized conflict identity: Represent paired occurrence and conflict kind in stable canonical identifier irrespective of enumeration order.
   - Payoff: Simpler deduplication of warnings across repeated calendar reads.
   - Check: Reverse fixture pair order; compare IDs..
9. **src/gpa/services/attendance.py unmark_attendance** — Offer explicit no-change correction receipt: Distinguish already absent from failed mutation in an opt-in idempotent correction interface.
   - Payoff: Retry-safe ordinary correction workflow.
   - Check: Two corrections on same toy mark, second indicates no change..
10. **src/gpa/services/calendar_views.py conflicts** — Return overlap extent: Attach start and end of actual intersection to overlap flags so organizers can judge its length.
   - Payoff: More actionable scheduling notes.
   - Check: Two overlapping and adjacent fixture events..

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-02

Default branch `main` at [`4ddb27b64872`](https://github.com/hrabanazviking/RuneForgeAI-Samkoma/tree/4ddb27b648725900790daed10a8c85584a9b816d); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **src/gpa/services/checklists.py _normalise_label** — Normalization equivalence golden cases: Define case/space handling for merged supply grouping and lock it with test pairs
   - Payoff: Consistent supply consolidation
   - Check: Two differently capitalized fictional supplies
2. **src/gpa/services/checklists.py merged_supplies** — Contribution breakdown: Expose optional per-event quantities alongside aggregate supply count
   - Payoff: Organizers can trace totals
   - Check: Two events contributing portions of same supply
3. **src/gpa/services/shifts.py _group_of** — Exact group counters: Check total, claimed and missing partition invariants on grouped roles
   - Payoff: Reliable staffing summaries
   - Check: Mixed two-role slots with one open
4. **src/gpa/services/shifts.py shift_groups** — Stable tie handling: Add explicit secondary ID ordering where timestamps tie
   - Payoff: Consistent repeated displays
   - Check: Same-time fictional role-slot groups
5. **src/gpa/services/shifts.py gap_report** — Empty reason states: Distinguish no matching events from matching events fully staffed
   - Payoff: Avoid misleading empty report
   - Check: Empty and fully staffed synthetic schedules
6. **src/gpa/services/reminders.py rule_label** — Human-readable plural consistency: Test singular and plural day labels alongside same-day cases
   - Payoff: Readable reminder controls
   - Check: Table of fictional rule settings
7. **src/gpa/services/reminders.py _bring_items** — Deterministic checklist preview: Retain documented checklist order and show duplicated requested supplies distinctly from deduped summary
   - Payoff: Organizer can verify reminder text
   - Check: Mock repeated supply names
8. **src/gpa/services/reminders.py _changes_since** — Window boundary test: Use injectable reference time and verify adjacent old/new revisions
   - Payoff: Reliable recent-change section
   - Check: Fixed clock and two fixture edits
9. **src/gpa/services/reminders.py template_body** — Missing-place fixture: Explicitly verify missing venue and optional notes do not produce contradictory placeholder copy
   - Payoff: Clear reminder preview
   - Check: Mock minimal facts dictionary
10. **src/gpa/services/reminders.py schedule_reminders** — Identical timing receipt: Distinguish same scheduled instant with different rule labels and document whether these are combined
   - Payoff: Avoid redundant notifications
   - Check: Two synthetic rules with equal timestamp

Coverage note: 10 qualifying public proposals; bounded sample, no code changes or tests executed.
