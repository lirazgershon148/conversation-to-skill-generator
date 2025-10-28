# Analysis Framework

Complete guide for analyzing conversations to extract skills.

---

## Overview

When analyzing a conversation for skill extraction, you need to examine **two parallel dimensions:**

1. **Content Analysis** - What the conversation is about (workflow, methodology, tools)
2. **Style Analysis** - How the conversation flows (communication patterns, tone, preferences)

Both are essential for creating a skill that is both functionally correct and feels natural to the user.

---

## Part 1: Content Analysis

### What to Look For

**1. Purpose & Goals**
- What problem was the conversation trying to solve?
- What was the end objective?
- Was there a clear outcome or deliverable?

**Questions to ask:**
- "What was this conversation really about at its core?"
- "What would someone gain from replicating this workflow?"

---

**2. Workflows & Processes**
- Are there clear steps or stages?
- Is there a logical sequence?
- Are certain steps dependent on others?

**Questions to ask:**
- "Can I map out a step-by-step process?"
- "Which steps are critical vs. optional?"
- "Is there a natural order to these actions?"

---

**3. Tools & Resources**
- What technologies, frameworks, or platforms were mentioned?
- What resources were referenced or used?
- Are there specific tools that are central to the workflow?

**Questions to ask:**
- "What tools are essential for this workflow?"
- "Are there alternatives, or is a specific tool required?"
- "What knowledge/access does someone need?"

---

**4. Decision Frameworks**
- How were choices made during the conversation?
- Were there criteria for selecting approaches?
- What trade-offs were considered?

**Questions to ask:**
- "When faced with options, how were decisions made?"
- "What principles guided the choices?"
- "Are there rules of thumb that emerged?"

---

**5. Best Practices**
- What worked particularly well?
- Were there mistakes that were corrected?
- What should definitely be repeated?

**Questions to ask:**
- "What would I do the same way next time?"
- "What shortcuts or tips emerged?"
- "What should be avoided?"

---

**6. Examples & Use Cases**
- Are there concrete examples in the conversation?
- What real scenarios were discussed?
- Can these examples help others understand?

**Questions to ask:**
- "What specific examples were used?"
- "Would these examples help someone else?"
- "Are there additional examples needed?"

---

**7. Key Patterns**
- Are there recurring themes?
- Do certain approaches appear multiple times?
- Is there a signature method or style?

**Questions to ask:**
- "What keeps coming up?"
- "Is there a 'way of doing things' here?"
- "What makes this approach distinctive?"

---

### Content Analysis Checklist

After reading the conversation, answer:

- [ ] I can clearly describe what this conversation achieved
- [ ] I can identify 3-5 main steps in the workflow
- [ ] I understand which tools/resources are essential
- [ ] I can explain the decision-making process used
- [ ] I know what made this approach successful
- [ ] I have concrete examples to include
- [ ] I can see patterns that make this generalizable

**If you can't check most of these boxes**, the conversation may not yet be ready for skill extraction. Consider asking the user for clarification or more examples.

---

## Part 2: Style Analysis (Contextual)

### The Key Principle

**Don't analyze style in isolation—understand the conversation dynamics.**

Style analysis isn't about counting formal vs. casual words. It's about understanding:
- What communication pattern emerged when the conversation worked well?
- How did the user respond to different approaches?
- What tone created smooth, productive exchanges?

---

### What to Look For

**1. Communication Flow**
- When did the conversation flow smoothly vs. feel awkward?
- Where did the user seem engaged vs. confused?
- What rhythm emerged naturally?

**Look for:**
- Moments where user said "exactly!" or "perfect"
- Exchanges that led to quick understanding
- Times when user corrected or simplified Claude's language

---

**2. User's Natural Voice**
- How does the user express themselves?
- What vocabulary do they naturally use?
- What's their baseline level of formality?

**Observe:**
- Are they technical or non-technical in their language?
- Do they use industry jargon or plain language?
- Are they brief/direct or detailed/thorough?

---

**3. Claude's Successful Patterns**
- When did Claude's responses work particularly well?
- What tone or structure seemed to resonate?
- Were there specific phrasings that the user appreciated?

**Notice:**
- Did user thank Claude for a particular explanation style?
- Did they copy/adopt specific phrasings?
- Did they explicitly say "I like how you explained that"?

---

**4. User Feedback Signals**

**Positive signals (style is working):**
- User builds on Claude's response without questioning
- "Exactly", "Perfect", "Yes, that's it"
- User adopts Claude's terminology
- Smooth back-and-forth without clarifications
- User asks to continue in same style

**Negative signals (style needs adjustment):**
- "Can you simplify that?"
- "What do you mean by [technical term]?"
- User restates in their own (simpler) words
- Requests for examples/analogies
- "Too much detail" or "Can you be more specific?"

---

**5. Effective Balance**
- Where did formality/casualness land naturally?
- What level of technical detail worked?
- How much structure vs. flexibility was appreciated?

**Identify the sweet spot:**
- Too formal → user kept simplifying
- Too casual → user added more rigor
- Just right → smooth, productive flow

---

### Style Analysis Framework

Ask yourself these questions:

**About the user:**
1. How technical is their natural vocabulary?
2. Do they prefer brief answers or detailed explanations?
3. Are they comfortable with jargon or do they prefer plain language?
4. Do they like structured lists or narrative prose?

