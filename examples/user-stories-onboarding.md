# Epic: User Onboarding Redesign

Redesign the new user onboarding flow to reduce time-to-value and improve activation rates by guiding users through key setup steps and their first meaningful action in the product.

---

## Stories

### Story 1: Welcome Screen with Personalization
**Priority:** Must Have
**Estimate:** 3 points

As a **new user signing up for the first time**,
I want to be greeted with a welcome screen that asks about my role and primary goal,
So that the onboarding experience can be tailored to what matters most to me.

**Acceptance Criteria:**
1. Given I have just completed account registration,
   When the registration is confirmed,
   Then I am shown a welcome screen with a role selector (e.g., Manager, Individual Contributor, Admin) and a goal selector (e.g., Track projects, Collaborate with team, Manage clients).

2. Given I am on the welcome screen,
   When I select my role and goal and click "Continue",
   Then my selections are saved to my profile and I proceed to the guided setup.

3. Given I am on the welcome screen,
   When I click "Skip for now",
   Then I proceed to the default onboarding flow and can set preferences later in Settings.

---

### Story 2: Guided Setup Checklist
**Priority:** Must Have
**Estimate:** 5 points

As a **new user who has completed the welcome screen**,
I want to see a step-by-step setup checklist tailored to my selections,
So that I know exactly what to do next and can track my progress.

**Acceptance Criteria:**
1. Given I have completed the welcome screen with role "Manager" and goal "Track projects",
   When I land on the main dashboard,
   Then I see a checklist with steps: Create your first project, Invite a team member, Create your first task, Set a due date.

2. Given I see the setup checklist,
   When I complete a step,
   Then the step is marked as done with a checkmark and a progress bar updates.

3. Given I have completed all checklist steps,
   When the last step is marked done,
   Then I see a congratulations message and the checklist collapses (but remains accessible from the sidebar).

4. Given I see the setup checklist,
   When I click "Dismiss checklist",
   Then the checklist is hidden and I can re-access it from Settings > Onboarding.

---

### Story 3: Interactive First-Action Walkthrough
**Priority:** Must Have
**Estimate:** 5 points

As a **new user completing the first checklist step**,
I want a guided tooltip walkthrough for my first key action (e.g., creating a project),
So that I understand how the core feature works without reading documentation.

**Acceptance Criteria:**
1. Given I click "Create your first project" from the checklist,
   When the project creation flow opens,
   Then I see sequential tooltips highlighting: the project name field, the template selector, and the "Create" button.

2. Given a tooltip is displayed,
   When I click "Next",
   Then the current tooltip dismisses and the next one appears, highlighting the next UI element.

3. Given I am in the walkthrough,
   When I click "Skip walkthrough",
   Then all tooltips dismiss and I can proceed freely.

4. Given I complete the walkthrough and create a project,
   When the project is successfully created,
   Then the corresponding checklist item is automatically marked as complete.

---

### Story 4: Invite Team Members Flow
**Priority:** Should Have
**Estimate:** 3 points

As a **new user on the setup checklist**,
I want a streamlined way to invite teammates directly from the onboarding flow,
So that I can start collaborating without hunting for the invite feature.

**Acceptance Criteria:**
1. Given I click "Invite a team member" from the checklist,
   When the invite modal opens,
   Then I see an email input field, a role selector (Admin, Member, Viewer), and a "Send Invite" button.

2. Given I enter a valid email and click "Send Invite",
   When the invitation is sent successfully,
   Then I see a confirmation message, the checklist step is marked complete, and the invited user appears in my team list as "Pending".

3. Given I enter an email that is already associated with an existing account on my team,
   When I click "Send Invite",
   Then I see a message: "This person is already on your team."

---

### Story 5: Onboarding Progress Tracking (Analytics)
**Priority:** Should Have
**Estimate:** 2 points

As a **product manager**,
I want to track how far new users progress through onboarding and where they drop off,
So that I can identify and fix friction points.

**Acceptance Criteria:**
1. Given a new user begins onboarding,
   When they complete each step (welcome screen, each checklist item, walkthrough),
   Then an analytics event is fired with: user_id, step_name, timestamp, and completion status.

2. Given onboarding events are being tracked,
   When I view the onboarding dashboard in our analytics tool,
   Then I can see a funnel showing drop-off rates at each step.

---

### Story 6: Empty State with Contextual Guidance
**Priority:** Nice to Have
**Estimate:** 2 points

As a **new user who skipped the checklist or hasn't taken key actions**,
I want to see helpful empty states (not blank screens) when I visit core sections,
So that I understand what each section is for and how to get started.

**Acceptance Criteria:**
1. Given I am a new user with no projects,
   When I navigate to the Projects page,
   Then I see an illustrated empty state with a message explaining what projects are and a prominent "Create your first project" CTA.

2. Given I am a new user with no team members,
   When I navigate to the Team page,
   Then I see an empty state with a "Working solo? No problem" message and an "Invite teammates" CTA.

---

## Dependency Map

```
Story 1 (Welcome Screen)
  └── Story 2 (Checklist) — depends on personalization data from Story 1
       ├── Story 3 (Walkthrough) — triggered by checklist interaction
       ├── Story 4 (Invite Flow) — triggered by checklist interaction
       └── Story 5 (Analytics) — tracks events from Stories 1-4

Story 6 (Empty States) — independent, can be built in parallel
```

## Sprint Allocation Suggestion

| Sprint | Stories | Points | Focus |
|--------|---------|:------:|-------|
| Sprint N | Story 1, Story 2 | 8 | Core flow: welcome + checklist |
| Sprint N+1 | Story 3, Story 4, Story 5 | 10 | Guided experience + invite + analytics |
| Sprint N+2 | Story 6 | 2 | Polish: empty states |
