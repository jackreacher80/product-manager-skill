# Contributing to Product Manager Skill

Thanks for your interest in contributing! This skill is better when more people shape it — especially PMs who use these frameworks daily.

## How You Can Help

### 1. Improve Existing Templates
Found a section in the PRD template that's missing? Think the RICE guide could explain confidence scoring better? Open a PR with your improvement.

### 2. Add Example Outputs
Real-world examples help everyone. If you've used the skill and produced a good deliverable (anonymized, of course), add it to `examples/`.

### 3. Add New Capabilities
Want to add a guide for product discovery, roadmap planning, A/B test design, or something else? See "Adding a New Capability" below.

### 4. Report Issues
If the skill produces incorrect frameworks, missing sections, or poor-quality outputs for certain prompts, open an issue with the prompt you used and what went wrong.

### 5. Fix Typos & Improve Clarity
Small improvements matter. Don't hesitate to submit a PR for even a single sentence.

---

## Adding a New Capability

To add a new PM capability to the skill:

1. **Create a reference guide** at `skill/references/your-guide-name.md`. Follow the pattern of existing guides:
   - Start with a "When to Use" section
   - Include a template or structured format
   - Add writing guidelines and tips
   - Include common mistakes to avoid

2. **Update the routing table** in `skill/SKILL.md` — add a row to the Task Routing table pointing to your new guide.

3. **Add a test example** — create a sample prompt and output in `examples/` showing the capability in action.

4. **Update documentation** — add the new capability to `docs/CAPABILITIES.md` and mention it in the README.

5. **Submit a PR** with all of the above.

---

## Pull Request Guidelines

- Keep PRs focused — one capability or improvement per PR
- If changing a template structure, explain why in the PR description
- Test your changes by running a relevant prompt against the skill if possible
- Follow the existing writing style: clear, direct, practical

## Code of Conduct

Be respectful, constructive, and helpful. We're all here to make better PM tooling.

## Questions?

Open a discussion or issue — happy to help.
