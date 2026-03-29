# Sprint Planning Guide

## When to Use
Use this guide when the user asks for help with sprint planning, backlog grooming,
breaking epics into tasks, estimating work, or organizing development work into sprints.

## Sprint Planning Process

### 1. Define the Sprint Goal
Every sprint needs a single, clear goal that answers: "What is the ONE thing we want
to achieve this sprint?" This is not a list of tickets — it's the outcome.

**Good sprint goal:** "Users can complete checkout with saved payment methods"
**Bad sprint goal:** "Work on checkout, fix bugs, and start on notifications"

### 2. Epic Breakdown

When breaking an epic into sprint-sized work:

```
Epic: [Name]
├── Story 1: [Core functionality]        → Sprint N
│   ├── Task: [Backend work]
│   ├── Task: [Frontend work]
│   └── Task: [Testing]
├── Story 2: [Secondary flow]            → Sprint N
├── Story 3: [Edge cases & error states] → Sprint N+1
├── Story 4: [Polish & optimization]     → Sprint N+1
└── Story 5: [Analytics & monitoring]    → Sprint N+1
```

### 3. Estimation

Use story points on a modified Fibonacci scale: 1, 2, 3, 5, 8, 13.

| Points | Meaning | Example |
|--------|---------|---------|
| 1 | Trivial, well-understood | Copy change, config update |
| 2 | Small, straightforward | Simple API endpoint, basic UI component |
| 3 | Medium, some complexity | Feature with a few edge cases |
| 5 | Large, meaningful complexity | New integration, complex UI flow |
| 8 | Very large, consider splitting | Multi-component feature |
| 13 | Too large — MUST split | Epic-level work disguised as a story |

If a story is estimated at 13+, it should be broken down further before it
enters a sprint.

### 4. Sprint Capacity

A healthy sprint plan uses ~70-80% of the team's capacity, leaving room for:
- Bug fixes and production issues (~10-15%)
- Code review and collaboration (~10%)
- Unexpected complexity

### 5. Sprint Plan Output Format

```
# Sprint [N] Plan
**Sprint Goal:** [One sentence]
**Duration:** [Start date] — [End date]
**Team Capacity:** [X] story points

## Committed Stories

| ID | Story | Points | Owner | Dependencies |
|----|-------|:------:|-------|:------------:|
| S-101 | [Story title] | 5 | [Name/TBD] | None |
| S-102 | [Story title] | 3 | [Name/TBD] | S-101 |

**Total Committed:** [X] points / [Y] capacity

## Stretch Goals (if capacity allows)
| ID | Story | Points |
|----|-------|:------:|
| S-103 | [Story title] | 2 |

## Risks & Dependencies
- [Risk or dependency and mitigation plan]

## Carryover from Last Sprint (if any)
- [Story]: [Why it carried over, remaining effort]
```

## Backlog Grooming Checklist

Before a story enters a sprint, verify:
- [ ] Story follows the "As a... I want... So that..." format
- [ ] Acceptance criteria are written and testable
- [ ] Story is estimated by the team
- [ ] Dependencies are identified
- [ ] Design is ready (if applicable)
- [ ] Technical approach is agreed upon (for complex stories)

## Definition of Done

Remind teams to apply their Definition of Done. A standard DoD includes:
- Code is written and peer-reviewed
- Unit tests pass
- Acceptance criteria are verified
- Documentation is updated (if applicable)
- Feature is deployed to staging
- Product owner has reviewed and accepted

## Tips for the PM

- The PM owns the "what" and "why"; the engineering team owns the "how" and estimates
- Don't pressure the team to commit to more than their capacity
- If the sprint goal can't be met with available capacity, reduce scope — don't extend time
- Track velocity over 3-4 sprints before using it for forecasting
- Sprint retros are as important as sprint planning — always hold them
