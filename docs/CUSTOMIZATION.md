# Customization Guide

This skill is designed to be forked and tailored. Here's how to adapt it for your organization, industry, or workflow.

---

## 1. Add Your Company's Templates

Most orgs have their own PRD template, spec format, or status update style. To use yours instead of the defaults:

1. Export your template as a markdown file
2. Replace the corresponding file in `skill/references/` (e.g., replace `prd-guide.md` with your version)
3. Keep the same filename so the routing in `SKILL.md` still works — or update the routing table if you rename it

**Tip:** Preserve the "When to Use" section at the top of each guide. This helps Claude know when to apply it.

---

## 2. Adjust Tone and Audience

The skill defaults to a professional but approachable tone suitable for cross-functional teams. To change this:

Open `skill/SKILL.md` and edit the **Core Principles** section. For example:

**For a more formal enterprise tone:**
```markdown
- **Formal communication**: All outputs should use formal business language appropriate
  for executive stakeholders. Avoid casual phrasing and colloquialisms.
```

**For a startup-friendly tone:**
```markdown
- **Keep it scrappy**: We move fast. Outputs should be concise and action-oriented.
  A good-enough doc shipped today beats a perfect doc next week.
```

---

## 3. Add Industry-Specific Context

Create a new file at `skill/references/industry-context.md` with information about your market, typical users, regulatory requirements, or domain terminology. Then add a line to `SKILL.md`:

```markdown
For all deliverables, also read `references/industry-context.md` to apply industry-specific
context and terminology.
```

**Example for fintech:**
```markdown
# Industry Context: Fintech

## Regulatory Awareness
- All features handling financial data must consider PCI-DSS compliance
- Features involving user funds require SOX audit trail considerations
- Cross-border features must account for local financial regulations

## Common User Personas
- Retail investor (self-directed, mobile-first)
- Financial advisor (desktop, compliance-conscious)
- Back-office operations (bulk processing, reporting)

## Domain Terminology
- AUM: Assets Under Management
- KYC: Know Your Customer
- ACH: Automated Clearing House
```

---

## 4. Add New Capabilities

To add a capability the skill doesn't cover yet (e.g., roadmap planning, A/B test design):

### Step 1: Create the reference guide

Create `skill/references/your-capability-guide.md` following the established pattern:

```markdown
# [Capability Name] Guide

## When to Use
[Describe when Claude should use this guide]

## Template
[Your template or structured format]

## Guidelines
[Best practices, tips, common mistakes]
```

### Step 2: Update the routing table

Add a row to the task routing table in `skill/SKILL.md`:

```markdown
| Your Capability | `references/your-capability-guide.md` | When to use description |
```

### Step 3: Update the description

Add trigger phrases for your new capability to the `description` field in the YAML frontmatter of `SKILL.md`.

---

## 5. Remove Capabilities You Don't Need

If your team doesn't use certain frameworks (e.g., you never do Kano analysis), you can simplify:

1. Remove the reference file from `skill/references/`
2. Remove the corresponding row from the routing table in `SKILL.md`
3. Remove trigger phrases from the `description` field

This keeps the skill lean and reduces potential confusion.

---

## 6. Integrate with Your Tools

While the base skill is tool-agnostic, you can add integration hints. For example, if your team uses Linear for project management, add to the Sprint Planning guide:

```markdown
## Integration Notes
When producing sprint plans, format story IDs as Linear-compatible identifiers
(e.g., TEAM-123). Include a "Linear Labels" column in the story table.
```

---

## 7. Re-Package After Customization

After making changes, re-package the skill:

```bash
python -m scripts.package_skill ./skill
```

This produces a new `product-manager.skill` file that you can distribute to your team.
