# Feature Prioritization Guide

## When to Use
Use this guide when the user asks to prioritize features, score a backlog, compare
feature trade-offs, or apply any prioritization framework (RICE, MoSCoW, Kano,
Value vs Effort, Weighted Scoring, or ICE).

## Framework Selection

Choose the right framework based on context:

| Framework | Best For | Audience |
|-----------|----------|----------|
| RICE | Data-driven teams with metrics | PMs, leadership |
| MoSCoW | Scope negotiation, MVP definition | Cross-functional teams |
| Kano | Understanding user delight vs basics | UX, product strategy |
| Value vs Effort | Quick gut-check prioritization | Sprint planning, small teams |
| Weighted Scoring | Complex decisions with many criteria | Leadership, portfolio planning |
| ICE | Fast, lightweight scoring | Startups, growth teams |

If the user doesn't specify a framework, default to RICE for quantitative ranking
or MoSCoW for scope decisions. Ask which they prefer only if it's truly ambiguous.

---

## RICE Framework

Score each feature on four dimensions and calculate a RICE score.

**Formula:** RICE Score = (Reach × Impact × Confidence) / Effort

| Dimension | Definition | How to Score |
|-----------|-----------|:-------------|
| **Reach** | How many users/customers will this affect per quarter? | Estimated number (e.g., 500 users/quarter) |
| **Impact** | How much will this move the target metric per user? | 3 = Massive, 2 = High, 1 = Medium, 0.5 = Low, 0.25 = Minimal |
| **Confidence** | How sure are you about Reach and Impact estimates? | 100% = High, 80% = Medium, 50% = Low |
| **Effort** | How many person-months of work? | Estimated in person-months (e.g., 2) |

### Output Table Format

```
| Feature | Reach | Impact | Confidence | Effort | RICE Score | Rank |
|---------|-------|--------|------------|--------|------------|------|
| Feature A | 1000 | 2 | 80% | 3 | 533 | 1 |
| Feature B | 500 | 3 | 50% | 2 | 375 | 2 |
```

### RICE Tips
- Reach should be measurable (users, transactions, page views) not vague
- If confidence is below 50%, the feature probably needs more research first
- Effort should include design, engineering, QA, and launch work
- RICE scores are for relative comparison, not absolute judgment

---

## MoSCoW Framework

Categorize features into four buckets:

| Category | Meaning | Rule of Thumb |
|----------|---------|---------------|
| **Must Have** | Non-negotiable for launch. Without these, the product doesn't work or fails compliance. | ~60% of effort |
| **Should Have** | Important but not critical. Missing these hurts but doesn't kill launch. | ~20% of effort |
| **Could Have** | Nice to have. Include if time permits, cut first when squeezed. | ~20% of effort |
| **Won't Have (this time)** | Explicitly out of scope for this release. Documented for future consideration. | Backlog |

### MoSCoW Output Format

```
## Must Have
- [Feature]: [One-line justification]

## Should Have
- [Feature]: [One-line justification]

## Could Have
- [Feature]: [One-line justification]

## Won't Have (this time)
- [Feature]: [Why deferred, when to reconsider]
```

### MoSCoW Tips
- "Must Have" should be ruthlessly limited — ask "will the product literally fail without this?"
- The "Won't Have" list is just as important as the "Must Have" list
- If everything is a "Must Have", the framework isn't being used honestly

---

## Kano Model

Classify features by how they affect user satisfaction:

| Category | User Expectation | If Present | If Absent |
|----------|-----------------|------------|-----------|
| **Basic (Must-Be)** | Expected as default | No increase in satisfaction | Major dissatisfaction |
| **Performance (One-Dimensional)** | Consciously wanted | Satisfaction proportional to delivery | Dissatisfaction proportional to absence |
| **Excitement (Delighters)** | Not expected | Disproportionate delight | No dissatisfaction |
| **Indifferent** | Don't care | No effect | No effect |
| **Reverse** | Actively unwanted | Dissatisfaction | Satisfaction |

### Kano Output Format

```
## Kano Classification

| Feature | Category | Rationale |
|---------|----------|-----------|
| Fast page load | Basic | Users expect this; they'll leave if it's slow |
| Dark mode | Performance | Users want it; more satisfied if it's there |
| AI-powered suggestions | Excitement | Users don't expect it; delighted when it works |
```

### Kano Tips
- Categories shift over time — yesterday's delighter becomes today's basic expectation
- Invest in basics first, then performance, then excitement
- Kano is best paired with user research data (surveys asking both functional and
  dysfunctional questions)

---

## Value vs Effort Matrix

A 2×2 matrix for quick visual prioritization:

```
         High Value
              │
   Quick Wins │  Big Bets
   (Do First) │  (Plan Carefully)
  ────────────┼────────────
   Fill-Ins   │  Money Pits
   (Do If Idle)│  (Avoid)
              │
         Low Value
   Low Effort ──────── High Effort
```

### Output Format

```
## Value vs Effort Analysis

### Quick Wins (High Value, Low Effort) → Do First
- [Feature]: [Why high value, why low effort]

### Big Bets (High Value, High Effort) → Plan Carefully
- [Feature]: [Why worth the investment]

### Fill-Ins (Low Value, Low Effort) → Do If Capacity Allows
- [Feature]: [Minor value, minimal cost]

### Money Pits (Low Value, High Effort) → Avoid or Defer
- [Feature]: [Why not worth the effort now]
```

---

## ICE Framework

A lightweight alternative to RICE, popular with growth teams.

**Formula:** ICE Score = Impact × Confidence × Ease

| Dimension | Scale |
|-----------|-------|
| **Impact** | 1-10 (how much will this move the needle) |
| **Confidence** | 1-10 (how sure are you) |
| **Ease** | 1-10 (how easy is this to implement; 10 = trivial) |

---

## Weighted Scoring

For complex decisions with multiple criteria:

1. Define 4-6 criteria (e.g., revenue impact, user value, strategic alignment, effort, risk)
2. Assign weights to each criterion (must sum to 100%)
3. Score each feature on each criterion (1-5 scale)
4. Calculate weighted total

### Output Format

```
| Feature | Revenue (30%) | User Value (25%) | Strategy (20%) | Effort (15%) | Risk (10%) | Total |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|
| Feature A | 4 (1.2) | 5 (1.25) | 3 (0.6) | 4 (0.6) | 3 (0.3) | 3.95 |
```

---

## General Prioritization Advice

- No framework gives you "the answer" — they structure the conversation and make
  trade-offs visible. The discussion around scoring is more valuable than the scores.
- Always document your assumptions. Scores without context are meaningless.
- Re-prioritize quarterly or when strategy shifts — prioritization is not a one-time event.
- When presenting to stakeholders, show the framework and the reasoning, not just the
  ranked list.
