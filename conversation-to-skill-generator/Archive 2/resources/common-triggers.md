# Common Trigger Phrases

List of phrases that should activate the conversation-to-skill-generator skill.

**Purpose:** Help Claude recognize when users want to extract a skill from a conversation.

---

## Direct Requests

These explicitly request skill generation:

- "Analyze this conversation and generate a skill"
- "Extract a skill from this completed conversation"
- "Turn our past discussion into a reusable skill"
- "Generate Skill.md from this conversation"
- "Create a skill based on the workflow in this chat"
- "Convert this completed chat into a skill file"
- "Make this conversation into a skill"
- "Transform this into a skill I can reuse"
- "Package this workflow as a skill"
- "Can you turn this into a skill?"

---

## Implicit Requests

These suggest skill creation without explicitly saying "skill":

- "Can you make this reusable?"
- "How can I capture this process?"
- "I want to standardize this workflow"
- "Make this something I can use again"
- "Turn this into a template"
- "Create a framework from this discussion"
- "Package this methodology"
- "How do I save this approach?"

---

## Contextual Triggers

These phrases in context of a completed workflow:

- "This worked really well, how do I keep it?"
- "I want to use this approach again"
- "Can others on my team use this too?"
- "Make this shareable"
- "Document this process"
- "Formalize what we just did"
- "Create instructions based on this"

---

## Follow-Up Triggers

After a successful workflow conversation:

- "Now make this a skill"
- "Package this up"
- "Make this permanent"
- "Save this for next time"
- "Create reusable instructions"
- "Turn this into a guide"

---

## Keywords to Watch For

Individual words that often signal skill extraction intent:

- **"skill"** - Most explicit
- **"reusable"** - Suggests wanting to repeat
- **"standardize"** - Wants consistency
- **"package"** - Wants to bundle
- **"capture"** - Wants to preserve
- **"framework"** - Wants structure
- **"template"** - Wants format
- **"methodology"** - Wants approach
- **"process"** - Wants workflow
- **"workflow"** - Wants steps

---

## Context Clues

Look for these conversation patterns:

1. **User completes a workflow successfully**
   - Shows satisfaction ("this worked!", "exactly what I needed")
   - Then asks about reusability

2. **User wants to share with team**
   - Mentions "others", "team", "colleagues"
   - Wants consistent approach across people

3. **User anticipates repetition**
   - "I'll need to do this again"
   - "This happens frequently"
   - "I do this every week/month"

4. **User achieved clarity after iteration**
   - Conversation had back-and-forth refinement
   - Final approach is clear and actionable
   - User expresses relief or satisfaction

---

## False Positives to Avoid

**Don't trigger on:**

- "I have a skill question" (asking about skills feature, not creating one)
- "What are skills?" (learning about feature)
- "How do I use skills?" (usage question)
- "My skill isn't working" (troubleshooting)
- "Show me skill examples" (browsing examples)

**Distinction:** User wants to CREATE a skill vs. LEARN ABOUT skills.

---

## Multi-Turn Indicators

Sometimes skill creation emerges over multiple messages:

**Turn 1:**
User: "This process was really helpful"

**Turn 2:**
User: "How can I make sure I follow these steps next time?"

**Turn 3:**
User: "Actually, can you package this up for me?"

**Action:** Claude should recognize by Turn 3 that skill extraction is desired.

---

## Language Variations

Different ways to express the same intent:

**Formal:**
- "Would you please formalize this methodology into a reusable skill?"
- "I'd like to document this workflow in skill format"
- "Please generate a skill file based on our discussion"

**Casual:**
- "yo can u make this into a skill for me"
- "turn this convo into something i can use again"
- "package this up thx"

**Professional:**
- "Let's create a skill from this conversation for team use"
- "I'd like to standardize this approach with a skill"
- "Please convert our workflow discussion into a formal skill"

**All should trigger the skill!**

---

## Regional/Cultural Variations

Be aware of different phrasings:

- "Create a playbook from this" (business context)
- "Make a runbook for this" (DevOps context)
- "Turn this into an SOP" (operations context - Standard Operating Procedure)
- "Formalize as a process" (general professional)
- "Document as methodology" (academic/consulting)

---

## When NOT to Trigger

**Don't activate skill extraction when:**

1. **Conversation is incomplete**
   - No clear workflow emerged
   - User is still brainstorming
   - Steps are unclear or contradictory

2. **User is asking general questions**
   - "How does X work?" (learning)
   - "What's the best way to Y?" (advice)
   - Not about their specific workflow

3. **User is troubleshooting**
   - "Why isn't this working?"
   - "How do I fix X?"
   - Focus is problem-solving, not capturing

4. **User wants information about skills**
   - "What are skills?"
   - "How do I upload skills?"
   - Meta-questions about the feature

---

## Confirmation Signals

After you think a trigger occurred, look for confirmation:

**Positive signals (proceed):**
- User agrees with your summary
- User provides additional detail when asked
- User shows enthusiasm about skill creation

**Negative signals (stop):**
- "No, that's not what I meant"
- "I was just asking generally"
- "I don't need a skill, just advice"

---

## Usage in Skill Description

The skill's description should include key trigger terms:

**Current description:**
```yaml
description: Analyzes conversations to extract patterns and workflows, then generates Skill.md files matching user's style. Use to convert successful chats into reusable skills.
```

**Why this works:**
- "extract patterns and workflows" - matches process-oriented requests
- "generates Skill.md files" - explicit about output
- "convert successful chats" - matches transformation language
- "reusable skills" - matches reusability intent

---

## Testing Triggers

To test if a phrase triggers the skill:

1. **Start new conversation with skill enabled**
2. **Use the trigger phrase**
3. **Check Claude's thinking** (if visible)
4. **Observe if skill activates**
5. **Note: Does it activate appropriately?**

---

## Improving Trigger Recognition

If skill doesn't activate when expected:

1. **Add trigger keywords to description**
2. **Use more specific language in "When to Use" section**
3. **Test with varied phrasings**
4. **Collect real usage examples**
5. **Update description based on patterns**

---

## Remember

**Claude matches based on:**
- Keywords in the description
- Context of the request
- Semantic similarity to use cases

**Claude doesn't need exact phrases.**

The skill should activate on intent, not just specific words. But including varied trigger phrases in documentation helps Claude understand the range of use cases.

---

**This list should evolve based on real usage!**

When users try to activate the skill and it doesn't trigger, add their phrasing here and consider updating the description.
