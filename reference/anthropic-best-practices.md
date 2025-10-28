# Anthropic Best Practices for Skills

Official guidelines and best practices from Anthropic for creating effective skills.

**Source:** Based on official Anthropic documentation, engineering blog posts, and GitHub repository examples.

---

## Core Principles

### 1. Concise is Key

**The context window is a public good.**

Your skill shares the context window with:
- The system prompt
- Conversation history
- Other skills' metadata
- The user's actual request

**Before adding content, ask:**
- "Does Claude really need this explanation?"
- "Can I assume Claude knows this?"
- "Does this paragraph justify its token cost?"

**Guideline:** Keep SKILL.md body **under 500 lines** for optimal performance.

---

### 2. Progressive Disclosure

**Don't load everything at once.**

Skills operate through a two-tier system:

**Tier 1: Metadata (Always Scanned)**
- YAML frontmatter with `name` and `description`
- Minimal context usage (~20-50 tokens per skill)
- Claude scans ALL available skills' metadata at startup

**Tier 2: Full Content (Loaded When Needed)**
- Markdown body accessed only if skill deemed relevant
- Can be extensive without impacting performance when not used
- Reference files loaded on-demand

**This allows many installed skills without overwhelming Claude's context.**

**Pattern:** SKILL.md should serve as a high-level guide (like a table of contents) that points Claude to detailed materials as needed.

---

### 3. Domain Organization

**For skills with multiple domains, organize by domain.**

When a user asks about sales metrics, Claude should only need to read sales-related content—not finance, marketing, or product data.

**Structure example:**
```
reference/
├── sales-analysis.md      ← Only loaded for sales queries
├── finance-reports.md     ← Only loaded for finance queries
└── marketing-metrics.md   ← Only loaded for marketing queries
```

**Benefit:** Keeps token usage low and context focused.

---

### 4. Keep References One Level Deep

**All reference files should link directly from SKILL.md.**

✅ **Good:**
```
SKILL.md → references reference/guide.md
```

❌ **Bad:**
```
SKILL.md → references reference/index.md → references reference/detailed-guide.md
```

**Why:** Claude may partially read nested files (using commands like `head -100`), resulting in incomplete information.

---

## YAML Frontmatter Requirements

Every SKILL.md must begin with YAML frontmatter:

```yaml
---
name: skill-name-here
description: Clear description of what it does and when to use it
---
```

### Required Fields

**name** (64 characters max)
- Human-readable name of the skill
- Use lowercase-with-hyphens format
- Use gerund form (verb + -ing): "Processing PDFs", "Analyzing Data"

**Examples:**
- ✅ Good: "processing-pdfs", "analyzing-spreadsheets", "managing-databases"
- ❌ Avoid: "PDF Processing", "helper", "utils", "tools"

**description** (1024 characters max, recommend 180 for safety)
- **MOST CRITICAL FIELD** - controls skill activation
- Must include BOTH: what it does + when to use it
- Be specific with key terms that trigger the skill
- This is what Claude reads to determine if skill is relevant

**Examples:**

✅ **Good:**
```yaml
description: Analyzes Excel spreadsheets, creates pivot tables, generates charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

✅ **Good:**
```yaml
description: Extracts text and tables from PDF files, fills forms, merges documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.
```

❌ **Avoid:**
```yaml
description: Processes Excel files
```
(Too vague, doesn't say when to use)

❌ **Avoid:**
```yaml
description: I can help you process Excel files and create reports
```
(First-person voice, not concise)

---

### Optional Fields

**allowed-tools:** Restrict which tools the skill can use
```yaml
allowed-tools:
  - bash_tool
  - str_replace
  - view
```

**license:** Specify license if sharing publicly
```yaml
license: Apache-2.0
```

---

## File Structure Guidelines

### Recommended Structure

```
/skill-name/
├── SKILL.md                    ← Core instructions (~200-300 lines)
├── reference/                  ← Detailed guides
│   ├── domain1.md
│   └── domain2.md
├── templates/                  ← Templates (optional)
│   └── template.md
├── examples/                   ← Examples (optional)
│   └── example.md
├── scripts/                    ← Executable code (optional)
│   └── helper.py
└── resources/                  ← Additional materials (optional)
    └── data.json
