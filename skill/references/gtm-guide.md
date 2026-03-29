# Go-to-Market (GTM) Guide

## When to Use
Use this guide when the user asks for a go-to-market plan, launch plan, rollout strategy,
feature launch brief, or any document that plans how a product or feature will reach users.

## GTM Brief Template

For most feature launches, a lightweight GTM brief is sufficient. Save the full GTM
plan for major product launches or new market entries.

### Lightweight GTM Brief (Feature Launch)

```
# GTM Brief: [Feature Name]

**Launch Date:** [Target date]
**Launch Type:** 🟢 Quiet | 🟡 Standard | 🔴 Big Bang
**Owner:** [PM name]

---

## 1. What Are We Launching?
[2-3 sentences: What the feature does, in plain language]

## 2. Who Is It For?
- **Primary audience:** [Segment, persona, or user type]
- **Secondary audience:** [If applicable]
- **How many users affected:** [Estimate]

## 3. Key Value Proposition
[1 sentence: Why should the target user care? What problem does this solve?]

## 4. Rollout Strategy

| Phase | Audience | Timeline | Success Criteria |
|-------|----------|----------|-----------------|
| Beta | [Who] | [When] | [What signals readiness for next phase] |
| GA | [Who] | [When] | [Target metrics] |

**Feature flag:** Yes / No
**A/B test:** Yes / No — [What we're testing]

## 5. Launch Checklist

| Task | Owner | Due Date | Status |
|------|-------|----------|--------|
| Documentation / help articles | [Who] | [When] | ⬜ |
| Internal enablement (sales, support) | [Who] | [When] | ⬜ |
| In-app announcement / tooltip | [Who] | [When] | ⬜ |
| Email / notification to users | [Who] | [When] | ⬜ |
| Blog post / changelog | [Who] | [When] | ⬜ |
| Analytics instrumentation | [Who] | [When] | ⬜ |
| Monitoring / alerting | [Who] | [When] | ⬜ |

## 6. Messaging

**Internal pitch (for sales/support):** [How to explain this to colleagues]
**External pitch (for users):** [How to explain this to customers]
**One-liner:** [10 words or less for changelogs and subject lines]

## 7. Success Metrics
[Reference the metrics defined in the PRD or define them here]

## 8. Rollback Plan
[What happens if something goes wrong — feature flag off, revert, hotfix]

## 9. Post-Launch
- **Review date:** [When — typically 1-2 weeks post-launch]
- **Who reviews:** [PM, Eng lead, Design, Data]
- **What we'll evaluate:** [Key metrics, user feedback, bugs]
```

---

### Full GTM Plan (Major Launch / New Product)

For larger launches, add these sections to the brief above:

```
## Market Context
- Market size and opportunity
- Competitive positioning (reference competitive analysis if available)
- Timing rationale — why now?

## Pricing & Packaging
- Pricing model and tiers affected
- Free vs paid access
- Migration plan for existing users (if applicable)

## Channel Strategy
- **Owned channels:** Blog, email, in-app, social media
- **Earned channels:** Press, analyst briefings, community
- **Paid channels:** Ads, sponsorships (if applicable)
- Content calendar with dates and owners

## Sales Enablement
- Sales deck updates needed
- Talk track / objection handling
- Demo environment readiness
- Competitive positioning guidance

## Customer Success / Support Readiness
- Support documentation
- Known issues and workarounds
- Escalation path for launch issues
- Training for support team

## Legal & Compliance
- Privacy review needed?
- Terms of service updates?
- Regulatory considerations?

## Launch Day Run-of-Show
| Time | Activity | Owner |
|------|----------|-------|
| [Time] | [Activity] | [Who] |
```

## Launch Type Decision Guide

| Launch Type | When to Use | Effort Level |
|-------------|------------|:------------:|
| **Quiet** | Small improvements, bug fixes, low-risk changes | Low |
| **Standard** | Notable features, meaningful improvements | Medium |
| **Big Bang** | New products, major capabilities, strategic bets | High |

Choose the launch type early — it determines how much preparation is needed.

## Tips

- **Don't skip internal enablement** — the most common launch failure is support
  and sales not knowing about the feature. Brief them before external launch.
- **Have a rollback plan** — always. Even for "safe" launches.
- **Post-launch review is mandatory** — schedule it before launch, not after.
  If you don't schedule it, it won't happen.
- **Right-size the plan** — a simple feature toggle doesn't need a 10-page GTM plan.
  Match the documentation to the launch complexity.
