# v0.9.2a — Compound Architect

Accepted v0.9.2 preview copied without storage migration. Structured add/remove compound rows in My Product retain existing name/amount/unit schema and version history. Canonical alias duplicate detection, compatible nutrient unit validation, omega-3 hierarchy checks, bidirectional vitamin D IU conversion. Elemental mineral amounts require label transcription; salt mass is not converted. Formulation/strain names remain free text; no inferred vitamin A/E or folate activity conversions. Existing snapshots untouched; recalculated records with invalid compositions are flagged. Nine isolated assertions and combined syntax of 34 scripts passed. No browser testing or deployment. Source attribution, duplicate linking, safety thresholds and 388 scientific fields remain outstanding.

# v0.9.2 — Supplement Nutritional Intelligence (technical preview)
Built from v0.9.1b. Adds label-based compound calculations, compatible serving conversions, vitamin D IU conversion, saved nutritional snapshots, explicit duplicate exclusion, combined recorded totals and extended compound display. Manual macros remain authoritative. No automatic new safety alerts: reference verification pending. Existing product text editor retained and expanded units; not a new row-based editor. Legacy consumption without a nutrition snapshot remains unknown until explicitly reviewed and saved. Food/beverage attribution remains in existing views; complete per-nutrient source breakdown, automatic duplicate linking, complete extended beverage compound accounting and comprehensive safety engine remain outstanding. No integrated browser tests or deployment. 34 scripts combined syntax checked; eight isolated assertions passed. Scientific backlog unchanged.

# v0.9.1b — Ritual Assignment Refinement

Codex profile form requires explicit Morning, Performance or Evening selection when adding a supplement. Existing active supplements can move all current administrations to a selected group, preserving slot IDs, times, weekdays, planned doses and product associations. If no slots exist, assignment creates one default daily slot without a dose. Membership and schedule saved atomically using rtCommit; previous dates and consumption records untouched. Same-day schedule changes apply to the whole day as before. No browser testing or deployment. Scientific backlog retained.

# v0.9.1a — Ritual Selector
Single native dropdown in Daily Rituals and Daily Ledger, with per-group completion counts and overall count. Morning default; independent in-memory selection retained across renders. Switching hides panels without rebuilding forms, preserving unsaved inputs during switching only. No data schema or scheduling logic changes. Source-level validation only; no browser testing or deployment. Prior acceptance and scientific backlog remain open.

# v0.9.1 — The Ritual Schedule

Built from accepted v0.9.0e1 preview. Adds effective-dated per-profile schedules, editable ritual group/time/weekdays, multiple administrations, planned and actual quantities/units, configured product selection, status and timestamps, product/schedule snapshots and correction history. Legacy completion and dose fields remain intact and are read as base administration fallback. Foundation, Ledger, consistency and Chronicle use administration-level records. Default timing is illustrative; no personal doses assigned. Same-day latest schedule governs adherence, removed records remain visible. Missed status is derived for past unrecorded slots. Product units are free text; no automatic serving conversion or nutrient accounting yet. Historical schedule changes are date-effective, not time-effective. No reminders or browser testing. Eight isolated assertions and combined syntax check of 33 scripts passed. All scientific backlog retained (388 fields outstanding). Public demo local storage only. No deployment.

# v0.9.0e1 — reconstructed research integration (partial)

39 profiles, 546 tracked fields; 158 populated with recovered summary/metadata, 388 not recovered. Not a comprehensive verification. PDF summary used; original JSON inaccessible. No independent source re-review, no storage changes, no deployment or browser testing. Existing regimen and product code retained.

# v0.9.0e — Scientific Reference Refinement (partial)

Targeted NCCIH review of ashwagandha, rhodiola and turmeric/curcumin. Updated evidence, safety, administration uncertainty and direct references. Other 36 profiles retained; full audit outstanding for all 39. NIH ODS pages inaccessible during this review. No personal doses assigned. No storage or regimen changes. No browser testing or deployment.

# v0.9.0d2 — The Regimen Synchronization
Built from accepted v0.9.0d1. Dynamic daily completion, ledger, Foundation and consistency use shared regimen membership. Chronicle retains all recorded profile completions. Legacy ritual0–2 and dose0–2 keys retained. New profile keys use stable IDs. Changes effective on local current date, same-day latest membership governs adherence; prior records remain visible. Pre-release historical dates assume original three, because historical membership was not recorded. Current configured product names are shown by profile, not immutable product consumption snapshots. Dose remains free text; structured scheduling and nutritional integration remain future work. No external deployment or browser test. Combined syntax and isolated assertions performed.

## v0.9.2b — Unified Nutritional Intelligence (incremental refinement)
User accepted all 18 v0.9.2a checks. Adds expandable source breakdown for all 31 nutrients in existing nutritional intelligence views, separate adjustment subtotals, and beverage/supplement extended compound subtotals using stored snapshots. Manual macros remain authoritative. Existing explicit duplicate exclusion retained; automatic linking, food extended compounds, new beverage compound capture, source-specific longitudinal charts and safety verification remain outstanding. No migration or deployment. 35 scripts combined syntax checked; seven isolated source assertions passed. Browser acceptance pending. All prior scientific audit files retained.

# v0.9.2c — Safety Register (limited preview)
Four NIH ODS sourced US adult 19–50 ULs: D, zinc, iron, magnesium. Known subtotal screening only, magnesium supplement-only subtotal excludes food; medications and beverage supplements not fully captured. No safety clearance or interaction assessment. Other thresholds remain outstanding. No storage migration. 36 scripts combined syntax and five isolated assertions passed. No browser testing or deployment. All prior backlog retained.