**About the conversation dynamics:**
1. When Claude was formal/technical, how did user respond?
2. When Claude was casual/simple, how did user respond?
3. What explanation style led to "aha!" moments?
4. What pattern emerged in successful exchanges?

**About the right balance:**
1. What tone felt most natural by the end?
2. Which approach led to least confusion?
3. What communication style would serve future users best?

---

### Contextual Style Guidelines

**Scenario 1: User Kept Simplifying Claude's Language**
→ The skill should be more casual/accessible
→ Avoid excessive jargon
→ Use analogies and examples
→ Shorter sentences, clear language

**Scenario 2: User Added Technical Detail**
→ The skill should be more formal/technical
→ Include precise terminology
→ Assume technical knowledge
→ Detailed, comprehensive explanations

**Scenario 3: Smooth Flow Without Adjustments**
→ The emerged pattern worked well
→ Match that balance in the skill
→ Maintain the same level of detail
→ Keep similar structure/format

**Scenario 4: User Explicitly Praised a Style**
→ That's your template
→ Replicate that approach
→ Note specific phrasings they liked
→ Use similar examples/analogies

---

### Style Analysis Checklist

After reading the conversation, answer:

- [ ] I understand the user's baseline communication style
- [ ] I can identify when Claude's responses worked well
- [ ] I noticed what the user corrected or adjusted
- [ ] I can see a pattern in successful exchanges
- [ ] I know what tone felt most natural
- [ ] I understand the appropriate level of formality
- [ ] I have examples of phrasings that resonated

**Remember:** Style should serve clarity, not override it. Never sacrifice usability to match style.

---

## Part 3: Integration (Content + Style)

### Bringing It Together

Once you've analyzed both content and style, you need to synthesize:

**The skill should:**
1. **Functionally capture** the workflow/methodology (content)
2. **Communicate naturally** in a way that matches the user (style)
3. **Balance both** - never sacrifice clarity for style matching

---

### Integration Questions

**Before generating the skill, ask:**

1. **Content clarity:** Will someone else understand this workflow?
2. **Style appropriateness:** Does this tone match how the user communicates?
3. **Practical usability:** Can someone actually follow these instructions?
4. **Balance check:** Did I sacrifice functionality for style (or vice versa)?

---

### Red Flags to Watch For

**Over-indexing on style:**
- Skill becomes too casual and loses clarity
- Instructions are vague to match conversational tone
- Technical precision is sacrificed for "voice"

**Under-indexing on style:**
- Skill feels generic and impersonal
- Doesn't reflect how the user actually works
- Feels like it could be for anyone

**Goldilocks zone:**
- Clear, actionable instructions in the user's natural voice
- Maintains precision while feeling personalized
- Someone else could use this AND it feels "right" to the original user

---

## Practical Analysis Workflow

### Step-by-Step Process

**Step 1: First Read (Get the Big Picture)**
- Read entire conversation without taking notes
- Just absorb the flow and content
- Get a sense of what happened

**Step 2: Content Scan (What)**
- Re-read with focus on workflow/methodology
- Identify key steps, tools, decisions
- Note patterns and best practices
- Extract concrete examples

**Step 3: Style Scan (How)**
- Re-read with focus on communication
- Notice tone, formality, technical level
- Identify successful vs. awkward exchanges
- Look for user feedback signals

**Step 4: Key Moments (Turning Points)**
- Find 2-3 moments where things "clicked"
- What made those moments successful?
- What can you learn from them?

**Step 5: Synthesis (Integration)**
- Combine content and style insights
- Identify the "golden thread" - what makes this skill unique?
- Determine appropriate structure (simple vs. advanced)
- Plan the skill outline

**Step 6: Validation (Reality Check)**
- Would someone else benefit from this?
- Is it generalizable enough?
- Is it specific enough to be useful?
- Does it capture both what and how?

---

## Common Pitfalls to Avoid

**1. Over-generalizing**
- Making the skill too abstract
- Losing the specific insights that made the conversation valuable
- Solution: Include concrete examples from the actual conversation

**2. Over-specifying**
- Making it too narrow for reuse
- Including details specific to one instance
- Solution: Ask "Would this apply to similar situations?"

**3. Ignoring Style**
- Creating generic instructions
- Not reflecting how the user actually works
- Solution: Review successful exchanges for tone patterns

**4. Over-matching Style**
- Sacrificing clarity for voice
- Making instructions vague to sound casual
- Solution: Clarity first, then add natural voice

**5. Missing the "Why"**
- Documenting steps without explaining reasoning
- Not capturing decision frameworks
- Solution: Include rationale for key choices

---

## Quality Check Questions

Before finalizing your analysis, ask:

**Content Quality:**
- [ ] Can I explain the core workflow in 2-3 sentences?
- [ ] Are the steps clear and actionable?
- [ ] Did I capture the "secret sauce" that made this work?

**Style Quality:**
- [ ] Would this feel natural to the user?
- [ ] Does the tone match successful exchanges?
- [ ] Is it clear without being generic?

**Integration Quality:**
- [ ] Does this balance function and feel?
- [ ] Would someone else find this useful AND authentic?
- [ ] Did I avoid both over-specifying and over-generalizing?

---

## Final Note

**Analysis is not a mechanical process—it requires judgment.**

You're not just extracting data; you're understanding:
- What made this conversation valuable
- How to replicate that value
- How to communicate it naturally

Take your time, use this framework as a guide, and trust your understanding of the conversation dynamics.

**When in doubt:** Ask the user for clarification or feedback on your analysis before proceeding to skill generation.
