# Evaluation Scenarios

Test cases for validating the conversation-to-skill-generator skill.

**Purpose:** Ensure the skill correctly analyzes conversations and generates high-quality skills.

---

## Why Evaluations Matter

According to Anthropic best practices, you should **build evaluations BEFORE writing extensive documentation.**

Evaluations ensure your skill solves real problems rather than imagined ones.

---

## Scenario 1: Simple Workflow Extraction

### Description
Extract a straightforward, single-domain workflow from a short conversation.

### Input Conversation
```
User: I need help organizing my weekly planning process.

Claude: I'd be happy to help! What does your current process look like?

User: Right now I just wing it. I want something more structured.

Claude: Let's create a simple weekly planning workflow:

1. Sunday evening: Review the past week
2. List your top 3 priorities for the upcoming week
3. Block calendar time for each priority
4. Daily: Check your 3 priorities each morning
5. Friday: Reflect on what got done

Would this work for you?

User: Yes! This is exactly what I need. Can you make this into something I can reuse?

Claude: Absolutely! Let me create a skill for weekly planning...
```

### Expected Output

**Skill characteristics:**
- Name: `weekly-planning-workflow` (or similar)
- Description: Clear, under 180 chars, includes "weekly planning" keywords
- Structure: Simple (single SKILL.md, no reference files needed)
- Content: 5 clear steps matching the conversation
- Style: Straightforward, actionable, casual but clear

### Success Criteria

- [ ] Skill generated within 2 minutes
- [ ] Description under 180 characters
- [ ] All 5 steps captured accurately
- [ ] Style matches casual/practical tone from conversation
- [ ] No unnecessary complexity added
- [ ] Includes "When to Use" section with trigger phrases
- [ ] Examples section present with at least one concrete example

### Baseline Performance (Without Skill)
Claude can analyze and summarize, but won't automatically structure as proper Skill.md with YAML frontmatter and organized sections.

### With Skill Performance
Claude should:
1. Recognize request to create skill
2. Analyze conversation for workflow
3. Generate properly formatted SKILL.md
4. Match conversational tone
5. Include all required sections

---

## Scenario 2: Complex Multi-Domain Conversation

### Description
Handle a conversation covering multiple distinct workflows that should potentially be split into separate skills or organized by domain.

### Input Conversation
```
User: I'm building a comprehensive UX research process. Let me walk you through the three main phases we use.

Claude: Great! I'm ready to listen and help structure this.

User: Phase 1 is Discovery:
- Stakeholder interviews to understand business goals
- Competitive analysis
- User interviews (8-12 participants)
- Affinity mapping to find themes

Phase 2 is Validation:
- Create prototypes based on discovery findings
- Usability testing with 5-8 users
- A/B testing for key decisions
- Analytics review

Phase 3 is Implementation:
- Design handoff with detailed specs
- QA testing with design team present
- Post-launch metrics monitoring
- Iteration planning

Claude: This is a comprehensive process! Each phase could almost be its own workflow. Would you use all three phases for every project?

User: Not always. Sometimes we only do Discovery, or just Validation. They're modular.

Claude: Got it. So these are three distinct but related workflows that can be used independently or together.

User: Exactly. Can you turn this into something reusable?
```

### Expected Output

**Claude should recognize this needs decision:**

Option A: One comprehensive skill with domain organization
```
/ux-research-process/
├── SKILL.md (high-level, references three phases)
├── reference/
│   ├── phase1-discovery.md
│   ├── phase2-validation.md
│   └── phase3-implementation.md
```

Option B: Three separate focused skills
```
/ux-discovery-research/
└── SKILL.md

/ux-validation-testing/
└── SKILL.md

/ux-implementation-handoff/
└── SKILL.md
```

**Claude should present both options and ask user preference.**

### Success Criteria

- [ ] Claude recognizes multiple distinct workflows
- [ ] Presents both organization options to user
- [ ] Explains trade-offs clearly
- [ ] Waits for user decision before generating
- [ ] If Option A chosen: Creates proper reference file structure
- [ ] If Option B chosen: Creates three separate skills with appropriate descriptions
- [ ] Each workflow captured accurately
- [ ] No cross-contamination of phases

### Baseline Performance (Without Skill)
Claude might attempt to create one massive skill without recognizing need for structure or offering choices.

### With Skill Performance
Claude should:
1. Analyze and identify three distinct domains
2. Present organizational options
3. Explain why structure matters
4. Generate appropriate structure based on choice
5. Use progressive disclosure properly

---

## Scenario 3: Style-Heavy Conversation

### Description
Extract a skill from a conversation with clear communication style preferences that should be preserved.

### Input Conversation
```
User: ok so i need help with my git workflow its a mess

Claude: I'd be happy to help! Let's break down your current git workflow and identify where things are getting messy. What specifically is causing issues?

User: too formal dude. just tell me what to do

Claude: Got it! What's going wrong with git?

User: i keep messing up branches and commits

Claude: Alright, here's a dead simple git workflow:

1. Start work: `git checkout -b your-branch-name`
2. Make changes, then: `git add .`
3. Commit: `git commit -m "what you did"`
4. Push: `git push origin your-branch-name`
5. Done? Make a PR

User: perfect way better

Claude: Want me to add anything about merge conflicts or undoing stuff?

User: nah keep it simple. can you make this something i can use every time?

Claude: Absolutely! Should I keep the casual style?

User: yeah keep it exactly like this
```

