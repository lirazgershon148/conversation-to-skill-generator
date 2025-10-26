# Quality Checklist

Complete validation checklist for skill creation.

**Use this before finalizing any skill to ensure quality and compliance.**

---

## Pre-Creation Phase

### ✅ Analysis Validation

Before starting skill creation, verify:

- [ ] I've read the entire conversation thoroughly
- [ ] I understand the core workflow/methodology
- [ ] I can identify 3-5 main steps in the process
- [ ] I've identified the tools/resources used
- [ ] I understand the decision-making framework
- [ ] I have concrete examples from the conversation
- [ ] I can see patterns that make this generalizable
- [ ] I've analyzed communication style contextually
- [ ] I understand what tone/approach worked well
- [ ] The workflow is worth capturing (not too specific to one instance)

**If you can't check most boxes:** The conversation may not be ready for skill extraction. Consider asking for clarification or more examples.

---

## YAML Frontmatter Validation

### ✅ Required Fields

- [ ] YAML frontmatter present with `---` delimiters
- [ ] `name` field exists
- [ ] `name` uses lowercase-with-hyphens format
- [ ] `name` uses gerund form (verb + -ing)
- [ ] `name` is under 64 characters
- [ ] `name` is descriptive (not "helper", "utils", etc.)
- [ ] `description` field exists
- [ ] `description` includes "what it does"
- [ ] `description` includes "when to use it"
- [ ] `description` is under 180 characters (recommended safety margin)
- [ ] `description` uses specific trigger keywords
- [ ] `description` avoids first-person ("I can...") and second-person ("You can...")

### ✅ Optional Fields (if used)

- [ ] `allowed-tools` formatted as YAML list
- [ ] `allowed-tools` includes only valid tool names
- [ ] `license` field uses standard license identifier (e.g., MIT, Apache-2.0)
- [ ] All YAML syntax is valid (no syntax errors)

---

## Content Structure Validation

### ✅ SKILL.md Body

- [ ] SKILL.md body is under 500 lines
- [ ] Content is organized with clear headers
- [ ] "When to Use" section exists with trigger phrases
- [ ] Instructions are actionable and clear
- [ ] Steps are in logical sequence
- [ ] Examples are concrete (not abstract)
- [ ] Prerequisites are clearly stated
- [ ] Complex details moved to reference files (if needed)

### ✅ Progressive Disclosure

- [ ] Reference files linked directly from SKILL.md (one level deep)
- [ ] No nested references (reference → reference → content)
- [ ] Each reference file has a clear, descriptive name
- [ ] Reference files organized logically (by domain, topic, or complexity)
- [ ] SKILL.md serves as high-level guide, not full documentation

### ✅ File Organization

- [ ] All file paths use forward slashes (not backslashes)
- [ ] File names are descriptive (not doc1.md, temp.py, etc.)
- [ ] Subdirectories use standard names (reference/, templates/, examples/, scripts/, resources/)
- [ ] No unnecessary files included
- [ ] ZIP structure correct (skill folder in root, not files directly)

---

## Content Quality Validation

### ✅ Clarity and Usability

- [ ] Instructions are clear and actionable
- [ ] No assumed knowledge that should be explained
- [ ] Terminology is consistent throughout
- [ ] Examples illustrate key concepts
- [ ] Workflow steps are sequential and logical
- [ ] Prerequisites are realistic and specific

### ✅ Anthropic Best Practices

- [ ] No time-sensitive information (e.g., "As of 2024...")
- [ ] Consistent terminology (one term per concept)
- [ ] Appropriate level of detail (not over-explaining basics)
- [ ] Feedback loops included for quality-critical tasks
- [ ] Validation steps for error-prone operations
- [ ] Domain organization (if multiple domains)

### ✅ Style and Tone

- [ ] Tone matches successful conversation patterns
- [ ] Balance between user's voice and clarity achieved
- [ ] Not too formal or too casual for the context
- [ ] Professional without being stuffy
- [ ] Personalized without sacrificing usability

---

## Code and Scripts Validation (if applicable)

### ✅ Script Quality

