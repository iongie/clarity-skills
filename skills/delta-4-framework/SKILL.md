---
name: delta-4-framework
description: Evaluate, diagnose, and redesign products or startup ideas using Kunal Shah's Delta 4 Framework. Calculates Old vs New Efficiency Scores, tests for Delta >= 4 (irreversible behavior change, bragging rights, wealth/USP), diagnoses friction gaps when Delta < 4, and recommends concrete redesigns to achieve a >= 4-point efficiency leap. Use when evaluating a product idea, auditing UX friction, validating retention/word-of-mouth potential, or redesigning workflows for 10x behavior shift.
---

# Delta 4 Framework

Evaluate and design products around Kunal Shah's **Delta 4 Theory of Efficiency**: lasting, high-retention products don't just make an existing habit slightly better — they create an efficiency leap of **Delta (Δ) >= 4** on a 1–10 scale between the old way and the new way.

**Language:** Match the user's language in all responses and outputs.

## Core Formula & Threshold

$$\Delta = \text{Efficiency Score}_{\text{new}} - \text{Efficiency Score}_{\text{old}}$$

- **Δ < 4 (Incremental / Trap):** Users may try it out of curiosity or discounts, but will easily revert to the old habit when friction or price appears. Low organic word-of-mouth.
- **Δ >= 4 (Threshold for Behavior Shift):** Triggers three predictable outcomes:
  1. **Irreversibility:** Once users experience the new way, going back to the old way feels painful or unthinkable.
  2. **UBP / Bragging Rights (Unique Bragworthy Proposition):** Users naturally talk about and recommend it because it makes them look smart, saves them disproportionate effort, or feels magical.
  3. **Wealth Creation / Pricing Power:** High tolerance for monetization, lower CAC via organic referrals, and defensible market position.

## Interaction Mode (Hybrid)

1. **Assess Context First:**
   - If the user provides the **target user**, **current/old behavior**, and **proposed/new solution**, proceed directly to the full evaluation.
   - If any of those three are missing or vague, ask **2–3 concise clarifying questions** before scoring (do not guess core workflow steps).
2. **Anchor to Reality:** Score the *actual* status quo (including workarounds users already have), not an exaggerated strawman.

## End-to-End Workflow

### Step 1: Map Old vs. New Behavior
Define the exact Job-to-be-Done (JTBD) for a specific user segment:
- **Old Way (Status Quo):** Step-by-step actions, time, cognitive load, monetary/emotional cost, and failure modes.
- **New Way (Proposed Product):** Step-by-step actions, time, cognitive load, and any *new* friction introduced (onboarding, trust, setup, switching cost).

### Step 2: Score Efficiency (1–10 Scale)
Score both **Old** and **New** across five dimensions (1 = extreme friction, 10 = effortless/instant), then compute the weighted or overall 1–10 Efficiency Score:
1. **Steps & Time** (end-to-end completion speed)
2. **Cognitive Load** (decisions, learning curve, mental effort)
3. **Predictability & Trust** (certainty of outcome, anxiety reduction)
4. **Access & Availability** (when/where it works without gatekeepers)
5. **Cost-to-Value Ratio** (financial + emotional + switching cost)

*See `references/scoring-rubric.md` for detailed 1–10 anchors and common scoring traps.*

### Step 3: Run the Three Delta 4 Litmus Tests
Even if the numeric score looks like Δ >= 4, validate against the three qualitative signals:
- **Irreversibility Test:** If your product disappeared tomorrow, would users feel genuine pain or just shrug and use the old way?
- **Bragging Rights Test:** What exact sentence would a user say to a friend unprompted? (If it sounds like a feature list or requires explaining a discount, it fails.)
- **Tolerance Test:** Does the product still retain users if an occasional bug, delay, or price increase happens?

### Step 4: Diagnose & Redesign (When Δ < 4 or Borderline)
If **Δ < 4**, identify *why* and propose concrete redesigns:
1. **Pinpoint the Bottleneck:** Is `Old` already decent (e.g., 6/10, leaving little headroom), or is `New` weighed down by hidden friction (onboarding, trust, manual input)?
2. **Apply Delta-Boosting Levers:**
   - **Eliminate steps, don't digitize them:** Remove human-in-the-loop or form-filling instead of putting a paper form on a screen.
   - **Collapse time-to-value:** Deliver the core outcome before asking for commitment/signup.
   - **Target a higher-friction segment:** If the general market has `Old = 7`, find the niche where `Old = 2`.
   - **Build a trust/predictability guarantee:** Remove the anxiety that keeps users on the old habit.
3. **Re-score the Redesigned Concept:** Show the projected new score and new Δ.

## Output Template

Present the analysis in a structured, scannable format:

```markdown
## Delta 4 Evaluation: [Product / Idea Name]

**Target User & JTBD:** [Who + what they are trying to get done]

### 1. Efficiency Scorecard
| Dimension | Old Way ([Status Quo]) | New Way ([Product]) | Delta |
| :--- | :---: | :---: | :---: |
| Steps & Time | X/10 | Y/10 | +Z |
| Cognitive Load | X/10 | Y/10 | +Z |
| Predictability & Trust | X/10 | Y/10 | +Z |
| Access & Availability | X/10 | Y/10 | +Z |
| Cost-to-Value | X/10 | Y/10 | +Z |
| **Overall Efficiency Score** | **X.X / 10** | **Y.Y / 10** | **Δ = +Z.Z** |

**Verdict:** [Δ >= 4: True Behavior Shift | Δ 2.5–3.9: Marginal / High Churn Risk | Δ < 2.5: Vitamin / Will Revert]

### 2. The Three Litmus Tests
- **Irreversibility:** [Pass / Weak / Fail — why]
- **Bragging Rights (UBP):** [Pass / Weak / Fail — likely user quote or lack thereof]
- **Wealth / Tolerance:** [Pass / Weak / Fail — pricing & retention resilience]

### 3. Friction Diagnosis & Redesign (to reach Δ >= 4)
- **Biggest Drag on New Score:** [Specific friction holding New back]
- **Headroom Check on Old Score:** [Whether Old is underestimated]
- **Actionable Redesigns:**
  1. [Concrete change -> projected impact on score]
  2. [Concrete change -> projected impact on score]
  3. [Concrete change -> projected impact on score]
```

## Deep Dive References

- `references/scoring-rubric.md` — 1–10 anchors per dimension, weighting guidance, and common scoring biases to avoid.
- `references/case-studies.md` — Classic Delta 4 examples (Uber vs. Taxi, WhatsApp vs. SMS, CRED, UPI vs. Cash) and anti-examples (Δ < 4 traps).
