# Installation Guide

## Prerequisites

- Access to **Claude** (Claude.ai, Claude Desktop, or Claude Code)
- Skills feature enabled in your Claude environment

---

## Method 1: Install the Pre-Packaged `.skill` File (Recommended)

This is the fastest way to get started.

1. Download `product-manager.skill` from the [repository root](../product-manager.skill)
2. Open your Claude interface
3. Navigate to **Settings → Skills**
4. Click **Install Skill** and select the downloaded `.skill` file
5. The skill is now active — start asking for PM deliverables

---

## Method 2: Manual Installation (Claude Code / Custom Setup)

Use this if you want to customize the skill before installing, or if you're using Claude Code.

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/product-manager-skill.git
cd product-manager-skill
```

### Step 2: Copy the skill folder

Copy the `skill/` directory contents to your Claude skills directory. The exact path depends on your environment:

**Claude Code (typical):**
```bash
cp -r skill/ ~/.claude/skills/product-manager/
```

**Custom skills directory:**
```bash
cp -r skill/ /path/to/your/skills/product-manager/
```

The key requirement is that Claude can find and read the `SKILL.md` file at the root of the skill folder.

### Step 3: Verify

Ask Claude something like *"Write a PRD for a search feature"* — if the skill is installed correctly, Claude will follow the PRD template from the skill rather than improvising its own structure.

---

## Method 3: Re-Package After Customization

If you've modified the skill and want to create a new `.skill` file:

1. Make your changes to files in `skill/`
2. Use the Claude skill packaging tool:
   ```bash
   python -m scripts.package_skill ./skill
   ```
3. Install the generated `.skill` file using Method 1

---

## Updating the Skill

To update to a new version:

1. Pull the latest changes:
   ```bash
   git pull origin main
   ```
2. Re-install using Method 1 or Method 2

---

## Troubleshooting

**Skill doesn't activate when I ask PM-related questions:**
- Verify the skill is listed in your Settings → Skills
- Try a more explicit prompt like *"Using the product manager skill, write a PRD for X"*
- Check that the `SKILL.md` file has valid YAML frontmatter (the `---` delimited block at the top)

**Skill activates but outputs don't follow the templates:**
- Ensure the `references/` folder is in the same directory as `SKILL.md`
- Check that all 10 reference guide files are present

**Need help?**
Open an issue on the GitHub repository with details about your environment and what's not working.
