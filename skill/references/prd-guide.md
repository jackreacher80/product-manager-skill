# PRD / Feature Spec Guide

## When to Use
Use this guide when the user asks to write, draft, review, or improve a Product Requirements
Document (PRD), feature specification, product brief, or any document that defines what to
build and why.

## PRD Template

Use this structure for all PRDs. Sections marked [optional] can be dropped for smaller features.

```
# [Feature Name] — Product Requirements Document

**Version:** 1.0
**Date:** [Today's date]
**Author:** [User's name or "Product Team"]
**Status:** Draft | In Review | Approved
**Stakeholders:** [List key stakeholders]

---

## 1. Problem Statement
Clearly describe the user problem or business opportunity. Include:
- Who is affected (user persona or segment)
- What pain they experience today
- How they currently work around the problem (if applicable)
- Why this matters now (urgency, business impact)

## 2. Goals & Success Metrics
Define what success looks like, with measurable outcomes.

| Goal | Metric | Target | Measurement Method |
|------|--------|--------|--------------------|
| [Goal 1] | [Metric] | [Target value] | [How you'll measure] |

## 3. User Stories & Requirements
### User Stories
List the core user stories in standard format.

### Functional Requirements
Numbered list of specific functional requirements (FR-001, FR-002, etc.)

### Non-Functional Requirements [optional]
Performance, security, scalability, accessibility requirements.

## 4. Scope
### In Scope
What this feature WILL do.

### Out of Scope
What this feature will NOT do (and why).

### Future Considerations
Things intentionally deferred to later phases.

## 5. User Experience [optional]
- User flow or journey description
- Key screens or interaction points
- Link to designs/wireframes if available

## 6. Technical Considerations [optional]
- Known technical constraints or dependencies
- API requirements
- Data model changes
- Integration points

## 7. Launch Plan
- Rollout strategy (big bang, phased, feature flag, A/B test)
- Target launch date or sprint
- Dependencies and blockers

## 8. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| [Risk 1] | High/Med/Low | High/Med/Low | [Plan] |

## 9. Assumptions & Open Questions
### Assumptions
Numbered list of assumptions this PRD is built on.

### Open Questions
Numbered list of unresolved questions that need stakeholder input.

## 10. Appendix [optional]
Supporting research, data, competitive context, or references.
```

## Writing Guidelines

- **Problem statement first**: Spend the most care here. A well-articulated problem makes
  the rest of the PRD almost write itself. If the user hasn't clearly stated the problem,
  help them articulate it.
- **Measurable goals**: Every goal needs a metric and a target. "Improve user experience"
  is not a goal. "Reduce time-to-complete checkout by 20%" is.
- **Requirements should be testable**: Each requirement should be specific enough that an
  engineer can build it and a QA person can verify it.
- **Scope is a gift**: Being explicit about what's out of scope is one of the most valuable
  things a PM can do. It prevents scope creep and sets expectations.
- **Right-size the PRD**: A small feature enhancement might only need sections 1-4. A
  major new capability needs the full template. Match depth to complexity.

## PRD Sizes

| Feature Size | Sections to Include | Typical Length |
|-------------|--------------------:|:--------------|
| Small tweak | 1, 2, 3, 4 | 1-2 pages |
| Medium feature | 1-5, 7-9 | 3-5 pages |
| Large initiative | All sections | 5-10 pages |

## Review Checklist
Before finalizing a PRD, verify:
- [ ] Problem statement would make sense to someone outside the team
- [ ] Every goal has a measurable success metric
- [ ] Scope boundaries are explicit
- [ ] Requirements are specific and testable
- [ ] Risks have mitigations, not just identification
- [ ] Open questions are listed (don't pretend certainty you don't have)
