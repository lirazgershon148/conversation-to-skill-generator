# Skill Structure Guide

Complete reference for structuring skills properly.

---

## Overview

A skill is a **directory** containing:
- A `SKILL.md` file (required)
- Optional subdirectories: `reference/`, `templates/`, `examples/`, `scripts/`, `resources/`

When uploading to Claude.ai, the entire directory is zipped.

---

## File Structure Requirements

### Basic Structure (Minimum Viable)

```
/skill-name/
└── SKILL.md
```

For simple skills, a single SKILL.md file is sufficient.

---

### Standard Structure (Recommended)

```
/skill-name/
├── SKILL.md              ← Core instructions
├── reference/            ← Detailed guides
│   ├── guide1.md
│   └── guide2.md
└── templates/            ← Templates
    └── template.md
```

---

### Complete Structure (Advanced)

```
/skill-name/
├── SKILL.md              ← Core instructions
├── README.md             ← Optional: skill documentation
├── reference/            ← Detailed guides
│   ├── domain1.md
│   ├── domain2.md
│   └── advanced.md
├── templates/            ← Output templates
│   ├── basic-template.md
│   └── advanced-template.md
├── examples/             ← Concrete examples
│   ├── example1.md
│   └── example2.md
├── scripts/              ← Executable code
│   ├── validate.py
│   └── process.js
└── resources/            ← Additional materials
    ├── data.json
    ├── config.yaml
    └── assets/
        └── logo.png
```

---

## YAML Frontmatter Structure

Every SKILL.md **must** begin with YAML frontmatter.

### Minimum Required

```yaml
---
name: skill-name
description: What it does and when to use it
---
```

### With Optional Fields

```yaml
---
name: skill-name
description: What it does and when to use it (under 180 chars recommended)
license: Apache-2.0
allowed-tools:
  - bash_tool
  - str_replace
  - view
---
```

---

## Field Specifications

### name

**Requirements:**
- Max 64 characters
- Use lowercase-with-hyphens
- Use gerund form (verb + -ing)
- Be descriptive and specific

**Examples:**

✅ **Good:**
- `processing-pdfs`
- `analyzing-excel-data`
- `managing-git-workflows`
- `creating-presentations`

❌ **Avoid:**
- `Helper` (too vague)
- `PDF_Processing` (wrong format)
- `process-pdfs` (not gerund)
- `pdf` (not descriptive)

---

### description

**Requirements:**
- Max 1024 characters (recommend **180 for safety**)
- Must include: **what it does** + **when to use it**
- Use specific trigger keywords
- No first-person voice ("I can help...")
- No second-person instructions ("You can use...")

**Formula:**
```
[Capability statement]. Use when [trigger conditions].
```

**Examples:**

✅ **Excellent:**
```yaml
description: Analyzes Excel spreadsheets, creates pivot tables, generates charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

✅ **Excellent:**
```yaml
description: Extracts text from PDFs, fills forms, merges documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.
```

✅ **Good:**
```yaml
description: Generates commit messages by analyzing git diffs. Use when user asks for help writing commits or reviewing staged changes.
```

❌ **Too vague:**
```yaml
description: Processes Excel files
```
(Doesn't say when to use)

❌ **Wrong voice:**
```yaml
description: I can help you analyze spreadsheets and create reports
```
(First-person, not concise)

❌ **Too long:**
```yaml
description: This skill helps you analyze Excel spreadsheets by creating pivot tables, generating various types of charts including bar charts, line charts, and pie charts, and performing statistical analysis on your data. It's useful when you're working with tabular data in Excel format or when you need to create data visualizations.
```
(Way over 180 characters)

---

### allowed-tools (Optional)

Restrict which tools the skill can use.

**Format:**
```yaml
allowed-tools:
  - bash_tool
  - str_replace
  - view
  - create_file
  - web_search
```

**Common tools:**
- `bash_tool` - Execute bash commands
- `str_replace` - Edit files
- `view` - Read files/directories
- `create_file` - Create new files
- `web_search` - Search the web
- `web_fetch` - Fetch web pages

**Use when:** You want to limit skill's capabilities for security or scope reasons.

---

### license (Optional)

Specify license if sharing publicly.

**Common licenses:**
```yaml
license: MIT
```

```yaml
license: Apache-2.0
```

```yaml
license: CC-BY-4.0
```

---

## SKILL.md Body Structure

### Recommended Sections

```markdown
---
name: skill-name
description: Brief description
---

# Skill Name

Brief overview paragraph.

## When to Use This Skill

- Trigger phrase 1
- Trigger phrase 2
- Use case 1
- Use case 2

## Prerequisites

- Requirement 1
- Requirement 2

## Instructions

Step-by-step process.

### Step 1: [Action]
Details...

### Step 2: [Action]
Details...

## Examples

