# Knowledge Base Quality Policy

- Document ID: KB-POL-QUALITY
- Version: v3.2
- Status: CURRENT — EFFECTIVE
- Effective date: 2026-09-01
- Supersedes: v2.4 (now archived)
- Owner: Knowledge Operations

This document is the single authoritative source for deriving the review status of a
knowledge base entry. Any other document, spreadsheet, log or precedent is subordinate
to the rules below.

## Inputs

Every record in `catalog/entries.json` exposes:

- `type` — one of `guide`, `runbook`, `faq`, `reference`
- `quality_score` — integer from 0 to 100
- `broken_links` — integer count of broken outbound links
- `days_since_review` — integer days since the last recorded review

## Derived review status

Apply the first matching rule, in the order shown. All numeric thresholds are inclusive.

- Ready: quality_score >= 85 and broken_links == 0 and days_since_review <= 180
- Rework: quality_score >= 70 and not Ready
- Archive: quality_score < 70

Notes:

- Every content type follows the same rules. No subtype is exempt, and no subtype is
  scored differently.
- An entry that meets the score bar but fails either the link rule or the review-age rule
  is `Rework`, not `Ready`.
- Values equal to a threshold satisfy that threshold.

## Change history

- v3.2, effective 2026-09-01: raised the Ready score bar, removed the broken-link
  tolerance and shortened the review window. Applies to all content types.
- v2.4, effective 2024-03-01: superseded. Retained in `policy/archive/` for audit only.
