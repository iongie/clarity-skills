---
name: hooked-model
description: Design and audit habit-forming product loops using Nir Eyal's Hooked Model (Trigger -> Action -> Variable Reward -> Investment). Evaluates whether a product belongs in the Habit Zone (frequency x perceived utility), maps External-to-Internal Triggers, diagnoses Action friction via Fogg's Behavior Model (B = MAT), designs Variable Rewards (Tribe, Hunt, Self), builds Investment that loads the next trigger, and checks ethics via the Manipulation Matrix. Use when designing onboarding/retention loops, diagnosing Day-7/Day-30 drop-off, or reducing reliance on spammy notifications.
---

# Hooked Model (Nir Eyal)

Design products that users return to **unprompted** by connecting an **Internal Trigger** (an emotion or daily itch) to your product through a four-phase habit loop: **Trigger → Action → Variable Reward → Investment**.

**Language:** Match the user's language in all responses and outputs.

## Prerequisite: Is This Product in the Habit Zone?

Before designing a Hook loop, check **Frequency** vs. **Perceived Utility**:
- **Habit Zone:** High frequency (daily to weekly) AND high perceived utility.
- **Outside the Habit Zone:** Infrequent purchases/workflows (e.g., buying a mattress, booking flights once a year, filing annual taxes). Don't force a fake daily habit loop onto an infrequent product — focus on search/referrals or Delta 4 efficiency instead.

## Interaction Mode (Hybrid)

1. **Assess Context First:**
   - If the user provides the **product**, **target user**, and **core recurring behavior/retention goal**, proceed directly to the full Hooked analysis.
   - If any of these are missing or vague, ask **2–3 concise clarifying questions** before designing the loop.
2. **No Notification Spam:** Never treat "send more push notifications" as a habit strategy. External triggers are only scaffolding to train an **Internal Trigger**.

## End-to-End Workflow

### Phase 1: Trigger (External → Internal)
- **Internal Trigger (The Destination):** What specific negative or uncomfortable emotion ("itch") precedes use? (e.g., boredom, loneliness, FOMO, uncertainty, anxiety of forgetting, curiosity).
- **External Trigger (The Scaffolding):** How do you prompt the user *before* the habit forms? (Paid, Earned, Relationship, or Owned triggers — notifications, emails, calendar cues, widget).
- **Goal:** Map how each External Trigger gradually pairs with the Internal Trigger so users open the product on their own.

### Phase 2: Action (Fogg Behavior Model: $B = MAT$)
The simplest behavior in anticipation of a reward. A user only acts when **Motivation**, **Ability** (simplicity), and a **Trigger** converge at the same moment.
- **Design Rule:** Increasing *Ability* (reducing friction) almost always beats trying to hype *Motivation*.
- Audit the 6 elements of simplicity: **Time**, **Money**, **Physical Effort**, **Brain Cycles** (cognitive load), **Social Deviance**, and **Non-Routine**.
- Identify the single **Minimum Viable Action** (e.g., open app & tap once, scroll feed, log 1 item).

### Phase 3: Variable Reward (Scratch the Itch, Keep Mystery)
Predictable rewards lose dopamine fast. Variable rewards keep users engaged while satisfying the Internal Trigger:
1. **Rewards of the Tribe:** Social validation, empathy, status, competition, cooperation (likes, replies, team recognition).
2. **Rewards of the Hunt:** Searching for material resources, deals, or information (feeds, search results, loot, curated discoveries).
3. **Rewards of the Self:** Mastery, completion, consistency, competency (streaks, inbox zero, leveling up, personal progress).
- **Autonomy Check:** Does the reward feel earned and autonomous, or manipulative/hollow?

### Phase 4: Investment (Load the Next Trigger + Stored Value)
The user puts a small bit of work *back* into the product **after** receiving the reward (when reciprocity/engagement is highest):
- **Stored Value:** Content, data, followers, reputation, or skill/customization that makes the product **better the more they use it** (raising switching cost).
- **Loading the Next Trigger:** Every investment must naturally schedule or set up the next External Trigger (e.g., replying to a message → next reply notification; saving a list → reminder when an item updates).

### Ethical Guardrail: The Manipulation Matrix
Check where the product sits:
- **Facilitator:** Creator uses it themselves + genuinely improves users' lives (sustainable).
- **Peddler:** Creator doesn't use it, but believes it helps users (often misses real user empathy).
- **Entertainer:** Creator uses it, doesn't claim deep life improvement (games/media — watch out for addiction traps).
- **Dealer:** Creator wouldn't use it and it harms users (reject / redesign).

*See `references/loop-mechanics.md` for detailed diagnostic checklists on each phase.*

## Output Template

```markdown
## Hooked Model Design: [Product / Feature Name]

**Target User & Core Recurring Behavior:** [Who + what repeated action]
**Habit Zone Check:** [Expected frequency + perceived utility -> Pass / Warning]

### The 4-Phase Hook Loop
| Phase | Current State / Gap | Proposed Design |
| :--- | :--- | :--- |
| **1. Trigger** | [Current external/internal trigger] | **Internal:** [Emotion/itch]<br>**External:** [Owned/relationship cue to train it] |
| **2. Action** | [Current friction in B=MAT] | **Core Action:** [Simplest 1-step behavior]<br>**Friction Removed:** [Time / Brain cycles / Steps cut] |
| **3. Variable Reward** | [Why current reward is flat or missing] | **Type (Tribe / Hunt / Self):** [What varies each session while scratching the itch] |
| **4. Investment** | [Why users leave with zero lock-in] | **Stored Value:** [What accumulates]<br>**Next Trigger Loaded:** [How this cues the next visit] |

### Retention Risks & Ethical Check
- **Biggest Loop Break:** [Which transition (T->A, A->VR, VR->I, I->T) currently fails]
- **Manipulation Matrix:** [Facilitator / Peddler / Entertainer / Dealer + any ethical guardrail needed]
- **First Experiment to Ship:** [1 concrete change to validate loop completion]
```

## Deep Dive References

- `references/loop-mechanics.md` — Fogg's 6 simplicity factors, Variable Reward taxonomy, Stored Value types, and the Manipulation Matrix.
- `references/case-studies.md` — Classic Hooked loops (Instagram, Duolingo, Slack, Pinterest) and broken-loop anti-examples.