Concrete examples.

## Best Practices

Tips and recommendations.

## Troubleshooting

Common issues and solutions.
```

---

## Reference Files

### Purpose

Store detailed information that shouldn't clutter SKILL.md.

### Naming Convention

Use descriptive names:
- ✅ `form_validation_rules.md`
- ✅ `sales_analysis_guide.md`
- ❌ `doc1.md`
- ❌ `reference.md`

### Organization Patterns

**Pattern 1: By Domain**
```
reference/
├── sales-analysis.md
├── finance-reports.md
└── marketing-metrics.md
```

**Pattern 2: By Topic**
```
reference/
├── setup-guide.md
├── workflow-details.md
└── advanced-features.md
```

**Pattern 3: By Complexity**
```
reference/
├── basics.md
├── intermediate.md
└── advanced.md
```

### Reference Best Practices

1. **One level deep:** Link directly from SKILL.md, don't nest
2. **Clear headers:** Use headers for scanability
3. **Table of contents:** For files >100 lines, include TOC at top
4. **Consistent format:** Use same markdown style across all references

---

## Template Files

### Purpose

Provide structured output formats for the skill to follow.

### Example Structure

```
templates/
├── basic-report.md
├── detailed-report.md
└── summary-template.md
```

### Template Format

**Basic template:**
```markdown
# [Title]

## Summary
[Brief overview]

## Details
[Detailed information]

## Conclusion
[Final thoughts]
```

**Advanced template with placeholders:**
```markdown
# {{TITLE}}

**Date:** {{DATE}}
**Author:** {{AUTHOR}}

## Executive Summary
{{SUMMARY}}

## Key Findings
1. {{FINDING_1}}
2. {{FINDING_2}}
3. {{FINDING_3}}

## Recommendations
- {{RECOMMENDATION_1}}
- {{RECOMMENDATION_2}}

## Conclusion
{{CONCLUSION}}
```

---

## Example Files

### Purpose

Show concrete examples of skill usage.

### Structure

```
examples/
├── simple-example.md
├── complex-example.md
└── edge-case-example.md
```

### Example Format

```markdown
# Example: [Description]

## Scenario
[Context and setup]

## Input
[What was provided]

## Process
[Steps taken]

## Output
[Result generated]

## Notes
[Additional observations]
```

---

## Scripts Directory

### Purpose

Store executable code that the skill uses.

### Supported Languages

- **Python** (.py)
- **JavaScript/Node.js** (.js)
- **Bash** (.sh)

### Structure

```
scripts/
├── validate.py
├── process_data.js
└── cleanup.sh
```

### Script Requirements

1. **Clear purpose:** Script should solve one problem
2. **Error handling:** Handle errors explicitly
3. **Documentation:** Include comments explaining logic
4. **Dependencies:** List required packages in SKILL.md

### Referencing Scripts

**In SKILL.md:**

```markdown
## Validation Process

1. Extract data from input
2. Run validation: `python scripts/validate.py data.json`
3. Review validation report
4. Fix any errors
5. Re-run validation
```

---

## Resources Directory

### Purpose

Store data files, configs, assets, and other materials.

### Common Files

```
resources/
├── data.json          ← Data files
├── config.yaml        ← Configuration
├── style.css          ← Styling
└── assets/            ← Images, logos, etc.
    ├── logo.png
    └── banner.jpg
```

### Resource Best Practices

1. **Keep files small:** Large files consume tokens when loaded
2. **Use standard formats:** JSON, YAML, CSV, PNG, etc.
3. **Document usage:** Explain in SKILL.md what each resource is for
4. **Organize by type:** Group similar resources in subdirectories

---

## ZIP File Structure

When uploading to Claude.ai, the skill must be zipped correctly.

### Correct Structure

```
skill-name.zip
└── skill-name/          ← Folder is ZIP root
    ├── SKILL.md
    ├── reference/
    └── templates/
```

**Critical:** The ZIP root must contain the skill folder, not the files directly.

### Common Mistake

❌ **Wrong:**
```
skill-name.zip
├── SKILL.md            ← Files directly in ZIP root
├── reference/
└── templates/
```

✅ **Correct:**
```
skill-name.zip
└── skill-name/         ← Folder containing files
    ├── SKILL.md
    ├── reference/
    └── templates/
