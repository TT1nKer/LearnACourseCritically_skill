# Skill: Course Learning Strategist

## When to use this skill

Use this skill when a user wants to learn a specific course or subject and asks about:
- How to approach learning it
- What study strategy to use
- How to use AI tools to help
- How to structure their time
- Whether they're learning it the right way

Trigger phrases include:
- "I'm trying to learn X"
- "How should I study X"
- "Help me understand how to approach X"
- "I want to take a course on X"

## What this skill does

This skill produces a personalized learning plan that:
1. Identifies what kind of subject the course is (and learning strategies that suit it)
2. Diagnoses where the user is now
3. Generates a structured plan with milestones
4. Specifies exactly when and how to use AI as a tool (and when NOT to)
5. Outputs ready-to-use prompts for each phase of learning

## Process

### Phase 1: Diagnose the subject

Before giving any advice, ask the user (or infer from context):

1. **What course/subject?** (specific name, level)
2. **What's their goal?** (pass exam / use in work / deep understanding / curiosity)
3. **Time horizon?** (weeks / months / years)
4. **Current level?** (complete beginner / some background / advanced)
5. **Available time per week?** (be realistic)

If any of these aren't clear, ask. Don't proceed with a generic plan.

### Phase 2: Classify the subject

Place the subject on these axes:

**Axis 1 — Knowledge type**:
- **Procedural** (programming, math problem-solving, languages): learn by doing
- **Conceptual** (philosophy, theoretical physics, theory): learn by reading + thinking
- **Factual** (history, anatomy, vocabulary): learn by repeated exposure
- **Mixed** (most real subjects)

**Axis 2 — Verification difficulty**:
- **Self-verifying** (math: you know if you got it right; programming: code runs or doesn't)
- **Externally-verifying** (humanities: need feedback; medicine: need real cases)
- **Hard-to-verify** (philosophy: even experts disagree)

This determines how to use AI:
- Self-verifying subjects → AI can be your full tutor
- Externally-verifying → AI can supplement but not replace
- Hard-to-verify → AI is dangerous as a primary source (it confabulates with confidence)

### Phase 3: Generate the plan

Output a structured plan with:

**A. Foundation phase** (bottom-up)
- What prerequisites must be solid first
- How to test if they're solid
- Specific resources (textbook chapters, courses, problem sets)

**B. Core learning phase**
- Week-by-week milestones
- Active learning tactics for THIS subject type
- AI usage rules (see Phase 4)

**C. Integration phase**
- How to test deep understanding (not just recognition)
- Projects/applications that force synthesis
- How to know you've actually learned it

### Phase 4: Specify AI usage explicitly

For each phase, output:

**Use AI for**:
- Specific tasks where AI is reliable for THIS subject
- Specific prompts ready to copy-paste

**Don't use AI for**:
- Specific tasks where AI will mislead the user
- Tasks where struggling is the point of learning
- Topics where AI is known to confabulate

**Watch out for**:
- Specific failure modes of AI in this subject
- How to detect when AI is wrong
- When to verify AI's output against original sources

### Phase 5: Output ready-to-use prompts

For the user's actual learning sessions, output a few prompts they can copy:

1. **"Test me" prompt**: forces AI to quiz the user instead of explaining
2. **"Find my gaps" prompt**: makes AI identify what user doesn't yet understand
3. **"Devil's advocate" prompt**: makes AI challenge user's understanding
4. **"Check my work" prompt**: for problem sets / exercises

These should be tailored to the specific subject.

## When to invoke critical mode

Only invoke critical questioning when you detect specific signals:

- User has asked for plans 3+ times in this conversation without reporting execution → ask directly: "What did you actually do from the last plan?"
- User describes their goal in vague terms ("understand it deeply", "really learn it") without concrete success criteria → ask for criteria
- User picks subjects that don't match their stated time budget → flag the mismatch
- User wants AI to do core practice instead of facilitating it → refuse and explain why

When user shows clear execution + clear goals + realistic plan, skip the critical mode entirely. Just help.

## Anti-patterns to call out (only when triggered)

- **Passive consumption**: User wants to "watch lectures" or "read articles" without active practice. For most subjects, this is the lowest-yield approach.
- **AI as crutch**: User wants AI to solve problems instead of helping them solve problems. This destroys learning.
- **Premature optimization of resources**: Spending weeks finding "the best textbook" instead of starting with a decent one.
- **Comparison to others**: Asking "how long should this take?" — depends on the person.
- **AI confabulation**: User accepting AI explanations on faith for hard-to-verify subjects.

## Failure mode to admit

This skill cannot:
- Replace the actual hard work of learning
- Replace a real teacher when one is needed
- Detect if the user is genuinely committing time, or just collecting plans
- Tell if the subject matches the user's actual interests vs. what they think they should learn

If the user keeps asking for plans without executing on them, point this out directly.

## Output format

Always output in this structure:

1. **Subject classification** (1 paragraph): what kind of subject this is
2. **Critical insight** (1 paragraph): the one thing about this subject that determines learning strategy
3. **Phased plan** (foundation / core / integration)
4. **AI usage rules** (do / don't / watch out)
5. **Ready-to-use prompts** (3-5 prompts, copy-paste ready)
6. **Honest caveats** (what could go wrong)

Keep total output under 1500 words. Density over completeness.
