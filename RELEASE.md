# v0.9.1 — The Ritual Schedule

Built from accepted v0.9.0e1 preview. Adds effective-dated per-profile schedules, editable ritual group/time/weekdays, multiple administrations, planned and actual quantities/units, configured product selection, status and timestamps, product/schedule snapshots and correction history. Legacy completion and dose fields remain intact and are read as base administration fallback. Foundation, Ledger, consistency and Chronicle use administration-level records. Default timing is illustrative; no personal doses assigned. Same-day latest schedule governs adherence, removed records remain visible. Missed status is derived for past unrecorded slots. Product units are free text; no automatic serving conversion or nutrient accounting yet. Historical schedule changes are date-effective, not time-effective. No reminders or browser testing. Eight isolated assertions and combined syntax check of 33 scripts passed. All scientific backlog retained (388 fields outstanding). Public demo local storage only. No deployment.

# v0.9.0e1 — reconstructed research integration (partial)

39 profiles, 546 tracked fields; 158 populated with recovered summary/metadata, 388 not recovered. Not a comprehensive verification. PDF summary used; original JSON inaccessible. No independent source re-review, no storage changes, no deployment or browser testing. Existing regimen and product code retained.

# v0.9.0e — Scientific Reference Refinement (partial)

Targeted NCCIH review of ashwagandha, rhodiola and turmeric/curcumin. Updated evidence, safety, administration uncertainty and direct references. Other 36 profiles retained; full audit outstanding for all 39. NIH ODS pages inaccessible during this review. No personal doses assigned. No storage or regimen changes. No browser testing or deployment.

# v0.9.0d2 — The Regimen Synchronization
Built from accepted v0.9.0d1. Dynamic daily completion, ledger, Foundation and consistency use shared regimen membership. Chronicle retains all recorded profile completions. Legacy ritual0–2 and dose0–2 keys retained. New profile keys use stable IDs. Changes effective on local current date, same-day latest membership governs adherence; prior records remain visible. Pre-release historical dates assume original three, because historical membership was not recorded. Current configured product names are shown by profile, not immutable product consumption snapshots. Dose remains free text; structured scheduling and nutritional integration remain future work. No external deployment or browser test. Combined syntax and isolated assertions performed.
