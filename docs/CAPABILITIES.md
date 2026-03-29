# Capabilities

A detailed look at each PM capability included in this skill, what it produces, and example prompts that trigger it.

---

## 1. PRDs & Feature Specs

**Reference file:** `skill/references/prd-guide.md`

Produces a structured Product Requirements Document following a standardized template with 10 sections: problem statement, goals & success metrics, user stories & requirements, scope, user experience, technical considerations, launch plan, risks & mitigations, assumptions & open questions, and appendix.

The skill automatically right-sizes the PRD based on feature complexity — a small tweak gets 4 sections, a large initiative gets all 10.

**Example prompts:**
- *"Write a PRD for a user notification system"*
- *"Draft a feature spec for adding dark mode to our app"*
- *"Help me write product requirements for SSO integration"*
- *"Review this PRD and suggest improvements"*

---

## 2. User Stories & Acceptance Criteria

**Reference file:** `skill/references/user-stories-guide.md`

Produces user stories in standard "As a / I want / So that" format with Given/When/Then acceptance criteria. Can break down epics into stories, apply the INVEST checklist, suggest story splitting strategies, and organize stories into sprint-ready backlogs.

**Example prompts:**
- *"Break down the epic 'User Onboarding Redesign' into user stories"*
- *"Write user stories with acceptance criteria for a password reset flow"*
- *"These stories feel too big — help me split them"*
- *"Write acceptance criteria for this feature: collaborative editing"*

---

## 3. Feature Prioritization

**Reference file:** `skill/references/prioritization-guide.md`

Supports 6 prioritization frameworks: RICE, MoSCoW, Kano, Value vs Effort, ICE, and Weighted Scoring. Produces scored tables with rankings, assumptions documentation, and strategic recommendations. Automatically selects the best framework based on context if the user doesn't specify one.

**Example prompts:**
- *"Prioritize these features using RICE: dark mode, SSO, bulk export, mobile app"*
- *"Help me do a MoSCoW analysis for our MVP"*
- *"Which of these 8 features should we build first? Here they are..."*
- *"Run a Kano analysis on these feature requests from our users"*

---

## 4. Competitive Analysis

**Reference file:** `skill/references/competitive-analysis-guide.md`

Produces competitor profiles, feature comparison matrices (with ✅/⚠️/❌ scoring), positioning maps, and strategic recommendations. Uses web search to gather current competitor information when available.

**Example prompts:**
- *"Do a competitive analysis of our project management tool vs Asana, Monday, and Notion"*
- *"Compare our pricing model to our top 3 competitors"*
- *"Create a feature comparison matrix for CRM tools in the SMB space"*
- *"How does our product stack up against [competitor]?"*

---

## 5. Sprint Planning

**Reference file:** `skill/references/sprint-planning-guide.md`

Helps break epics into sprint-sized stories, estimate work using story points (Fibonacci scale), plan sprint capacity, and produce sprint plan documents with committed stories, stretch goals, risks, and dependencies.

**Example prompts:**
- *"Help me plan Sprint 14 — here's our backlog"*
- *"Break this epic into sprint-sized stories and estimate them"*
- *"Our team velocity is 30 points — what can we fit in next sprint?"*
- *"Create a sprint plan for the checkout redesign"*

---

## 6. Stakeholder Communications

**Reference file:** `skill/references/stakeholder-comms-guide.md`

Produces five types of stakeholder communications: weekly status updates (with 🟢🟡🔴 indicators), internal release notes, external/customer-facing release notes, launch announcement emails, and executive briefs with recommendations.

**Example prompts:**
- *"Write a weekly status update for the payments project"*
- *"Draft release notes for version 2.4"*
- *"Write a launch email announcing our new dashboard feature"*
- *"Prepare an executive brief recommending we invest in mobile"*

---

## 7. Metrics & KPIs

**Reference file:** `skill/references/metrics-guide.md`

Defines success metrics using industry-standard frameworks: HEART (Happiness, Engagement, Adoption, Retention, Task Success), AARRR (Acquisition, Activation, Retention, Revenue, Referral), and OKRs. Produces measurement plans with baselines, targets, guardrail metrics, and leading indicators.

**Example prompts:**
- *"How should I measure if the new onboarding flow is successful?"*
- *"Define KPIs for our checkout feature"*
- *"Write OKRs for the product team this quarter"*
- *"What metrics should I track for a social sharing feature?"*

---

## 8. Feedback Synthesis

**Reference file:** `skill/references/feedback-synthesis-guide.md`

Analyzes qualitative feedback (customer interviews, survey responses, app reviews, support tickets, NPS comments) by applying thematic coding, quantifying themes, extracting patterns, and producing actionable recommendations. Supports segment breakdowns and trend analysis.

**Example prompts:**
- *"Here are 50 NPS responses — synthesize them into themes"*
- *"Analyze this customer feedback and tell me what to prioritize"*
- *"Categorize these support tickets into product improvement areas"*
- *"What are users saying about our new feature? Here are the reviews..."*

---

## 9. Go-to-Market

**Reference file:** `skill/references/gtm-guide.md`

Produces two levels of launch documentation: a lightweight GTM brief (for feature launches) and a full GTM plan (for major product launches). Includes rollout strategies, launch checklists with owners and dates, messaging guides, and rollback plans.

**Example prompts:**
- *"Create a GTM brief for our new API feature launch"*
- *"Draft a launch plan for our enterprise tier"*
- *"Help me plan the rollout strategy for this feature"*
- *"Write a go-to-market plan for entering the European market"*

---

## 10. Meeting Support

**Reference file:** `skill/references/meeting-support-guide.md`

Produces meeting agendas (with time-boxed topics and decision types), meeting summaries (with decisions and action items), decision logs, standup formats, sprint retrospective templates, and product review agendas.

**Example prompts:**
- *"Create an agenda for our product review meeting"*
- *"Summarize this meeting — here are my notes"*
- *"Set up a decision log for our team"*
- *"Help me facilitate a sprint retrospective"*
