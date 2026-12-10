## Hi, I'm Pulkit 👋

## Projects I contributed to

### [Yojana Sahayak](https://github.com/CPTECH47/yojana-sahayak)
**Data and source verification · 17 authored commits touching 23 distinct file paths** in [PR #5](https://github.com/CPTECH47/yojana-sahayak/pull/5) (open, not merged).

- Audited three pilot sources for the bilingual government-scheme assistant. Verified the stored PM-KISAN PDF hash and logged differences in the PIB source hashes for follow-up.
- Reviewed candidate material for PMUY, PMFBY, PMMVY and PM-JAY. Documented excerpts, eligibility evidence, fictional test cases, and open review questions without treating candidate sources as approved.
- Added scripts to extract and verify PIB snapshots, and updated the corpus manifest and passages to record source evidence and suppress an expired deadline.
- Wrote the data-team handoff, keeping verified evidence separate from unresolved questions and integration work.

<details>
<summary>Files changed in my commits (23)</summary>

- `corpus/APPLICATION_GUIDANCE_RESEARCH.md`
- `corpus/OCCUPATION_CANDIDATES.md`
- `corpus/PILOT_CANDIDATES.md`
- `corpus/SOURCE_REVIEW.md`
- `corpus/manifest.json`
- `corpus/passages.json`
- `corpus/source-candidates/APPLICATION_GUIDANCE_EVIDENCE.md`
- `corpus/source-candidates/CAPTAIN_RECONCILIATION.md`
- `corpus/source-candidates/PMMVY_PMJAY_AUDIT.md`
- `corpus/source-candidates/README.md`
- `corpus/source-candidates/pib-shared/.gitattributes`
- `corpus/source-candidates/pib-shared/README.md`
- `corpus/source-candidates/pib-shared/build_excerpts.py`
- `corpus/source-candidates/pib-shared/candidate-records.json`
- `corpus/source-candidates/pib-shared/extract_article_snapshots.mjs`
- `corpus/source-candidates/pib-shared/pib-pmjay-cabinet-2024.txt`
- `corpus/source-candidates/pib-shared/pib-pmmvy-2026.txt`
- `corpus/source-candidates/pib-shared/pib-vay-vandana-2026.txt`
- `corpus/source-candidates/pib-shared/snapshots/pib-pmjay-cabinet-2024.txt`
- `corpus/source-candidates/pib-shared/snapshots/pib-pmmvy-2026.txt`
- `corpus/source-candidates/pib-shared/snapshots/pib-vay-vandana-2026.txt`
- `corpus/source-candidates/pib-shared/verify_snapshots.mjs`
- `handoffs/data.md`

</details>

### [MindForge LinkPulse](https://github.com/CPTECH47/MindForge-linkpulse)
**Redirect rules and link access · 2 authored commits touching 9 distinct file paths.**

- Added password protection for shared links and updated the redirect form, visitor page, and admin moderation view. [Password protection commit](https://github.com/CPTECH47/MindForge-linkpulse/commit/1d9b35fc226bd95175e20d6d9a6344b938c21cb6)
- Updated how redirects enforce link rules and click limits, so concurrent requests cannot bypass the cap. [Redirect rules and click caps commit](https://github.com/CPTECH47/MindForge-linkpulse/commit/f11d913a77815e20d1eb827aff5880e066d031ba)
- Worked on the supporting rate limits, middleware, and validation for redirects in the same commit.

<details>
<summary>Files changed in my commits (9)</summary>

- `links/admin/moderation.py`
- `links/forms/redirects.py`
- `links/middleware.py`
- `links/services/policy.py`
- `links/services/rate_limits.py`
- `links/services/redirects.py`
- `links/validators.py`
- `links/views/redirects.py`
- `templates/links/visitor.html`

</details>