```

### Naming Conventions

**Use descriptive, consistent names:**

✅ **Good:**
- `reference/form_validation_rules.md`
- `reference/sales_analysis.md`
- `scripts/validate_data.py`

❌ **Bad:**
- `reference/doc1.md`
- `reference/file2.md`
- `scripts/temp.py`

**Use forward slashes, not backslashes:**
- ✅ `reference/guide.md`, `scripts/helper.py`
- ❌ `reference\guide.md`, `scripts\helper.py`

---

## Content Guidelines

### 1. Avoid Time-Sensitive Information

Don't include information that will become outdated.

❌ **Bad (will become wrong):**
```markdown
As of 2024, the latest version of Python is 3.12.
```

✅ **Good (timeless):**
```markdown
Check the official Python website for the latest version.
```

---

### 2. Use Consistent Terminology

Choose one term and use it throughout.

✅ **Good (consistent):**
- Always "API endpoint"
- Always "field"
- Always "extract"

❌ **Bad (inconsistent):**
- Mix "API endpoint", "URL", "API route", "path"
- Mix "field", "box", "element", "control"
- Mix "extract", "pull", "get", "retrieve"

---

### 3. Set Appropriate Degrees of Freedom

Match specificity to the task's fragility.

**High freedom (text-based instructions):** Use when multiple approaches are valid
**Medium freedom (structured guidelines):** Use when a pattern exists but some variation is acceptable
**Low freedom (strict rules/code):** Use when operations are fragile and consistency is critical

**Analogy:**
- **Narrow bridge with cliffs:** Only one safe way forward → Provide exact instructions (low freedom)
- **Open field:** Many paths lead to success → Give general direction (high freedom)

---

### 4. Provide Context Without Over-Explaining

**Balance expertise assumption with necessary detail.**

✅ **Good:**
```markdown
Use the `analyze_form.py` script to extract field names and types from the PDF.
```

❌ **Over-explains (Claude already knows Python):**
```markdown
Python is a programming language. Use the `analyze_form.py` script, which is written in Python, to extract field names and types from the PDF. Python scripts are executed using the python command.
```

---

## Progressive Disclosure Patterns

### Pattern 1: High-Level Guide with References

**SKILL.md (high-level):**
```markdown
## PDF Form Filling Process

1. Extract form fields using visual analysis
2. Validate field structure (see reference/validation_rules.md)
3. Create changes plan (see reference/change_format.md)
4. Apply changes to PDF
```

**reference/validation_rules.md (detailed):**
```markdown
# PDF Form Validation Rules

## Required Fields
All forms must include:
- Field name (unique identifier)
- Field type (text, checkbox, dropdown, etc.)
- Current value (if any)

[... detailed rules ...]
```

---

### Pattern 2: Domain-Specific Organization

**When skill covers multiple domains, separate by domain.**

**SKILL.md:**
```markdown
## Data Analysis Workflows

For sales analysis: See reference/sales_analysis.md
For finance reports: See reference/finance_reports.md
For marketing metrics: See reference/marketing_metrics.md
```

**Benefit:** Claude loads only relevant domain content, keeping context focused.

---

### Pattern 3: Conditional Details

**Show basic content, link to advanced content.**

**SKILL.md:**
```markdown
## Basic Usage
Run the analysis script: `python analyze.py`

## Advanced Configuration
For custom parameters, see reference/advanced_config.md
```

---

## Workflows and Feedback Loops

### Use Workflows for Complex Tasks

Break operations into clear, sequential steps.

**Example: Research Synthesis Workflow**
```markdown
## Research Process

1. **Search Phase**
   - Identify key terms
   - Perform initial searches
   - Collect relevant sources

2. **Analysis Phase**
   - Review each source
   - Extract key findings
   - Identify patterns

3. **Synthesis Phase**
   - Combine findings
   - Resolve conflicts
   - Create final summary
```

---

### Implement Feedback Loops

**Common pattern: Run validator → fix errors → repeat**

This greatly improves output quality.

**Example: Document Editing Process**
```markdown
## Document Editing Workflow

1. Draft content following guidelines
2. Run validation script: `python validate.py document.md`
3. Review error report
4. Fix identified issues
5. Run validation again
6. Repeat until no errors
7. Finalize document
```

**Why this works:** Catches errors early, provides objective verification, enables iteration.

---

## Common Patterns

### 1. Template Pattern

Provide templates for structured output.

**Example:**
```markdown
## Output Format

Generate reports in this format:

# [Report Title]

## Executive Summary
[2-3 sentence overview]

## Key Findings
1. [Finding 1]
2. [Finding 2]
3. [Finding 3]

## Recommendations
- [Recommendation 1]
- [Recommendation 2]

## Conclusion
[Final thoughts]
```

---

### 2. Examples Pattern

Show concrete input/output pairs.

**Example:**
```markdown
## Examples

### Example 1: Simple Query
**Input:** "Show me Q1 revenue"
**Output:** Revenue report for Jan-Mar 2024

### Example 2: Comparative Query
**Input:** "Compare Q1 vs Q2 revenue"
**Output:** Side-by-side comparison with percentage change
```

---

### 3. Conditional Workflow Pattern

Guide through decision points.

**Example:**
```markdown
## Decision Flow

**If data includes dates:**
→ Sort chronologically
→ Calculate trends

**If data is categorical:**
→ Group by category
→ Calculate per-category totals

