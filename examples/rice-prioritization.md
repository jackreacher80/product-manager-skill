# Feature Prioritization — RICE Analysis

**Date:** March 29, 2026
**Prepared by:** Product Team

## Context
Prioritizing 5 candidate features for the next quarter using the RICE framework.
Scores are based on current product analytics, user research, and engineering estimates.

## RICE Scoring

**Formula:** RICE Score = (Reach × Impact × Confidence) / Effort

| Feature | Reach (users/qtr) | Impact (0.25–3) | Confidence | Effort (person-months) | RICE Score | Rank |
|---------|:-----------------:|:---------------:|:----------:|:---------------------:|:----------:|:----:|
| SSO Integration | 800 | 2 (High) | 80% | 2 | **640** | 1 |
| Bulk Export | 1,200 | 1 (Medium) | 90% | 1.5 | **720** | — |
| API Rate Limit Increase | 300 | 2 (High) | 90% | 0.5 | **1,080** | — |
| Dark Mode | 2,500 | 0.5 (Low) | 100% | 2 | **625** | 4 |
| Mobile App | 1,500 | 3 (Massive) | 50% | 8 | **281** | 5 |

### Sorted by RICE Score

| Rank | Feature | RICE Score | Recommendation |
|:----:|---------|:----------:|----------------|
| 1 | API Rate Limit Increase | 1,080 | **Do first** — highest score, lowest effort, high-confidence ask from power users |
| 2 | Bulk Export | 720 | **Do second** — broad reach, straightforward implementation |
| 3 | SSO Integration | 640 | **Do third** — critical for enterprise deals, strong signal from sales |
| 4 | Dark Mode | 625 | **Consider** — high reach but low per-user impact; good candidate for a hack week |
| 5 | Mobile App | 281 | **Defer** — massive potential but low confidence and very high effort; needs more research |

## Assumptions & Notes

- **Reach** based on: feature request volume, support tickets, and segment analysis
- **SSO Integration** — Reach is limited to enterprise accounts (800 users), but impact is high because it's a blocker for 3 active enterprise deals worth ~$180K ARR. The RICE score understates the strategic value.
- **Mobile App** — Confidence is low (50%) because we haven't validated demand beyond survey data. Recommend running a concierge MVP or landing page test before committing 8 person-months.
- **API Rate Limit Increase** — Scores highest because it's low-effort and directly requested by 300 API-heavy customers. However, review infrastructure cost implications before committing.

## Recommendation

**Q2 plan:** Ship API Rate Limit Increase (Sprint 1), Bulk Export (Sprint 2-3), and SSO Integration (Sprint 3-5). This captures the top 3 features within ~4 person-months of effort.

**Defer to Q3:** Dark Mode (low urgency), Mobile App (needs validation).

> **Flag for senior review:** SSO Integration may warrant being bumped to #1 despite the RICE score if the enterprise deals are time-sensitive. RICE doesn't fully capture revenue urgency — recommend discussing with Sales leadership.
