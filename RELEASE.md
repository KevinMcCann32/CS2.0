# v0.8.4 — Beverage Rotation & Provisioning
Baseline: accepted v0.8.3. Additional stable-ID beverage slots supplement legacy Juice and Shake. All four chapters, weekly inheritance, daily overrides, shared grocery and nutrient forecasts, fresh preparation checklists, known estimated weekly beverage ingredient cost, rotation copy and before/after snapshots. Planned consumption optionally uses an applied measured yield for matching recipe version and planned multiplier. Existing records retained. No external deployment.

Changed: index.html, provisioner.js, weekly.js, style.css, RELEASE.md; added rotation.js.

Validation: all JS syntax checks; seven targeted Node assertions for slot expansion, legacy entries, weekend override, exclusion, seven-day expansion, slot independence and measured yield lookup. Browser/mobile/persistence and full regression pending.

Limitations: exact name/unit grocery matching, partial cost estimates, no actual purchase allocation, no cumulative batch depletion or cross-entry duplicate detection, manual fallback uses planned fraction. Existing nutritional gaps (non-citrus extraction, protein labels, household conversions, added sugars, caffeine coverage, complete audit), hydration preferences, sweat analysis, supplement integration, historical integrity, private infrastructure and all previous outstanding requirements remain active. No prepared meal inventory reintroduced.