**If data is mixed:**
→ Separate into date-based and categorical
→ Process each independently
→ Combine results
```

---

## Skills with Executable Code

### 1. Solve, Don't Punt

Scripts should handle errors explicitly, not punt to Claude.

❌ **Bad (punts to Claude):**
```python
def validate(data):
    if not data:
        return "Error: No data provided"  # Claude has to handle this
```

✅ **Good (handles error):**
```python
def validate(data):
    if not data:
        print("ERROR: No data provided")
        print("Please provide data in format: {'field': 'value'}")
        sys.exit(1)
```

---

### 2. Provide Utility Scripts

Even if Claude could write it, pre-made scripts offer advantages:
- More reliable than generated code
- Save tokens (no code in context)
- Save time (no generation needed)
- Ensure consistency

**Indicate usage intent clearly:**
- "Run `analyze_form.py` to extract fields" (execute)
- "See `analyze_form.py` for the extraction algorithm" (read as reference)

---

### 3. Package Dependencies

**claude.ai:** Can install packages from npm and PyPI
**Anthropic API:** Has no network access, no runtime package installation

**Always:**
- List required packages in SKILL.md
- Verify packages are available in the execution environment
- Document any pre-installation requirements

---

## Testing Checklist

Before sharing a skill, verify:

### Core Quality
- [ ] Description is specific and includes key terms
- [ ] Description includes both "what it does" and "when to use it"
- [ ] SKILL.md body is under 500 lines
- [ ] Additional details are in separate reference files (if needed)
- [ ] No time-sensitive information
- [ ] Consistent terminology throughout
- [ ] Examples are concrete, not abstract
- [ ] File references are one level deep from SKILL.md
- [ ] Progressive disclosure used appropriately

### Workflows
- [ ] Complex tasks broken into clear steps
- [ ] Workflows have feedback loops where appropriate
- [ ] Validation/verification steps for critical operations

### Code and Scripts (if applicable)
- [ ] Scripts solve problems rather than punt to Claude
- [ ] Error handling is explicit and helpful
- [ ] Required packages listed and verified as available
- [ ] Scripts have clear documentation
- [ ] No Windows-style paths (all forward slashes)

### Testing
- [ ] At least 3 evaluation scenarios created
- [ ] Tested with Haiku, Sonnet, and Opus
- [ ] Tested with real usage scenarios
- [ ] Team feedback incorporated (if applicable)

---

## Evaluation-Driven Development

**Build evaluations BEFORE extensive documentation.**

### Process

1. **Identify gaps:** Run Claude on tasks without the skill. Document failures.
2. **Create evaluations:** Build 3 scenarios that test these gaps.
3. **Establish baseline:** Measure Claude's performance without the skill.
4. **Write minimal instructions:** Create just enough to pass evaluations.
5. **Iterate:** Execute evaluations, compare against baseline, refine.

**Why this works:** Ensures you're solving actual problems, not imagined ones.

---

## Iterative Development with Claude

**Work with two Claude instances:**

**Claude A (The Expert):** Helps create and refine the skill
**Claude B (The Tester):** Tests the skill in real tasks

**Process:**
1. Complete a task with Claude A (note repeated context you provide)
2. Ask Claude A to create a skill from that pattern
3. Review for conciseness
4. Test with Claude B on similar tasks
5. Observe Claude B's behavior
6. Return to Claude A with improvement suggestions
7. Iterate based on real usage

---

## Anti-Patterns to Avoid

### ❌ Don't Do These

1. **Windows-style paths**
   - ❌ `scripts\helper.py`
   - ✅ `scripts/helper.py`

2. **Offering too many options**
   - Don't list 5 different approaches unless necessary
   - Provide one recommended approach, mention alternatives only if relevant

3. **Time-sensitive information**
   - Don't say "As of 2024..." or "Currently..."
   - Use timeless phrasing or link to live documentation

4. **Inconsistent terminology**
   - Pick one term per concept and stick with it

5. **Deeply nested references**
   - Keep all references one level deep from SKILL.md

6. **Over-explaining basics**
   - Claude already knows common programming concepts
   - Focus on domain-specific or unusual information

7. **Vague descriptions**
   - "Helper" and "Utils" don't tell Claude when to activate
   - Be specific about capabilities and use cases

---

## Key Takeaways

1. **Concise is key:** Under 500 lines in SKILL.md
2. **Description is critical:** This controls skill activation
3. **Progressive disclosure:** High-level guide → detailed references
4. **One level deep:** Don't nest references
5. **Domain organization:** Split by domain for focus
6. **Evaluation first:** Build tests before extensive docs
7. **Iterate with Claude:** Use two instances (expert + tester)
8. **Test thoroughly:** 3+ scenarios, multiple models

---

## Official Resources

- **Documentation:** https://docs.claude.com/en/docs/agents-and-tools/agent-skills
- **GitHub Repository:** https://github.com/anthropics/skills
- **Engineering Blog:** https://anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- **Support Articles:** https://support.claude.com (search for "skills")

**Note:** Skill standards and features may evolve. Check official resources periodically for updates.