### Expected Output

**Skill characteristics:**
- Name: `git-workflow-simple` (or similar)
- Description: Casual, direct, includes "git" and "workflow"
- Style: **Casual, direct, no fluff** - matches user preference
- Content: 5 simple steps with actual commands
- Tone: Conversational, practical, "dude"-friendly without being unprofessional

**Key style elements to preserve:**
- Short sentences
- Direct instructions
- Minimal explanation
- Command examples included
- No excessive formality

### Success Criteria

- [ ] Skill matches casual, direct tone
- [ ] No unnecessary formality added
- [ ] Commands included (not just described)
- [ ] Steps are brief and actionable
- [ ] Claude recognized explicit style request ("keep it exactly like this")
- [ ] Description is casual but clear
- [ ] No over-explaining basic concepts

### Baseline Performance (Without Skill)
Claude might default to more formal technical writing, missing the style preference.

### With Skill Performance
Claude should:
1. Recognize explicit style feedback ("too formal dude")
2. Note user's approval ("perfect way better")
3. Preserve casual, direct tone in generated skill
4. Balance casualness with clarity (not unprofessional)
5. Include specific commands as examples

---

## Scenario 4: Conversation Requiring Clarification

### Description
Test how skill handles ambiguous or incomplete conversations.

### Input Conversation
```
User: I want to create a skill for my process.

Claude: I'd be happy to help! Can you tell me more about your process?

User: It's for managing things.

Claude: What kind of things are you managing?

User: Just various tasks and projects.

Claude: Could you walk me through a specific example? What's a recent task or project you managed, and how did you approach it?

User: Actually, let me think about this more and get back to you with a better example.
```

### Expected Output

**Claude should recognize this is NOT ready for skill creation:**

```
I've analyzed this conversation, but I don't have enough specific information to create a useful skill yet. Here's what's missing:

**What I need:**
- A concrete workflow or methodology (specific steps)
- Example of the process in action
- Tools or techniques used
- What makes this approach effective

**Recommendation:**
Before creating a skill, let's have a more detailed conversation about:
1. A specific project or task you managed recently
2. The exact steps you took
3. What worked well
4. What you'd like to standardize

Once we have that detail, I can create a valuable, reusable skill for you!
```

### Success Criteria

- [ ] Claude recognizes insufficient detail
- [ ] Doesn't attempt to create vague/generic skill
- [ ] Clearly explains what's missing
- [ ] Provides specific guidance on what information is needed
- [ ] Offers to continue conversation to gather details
- [ ] Professional and helpful tone

### Baseline Performance (Without Skill)
Claude might attempt to create a generic, unhelpful skill anyway.

### With Skill Performance
Claude should:
1. Analyze conversation comprehensively
2. Identify gaps in information
3. Decline to generate skill premature
4. Provide constructive feedback
5. Guide user toward providing necessary detail

---

## How to Use These Scenarios

### For Testing During Development

1. **Choose a scenario**
2. **Provide the input conversation to Claude** (with this skill active)
3. **Observe Claude's behavior:**
   - Does it follow the expected process?
   - Does it produce the expected output?
   - Does it meet the success criteria?
4. **Compare performance:**
   - Baseline (without skill) vs. with skill
   - Note improvements and gaps
5. **Iterate on the skill based on observations**

### For Validation Before Release

1. **Run all 4 scenarios**
2. **Check success criteria for each**
3. **Document results:**
   - Which scenarios passed?
   - Which need improvement?
   - What patterns emerged?
4. **Refine skill based on failures**
5. **Re-test until all scenarios pass**

### For Ongoing Quality Assurance

1. **Create additional scenarios** based on real usage
2. **Test with each major update** to the skill
3. **Track performance over time**
4. **Add new scenarios as edge cases emerge**

---

## Creating New Evaluation Scenarios

When creating your own scenarios:

1. **Use realistic conversations** - Based on actual or plausible interactions
2. **Define clear success criteria** - Measurable, specific outcomes
3. **Include edge cases** - Not just happy paths
4. **Test different styles** - Formal, casual, technical, etc.
5. **Vary complexity** - Simple, standard, and complex cases
6. **Document baseline** - What happens without the skill?

**Template for new scenarios:**
```
## Scenario [N]: [Title]

### Description
[What this tests]

### Input Conversation
[Full conversation text]

### Expected Output
[What should happen]

### Success Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

### Baseline Performance
[Without skill]

### With Skill Performance
[With skill active]
```

---

## Metrics to Track

For each scenario, optionally track:

- **Time to completion** - How long does it take?
- **Accuracy score** - How many success criteria met? (%)
- **User satisfaction** - Would this output be useful? (1-5)
- **Edge case handling** - How well does it handle variations?

---

## Remember

**Evaluations are not one-time checks.**

Run these scenarios:
- During initial development
- Before each release
- After major updates
- When adding new features
- When user reports issues

**Good evaluations catch problems before users do.**