- [ ] Scripts solve problems (don't punt to Claude)
- [ ] Error handling is explicit and helpful
- [ ] Required packages listed in SKILL.md
- [ ] Packages verified as available in execution environment
- [ ] Scripts have clear documentation/comments
- [ ] Script purpose is clearly stated
- [ ] Execution intent clear ("Run script.py" vs "See script.py for algorithm")

### ✅ Code Best Practices

- [ ] No "voodoo constants" (all values justified)
- [ ] Functions have clear names
- [ ] Complex logic is commented
- [ ] Edge cases handled appropriately
- [ ] Scripts return helpful error messages

---

## Template Validation (if applicable)

### ✅ Template Quality

- [ ] Templates provide clear structure
- [ ] Placeholders are obvious (e.g., {{TITLE}}, [Description])
- [ ] Template matches actual skill output format
- [ ] Multiple templates provided if needed (basic/advanced)
- [ ] Templates are complete (not partial)

---

## Example Validation (if applicable)

### ✅ Example Quality

- [ ] Examples are concrete and realistic
- [ ] Examples show full context (input → process → output)
- [ ] Examples illustrate key skill capabilities
- [ ] Multiple examples provided (simple and complex)
- [ ] Examples are from actual conversation or realistic scenarios
- [ ] Examples include notes or observations where helpful

---

## Testing Validation

### ✅ Pre-Upload Testing

- [ ] YAML syntax validated (use online YAML validator)
- [ ] File paths checked (all forward slashes)
- [ ] File references verified (files actually exist)
- [ ] Description length confirmed (<180 chars recommended)
- [ ] Skill name follows conventions
- [ ] All checklist items reviewed
- [ ] Mentally walked through skill workflow

### ✅ Post-Upload Testing

- [ ] Skill uploaded to Claude.ai successfully
- [ ] Skill enabled in Settings > Capabilities
- [ ] Tested with exact trigger phrase from description
- [ ] Tested with varied phrasings
- [ ] Tested with edge cases
- [ ] Reviewed Claude's thinking to confirm activation
- [ ] Verified skill content loads correctly
- [ ] Checked reference files load when needed

### ✅ Iteration Testing

- [ ] At least 3 different prompts tested
- [ ] Tested with different models (if possible)
- [ ] Real-world scenario tested
- [ ] User feedback gathered (if applicable)
- [ ] Refinements made based on testing
- [ ] Re-tested after changes

---

## Evaluation Scenarios (Anthropic Recommended)

### ✅ Evaluation Creation

- [ ] Created at least 3 test scenarios
- [ ] Scenarios represent realistic use cases
- [ ] Each scenario has clear success criteria
- [ ] Baseline performance measured (without skill)
- [ ] Skill performance measured (with skill)
- [ ] Comparison documented

**Example Evaluation Structure:**

```
Scenario 1: [Description]
Input: [...]
Expected Output: [...]
Success Criteria: [...]
Baseline Performance: [...]
With Skill Performance: [...]
```

---

## Security and Privacy Validation

### ✅ Security Checks

- [ ] No hardcoded API keys or credentials
- [ ] No sensitive personal information
- [ ] No proprietary business data
- [ ] No internal URLs or system details
- [ ] All example data is sanitized
- [ ] Scripts don't make unauthorized network calls
- [ ] Dependencies are from trusted sources

### ✅ Privacy Checks

- [ ] No personal names (unless generic examples)
- [ ] No real email addresses
- [ ] No phone numbers
- [ ] No addresses
- [ ] Examples use placeholder data

---

## Description Quality Deep-Dive

**The description is THE MOST CRITICAL field. Do an extra check:**

### ✅ Description Validation

- [ ] Under 180 characters (with buffer for future edits)
- [ ] First half: Clear capability statement
- [ ] Second half: Explicit "Use when..." triggers
- [ ] Includes 3-5 specific keywords that trigger activation
- [ ] Avoids vague terms ("helper", "processor")
- [ ] No marketing language ("amazing", "powerful")
- [ ] No first-person or second-person voice
- [ ] Tested with variations to confirm activation

**Test your description:**
1. Remove it from YAML
2. Read it independently
3. Ask: "Would I know when to activate this skill?"
4. Ask: "Are the keywords clear and specific?"
5. Ask: "Could Claude match this to relevant requests?"

---

## Final Pre-Submission Checklist

### ✅ Comprehensive Review

- [ ] All previous checklist sections completed
- [ ] SKILL.md reviewed for typos/errors
- [ ] All reference files reviewed for accuracy
- [ ] Templates tested with real data
- [ ] Examples verified as accurate
- [ ] Scripts tested and working
- [ ] File structure is logical and clean
- [ ] README.md created (if applicable)
- [ ] ZIP file created correctly
- [ ] Skill ready for upload

---

## Post-Submission Monitoring

### ✅ Real-World Usage Tracking

After skill is live, monitor:

- [ ] Skill activates when expected
- [ ] Skill doesn't activate when not relevant (no false positives)
- [ ] Instructions are followed correctly
- [ ] Reference files load appropriately
- [ ] Output quality meets expectations
- [ ] User feedback is positive
- [ ] No unexpected errors or issues

### ✅ Iteration Based on Usage

- [ ] Track activation patterns
- [ ] Note when skill fails to activate
- [ ] Collect user feedback
- [ ] Identify missing elements
- [ ] Plan improvements
- [ ] Implement refinements
- [ ] Re-test after updates
- [ ] Increment version (if tracking)

---

## Red Flags - Stop and Fix

**If any of these are true, STOP and fix before proceeding:**

🚨 **Critical Issues:**
- ❌ Description over 180 characters
- ❌ SKILL.md over 500 lines (without reference files)
- ❌ YAML syntax errors
- ❌ File paths with backslashes
- ❌ Hardcoded credentials or sensitive data
- ❌ Time-sensitive information ("as of 2024...")
- ❌ Nested references (reference → reference → content)
- ❌ Vague description ("helper", "processor")
- ❌ First/second person in description ("I can...", "You can...")

**Fix these before proceeding with skill creation.**

---

## Quality Score

### Self-Assessment Rubric

Rate your skill (1-5 for each):

**Clarity** (1-5)
- Are instructions crystal clear?
- Can someone else follow them easily?

**Completeness** (1-5)
- Are all necessary steps included?
- Are prerequisites clearly stated?

**Usability** (1-5)
- Is it easy to use?
- Does it feel natural?

**Compliance** (1-5)
- Does it follow all Anthropic best practices?
- Are all technical requirements met?

**Value** (1-5)
- Is this skill genuinely useful?
- Would others benefit from it?

**Total: ___/25**

**Scoring:**
- 20-25: Excellent, ready to share
- 15-19: Good, minor improvements needed
- 10-14: Needs work, address weak areas
- Below 10: Significant issues, revisit fundamentals

---

## Quick Reference: Must-Have Elements

Every skill MUST have:

1. ✅ YAML frontmatter with name + description
2. ✅ Description under 180 chars with "what" + "when"
3. ✅ SKILL.md under 500 lines
4. ✅ Clear "When to Use" section
5. ✅ Actionable instructions
6. ✅ Concrete examples
7. ✅ Correct file structure (forward slashes)
8. ✅ Proper ZIP structure (folder in root)

Every skill SHOULD have:

- Evaluation scenarios (3+)
- Reference files for detailed content
- Templates for structured output
- Best practices section
- Troubleshooting guidance

---

## Checklist Usage Tips

**Before creation:**
- Review "Pre-Creation Phase" and "Analysis Validation"
- Ensure conversation is ready for extraction

**During creation:**
- Check "YAML Frontmatter" and "Content Structure" sections
- Validate quality as you build

**Before upload:**
- Complete "Pre-Upload Testing" section
- Do "Final Pre-Submission Checklist"

**After upload:**
- Follow "Post-Upload Testing" steps
- Monitor with "Post-Submission Monitoring"

**On each iteration:**
- Re-check relevant sections
- Track improvements over time

---

## Remember

**Quality > Speed**

Taking time to validate thoroughly prevents:
- Skills that don't activate
- Confusing instructions
- Poor user experience
- Need for extensive rework

**A well-validated skill works reliably and feels polished.**

---

**This checklist is your quality gate. Use it every time you create a skill.**
