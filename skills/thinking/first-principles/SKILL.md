---
name: first-principles
description: Deconstruct complex problems, costs, product assumptions, or strategies down to fundamental truths using First Principles Thinking (Aristotle / Elon Musk) and rebuild an original solution from the ground up. Breaks free from reasoning by analogy ("everyone else does it this way"). Use when stuck on high costs, questioning industry dogma, designing 10x cheaper/faster solutions, or solving novel problems.
---

# First Principles Thinking

Stop copying how others solve a problem (**reasoning by analogy**). Break the problem down to its **undeniable fundamental truths** (physics, economics, human behavior, hard constraints) and reconstruct a better solution from scratch.

**Language:** Match the user's language in all responses and outputs.

## Reasoning by Analogy vs. First Principles

- **By Analogy:** *"Competitors charge $500/month and use a 10-person ops team, so we'll build a slightly nicer version for $450/month."* (Incremental, trapped in inherited assumptions.)
- **First Principles:** *"What is the actual irreducible cost of the raw inputs, compute, or human attention? Which steps exist only because of legacy habits?"* (Breakthrough, unlocks 10x cost/speed leaps.)

## Interaction Mode (Hybrid)

1. **Assess Context First:**
   - If the user states the **problem, constraint, or status-quo assumption**, run the 3-step deconstruction directly.
   - If the target constraint (cost, time, UX, or architecture) is vague, ask **2–3 concise clarifying questions** first.

## End-to-End Workflow

### Step 1: Surface & Challenge Inherited Assumptions ("The Dogma List")
List the 3–5 *"this is just how it's done"* beliefs baked into the current solution. Ask for each: *Is this a law of nature/math, or just a legacy convention?*

### Step 2: Deconstruct to Fundamental Truths
Strip away the current implementation until only **irreducible facts** remain:
- **Physical / Technical Floor:** What is the minimum compute, time, or material actually required?
- **Human / Behavioral Floor:** What does the user actually need at the end (not the intermediate steps)?
- **Regulatory / Hard Constraints:** What rules genuinely cannot be bypassed?

### Step 3: Reconstruct from the Ground Up
Combine only the fundamental truths to design a **clean-slate solution** — ignoring how the industry currently packages it.

## Output Template

```markdown
## First Principles Breakdown: [Problem / System]

### 1. Current Approach (Reasoning by Analogy)
- **What Everyone Does:** [Status quo]
- **Inherited Assumptions Challenged:**
  1. *[Assumption 1]* → **Verdict:** [Convention, not a hard law]
  2. *[Assumption 2]* → **Verdict:** [Convention / Hard constraint]

### 2. Fundamental Truths (The Bedrock)
- **Truth 1:** [Irreducible technical/economic/human fact]
- **Truth 2:** [Irreducible fact]
- **Truth 3:** [Irreducible fact]

### 3. Ground-Up Reconstruction
- **New Architecture / Solution:** [How to solve it using only the bedrock truths]
- **10x Leverage Unlocked:** [Cost, speed, or simplicity gain vs. status quo]
```

## Deep Dive References

- `references/deconstruction-guide.md` — Five-Whys vs. First Principles, spotting fake constraints, and cost/UX deconstruction prompts.
- `references/examples.md` — Classic battery-pack example, SaaS pricing/ops deconstruction, and engineering workflow example.
