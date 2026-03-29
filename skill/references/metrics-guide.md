# Metrics & KPIs Guide

## When to Use
Use this guide when the user asks to define success metrics, KPIs, OKRs, measurement
plans, or needs help figuring out how to measure whether a feature or product is working.

## Metrics Framework

### The Metrics Hierarchy

```
North Star Metric (company-level)
  └── Product KPIs (team-level)
       └── Feature Metrics (feature-level)
            └── Leading Indicators (predictive signals)
```

Every feature metric should connect upward to a product KPI, which connects to the
north star. If you can't draw this line, the metric might not matter.

### HEART Framework (for user experience metrics)

| Dimension | What It Measures | Example Metrics |
|-----------|-----------------|-----------------|
| **Happiness** | User satisfaction, sentiment | NPS, CSAT, in-app rating |
| **Engagement** | Depth and frequency of use | DAU/MAU, session duration, actions per session |
| **Adoption** | New users or new feature uptake | Signup rate, feature activation rate |
| **Retention** | Users who come back | D1/D7/D30 retention, churn rate |
| **Task Success** | Can users accomplish their goal? | Completion rate, error rate, time-to-complete |

### AARRR (Pirate Metrics) — for growth and funnel analysis

| Stage | Question | Example Metrics |
|-------|----------|-----------------|
| **Acquisition** | How do users find us? | Traffic, signups, CAC |
| **Activation** | Do they have a good first experience? | Onboarding completion, time-to-value |
| **Retention** | Do they come back? | DAU/MAU, cohort retention curves |
| **Revenue** | Do they pay? | Conversion rate, ARPU, LTV |
| **Referral** | Do they tell others? | Viral coefficient, referral rate, NPS |

## Defining Metrics for a Feature

When the user asks "how do I measure if [feature] is successful?", walk through:

1. **What behavior change do we expect?** (users will do X more/less/faster)
2. **What's the primary metric?** (the ONE number that tells you if it worked)
3. **What are guardrail metrics?** (things that shouldn't get worse)
4. **What are leading indicators?** (early signals before the primary metric moves)
5. **How will we measure?** (existing analytics, new instrumentation, survey)

### Output Format

```
## Success Metrics: [Feature Name]

### Primary Metric
**[Metric name]:** [Definition]
- **Current baseline:** [Current value or "to be established"]
- **Target:** [Target value and timeframe]
- **Measurement:** [How it's tracked — tool, event, query]

### Secondary Metrics
| Metric | Definition | Target | Why It Matters |
|--------|-----------|--------|---------------|
| [Metric] | [Definition] | [Target] | [Connection to feature goal] |

### Guardrail Metrics (must not regress)
| Metric | Current Value | Acceptable Range |
|--------|:------------:|:----------------:|
| [Metric] | [Value] | [Range] |

### Leading Indicators
- [Indicator]: [What it predicts and when you'd check it]

### Measurement Plan
- **Instrumentation needed:** [New events, properties, or tracking]
- **Dashboard:** [Where metrics will be monitored]
- **Review cadence:** [When and who reviews — e.g., weekly in product review]
- **Decision point:** [When will you evaluate success — e.g., 4 weeks post-launch]
```

## OKR Writing

When asked to write OKRs (Objectives and Key Results):

```
## Objective: [Qualitative, inspiring goal]

| Key Result | Baseline | Target | Status |
|-----------|:--------:|:------:|:------:|
| KR1: [Measurable outcome] | [Current] | [Target] | Not Started |
| KR2: [Measurable outcome] | [Current] | [Target] | Not Started |
| KR3: [Measurable outcome] | [Current] | [Target] | Not Started |
```

### OKR Rules
- Objectives are qualitative and ambitious — they describe the desired state
- Key Results are quantitative and measurable — they prove you achieved the objective
- 3-5 Key Results per Objective (not more)
- ~70% achievement is considered success (if you hit 100%, targets were too easy)
- Key Results measure outcomes, not outputs ("Increase retention to 40%" not "Ship 5 features")

## Common Mistakes

- **Vanity metrics**: Page views, total signups, or any metric that only goes up
  and doesn't indicate health. Prefer ratios and rates.
- **Too many metrics**: If everything is a KPI, nothing is. Pick 1 primary metric
  and 2-3 supporting metrics per feature.
- **Missing baselines**: You can't set a target without knowing where you are today.
  Always establish baselines first.
- **No guardrails**: Optimizing one metric in isolation can break other things.
  Always define what shouldn't get worse.
- **Output metrics vs outcome metrics**: "Shipped feature X" is an output.
  "20% of users adopted feature X within 30 days" is an outcome.
