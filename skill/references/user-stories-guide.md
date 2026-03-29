# User Stories & Acceptance Criteria Guide

## When to Use
Use this guide when the user asks to write user stories, acceptance criteria, epics,
or break down features into implementable units of work.

## User Story Format

Use the standard format consistently:

```
As a [type of user],
I want [action or capability],
So that [benefit or value].
```

### Good vs Bad Stories

**Bad:** "As a user, I want a dashboard."
- No specific persona, no value articulated, too vague to implement.

**Good:** "As a sales manager, I want to see my team's pipeline metrics on a
single screen, so that I can identify at-risk deals during my Monday reviews."
- Specific persona, clear capability, concrete value tied to a real workflow.

## Acceptance Criteria Format

Use the Given/When/Then format for testable acceptance criteria:

```
Given [precondition or context],
When [action the user takes],
Then [expected outcome].
```

Every user story must have at least 2-3 acceptance criteria. Include both the
happy path and at least one edge case or error state.

**Example:**
```
Story: As a customer, I want to reset my password via email, so that I can
regain access to my account when I forget my credentials.

Acceptance Criteria:
1. Given I am on the login page,
   When I click "Forgot Password" and enter my registered email,
   Then I receive a password reset link within 2 minutes.

2. Given I received a reset link,
   When I click the link within 24 hours and enter a valid new password,
   Then my password is updated and I am redirected to the login page.

3. Given I received a reset link,
   When I click the link after 24 hours,
   Then I see a message that the link has expired and am prompted to request a new one.

4. Given I am on the forgot password page,
   When I enter an email not associated with any account,
   Then I see the same confirmation message (to prevent email enumeration).
```

## Epic Breakdown Pattern

When breaking an epic into stories, follow this structure:

1. **State the epic** — one sentence describing the overall capability
2. **Identify user personas** — who interacts with this feature
3. **Map the user journey** — what steps does each persona take
4. **Extract stories from each step** — one story per meaningful interaction
5. **Identify enabling stories** — technical or setup work needed (e.g., "As a
   developer, I need an API endpoint for X so that the frontend can display Y")
6. **Order by dependency** — which stories must come first

### Story Sizing Guidance

A well-sized story should be completable within a single sprint. Signs a story
is too large:

- It has more than 8 acceptance criteria
- It spans multiple user personas
- It includes the word "and" in the action (probably two stories)
- Engineers estimate more than 8 story points

When a story is too large, split it by:
- **Workflow step**: Break along the user journey
- **Data variation**: Handle one data type first
- **Operation**: Split CRUD into separate stories
- **Platform**: Separate web from mobile

## INVEST Checklist

Good stories follow INVEST:
- **I**ndependent — can be developed without depending on other stories
- **N**egotiable — details can be discussed with the team
- **V**aluable — delivers value to a user or stakeholder
- **E**stimable — team can estimate the effort
- **S**mall — completable in one sprint
- **T**estable — acceptance criteria are verifiable

## Output Format

When producing user stories, organize them as:

```
# Epic: [Epic Name]
[One-sentence epic description]

## Stories

### Story 1: [Short title]
**Priority:** Must Have / Should Have / Nice to Have
**Estimate:** [if the user wants estimates]

As a [persona],
I want [action],
So that [value].

**Acceptance Criteria:**
1. Given... When... Then...
2. Given... When... Then...

---
[Repeat for each story]
```

## Common Mistakes to Avoid
- Writing stories from the system's perspective instead of the user's
- Acceptance criteria that are too vague to test ("works correctly")
- Forgetting error states and edge cases
- Including implementation details in the story (how vs what)
- Stories without a "so that" clause — value must be explicit
