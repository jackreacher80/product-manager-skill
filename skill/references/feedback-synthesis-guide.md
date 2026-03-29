# Feedback Synthesis Guide

## When to Use
Use this guide when the user provides customer feedback, survey responses, support tickets,
app reviews, NPS comments, user interview notes, or any qualitative data and wants it
organized, themed, analyzed, or turned into actionable insights.

## Synthesis Process

### Step 1: Ingest and Clean
- Read all feedback items
- Remove duplicates or near-duplicates
- Note the source and volume (e.g., "45 NPS responses from Q1")

### Step 2: Thematic Coding
Tag each piece of feedback with one or more themes. Build themes bottom-up from the
data rather than imposing categories.

Common theme categories (use as starting points, not rigid buckets):
- **Usability**: Ease of use, confusing UI, workflow friction
- **Performance**: Speed, reliability, uptime
- **Feature Requests**: New capabilities users want
- **Bugs**: Things that are broken
- **Pricing/Value**: Cost concerns, value perception
- **Support**: Quality of help received
- **Onboarding**: First-time experience
- **Integration**: Compatibility with other tools

### Step 3: Quantify and Rank
Count how many feedback items fall under each theme. This reveals what users care
about most, not just what's loudest.

### Step 4: Extract Insights
For each major theme, synthesize the pattern — don't just list quotes.

## Output Format

```
# Customer Feedback Synthesis
**Source:** [Where the feedback came from]
**Volume:** [N] responses analyzed
**Period:** [Date range]

## Executive Summary
[3-4 sentences: Top themes, most urgent issue, biggest opportunity]

## Theme Analysis

### Theme 1: [Theme Name] (N mentions, X% of total)
**Severity:** Critical / High / Medium / Low
**Trend:** Increasing / Stable / Decreasing

**Pattern:** [2-3 sentences describing the pattern — what users are saying and why]

**Representative Feedback:**
- "[Short paraphrased quote]" — [User type/segment]
- "[Short paraphrased quote]" — [User type/segment]

**Recommended Action:** [Specific suggestion]

---
[Repeat for each theme, ranked by frequency]

## Segment Breakdown (if applicable)

| Theme | Enterprise | SMB | Free Users |
|-------|:----------:|:---:|:----------:|
| [Theme 1] | High | Medium | Low |

## Feedback Volume Over Time (if longitudinal data available)

| Theme | [Period 1] | [Period 2] | [Period 3] | Trend |
|-------|:----------:|:----------:|:----------:|:-----:|
| [Theme] | [Count] | [Count] | [Count] | ↑/↓/→ |

## Recommended Next Steps
1. [Action]: [Which theme it addresses, expected impact]
2. [Action]: [Which theme it addresses, expected impact]
3. [Action]: [Which theme it addresses, expected impact]

## Appendix: All Feedback Items (Coded)

| # | Feedback | Source | Theme(s) | Sentiment |
|---|----------|--------|----------|-----------|
| 1 | [Paraphrased] | [Source] | [Theme] | Positive/Negative/Neutral |
```

## Tips

- **Paraphrase, don't just quote** — synthesis means finding the pattern, not
  copy-pasting individual comments
- **Separate frequency from severity** — a rarely mentioned bug might be critical;
  a commonly mentioned wish might be low priority
- **Look for segments** — different user types often have different feedback patterns.
  Enterprise users and free users rarely want the same things.
- **Note what's NOT said** — if nobody mentions a feature you recently shipped,
  that's data too (low awareness? low impact?)
- **Sentiment isn't enough** — "users are unhappy" is obvious. "Users are unhappy
  because onboarding doesn't explain feature X, which is our highest-value feature"
  is actionable.
- **Tie to metrics** — if you have quantitative data (NPS scores, CSAT), connect
  the qualitative themes to the numbers.