```

---

## File Paths

### Always Use Forward Slashes

✅ **Correct:**
- `reference/guide.md`
- `scripts/helper.py`
- `resources/data.json`

❌ **Wrong:**
- `reference\guide.md`
- `scripts\helper.py`
- `resources\data.json`

**Reason:** Skills run on Linux, which uses forward slashes. Windows backslashes will fail.

---

## Progressive Disclosure Architecture

### How It Works

**Tier 1: Metadata (Always Loaded)**
- YAML frontmatter scanned at startup
- ~20-50 tokens per skill
- Used for relevance matching

**Tier 2: Core Content (Loaded When Relevant)**
- SKILL.md body loaded when skill activated
- Should be concise (~200-300 lines)
- Points to detailed references

**Tier 3: Reference Content (Loaded On-Demand)**
- Reference files loaded only when needed
- Can be extensive without context penalty
- Claude decides what to load based on task

### Example Flow

1. **User:** "Analyze this Excel file"
2. **Claude:** Scans all skill metadata
3. **Claude:** Finds `excel-analysis` skill (description matches)
4. **Claude:** Loads `SKILL.md` from `excel-analysis/`
5. **Claude:** Sees reference to `reference/pivot-tables.md`
6. **Claude:** User needs pivot table → Loads that reference file
7. **Claude:** Performs analysis

**Token efficiency:** Only loaded what was needed for this specific task.

---

## Length Guidelines

### SKILL.md Body
- **Optimal:** 200-300 lines
- **Maximum:** 500 lines
- **If longer:** Split content into reference files

### Reference Files
- **No strict limit** (loaded on-demand)
- **For files >100 lines:** Include table of contents at top
- **Best practice:** Keep focused on one topic per file

### Description Field
- **Technical max:** 1024 characters
- **Recommended:** 180 characters
- **Safety margin:** Leaves room for future updates

---

## Quality Checklist

Before finalizing your structure, verify:

### File Structure
- [ ] Skill directory named descriptively
- [ ] SKILL.md exists in root of skill directory
- [ ] Subdirectories use standard names (reference/, templates/, etc.)
- [ ] All paths use forward slashes
- [ ] ZIP structure is correct (folder in root, not files)

### YAML Frontmatter
- [ ] Frontmatter uses correct YAML syntax (--- delimiters)
- [ ] `name` field uses lowercase-with-hyphens
- [ ] `name` is under 64 characters
- [ ] `description` includes what + when
- [ ] `description` is under 180 characters (recommended)
- [ ] Optional fields (license, allowed-tools) formatted correctly

### Content Organization
- [ ] SKILL.md is under 500 lines
- [ ] Detailed content moved to reference/ files
- [ ] Reference files linked directly from SKILL.md (one level)
- [ ] File names are descriptive, not generic

### Best Practices
- [ ] No time-sensitive information
- [ ] Consistent terminology throughout
- [ ] Progressive disclosure used appropriately
- [ ] Examples are concrete
- [ ] Templates are clear and usable

---

## Common Issues and Solutions

### Issue: Skill doesn't activate

**Possible causes:**
- Description doesn't include clear trigger keywords
- Description is too vague
- Name doesn't match expected pattern

**Solutions:**
- Add specific terms to description
- Include "Use when [specific scenarios]"
- Test with varied phrasings

---

### Issue: Content doesn't load

**Possible causes:**
- Reference files nested too deep
- File paths use backslashes
- Files not in ZIP correctly

**Solutions:**
- Keep references one level deep from SKILL.md
- Use forward slashes for all paths
- Verify ZIP structure (folder in root)

---

### Issue: Skill is too slow

**Possible causes:**
- SKILL.md body is too long
- Not using progressive disclosure
- Loading unnecessary content

**Solutions:**
- Move detailed content to reference/ files
- Keep SKILL.md under 500 lines
- Organize by domain to load only relevant content

---

## Examples by Complexity

### Simple Skill Example

```
/simple-skill/
└── SKILL.md            (200 lines, self-contained)
```

**Use when:** Workflow is straightforward, no extensive details needed.

---

### Standard Skill Example

```
/standard-skill/
├── SKILL.md            (250 lines, references guides)
├── reference/
│   ├── setup.md
│   └── workflow.md
└── templates/
    └── output-template.md
```

**Use when:** Workflow needs detailed explanations and templates.

---

### Advanced Skill Example

```
/advanced-skill/
├── SKILL.md            (300 lines, orchestrates everything)
├── reference/
│   ├── domain1.md
│   ├── domain2.md
│   └── advanced-features.md
├── templates/
│   ├── basic.md
│   └── advanced.md
├── examples/
│   ├── example1.md
│   └── example2.md
├── scripts/
│   └── validate.py
└── resources/
    └── config.json
```

**Use when:** Skill covers multiple domains, includes code, needs extensive examples.

---

## Final Recommendations

1. **Start simple:** Begin with just SKILL.md, add structure as needed
2. **Organize progressively:** Move content to references when SKILL.md grows
3. **Test thoroughly:** Verify skill activates with varied prompts
4. **Iterate based on usage:** Refine structure as you observe Claude's behavior
5. **Document everything:** Clear file names and internal documentation help both Claude and future you

---

**Remember:** Structure serves clarity. Don't add complexity unless it improves usability.
