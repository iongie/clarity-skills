---
name: inversion-premortem
description: Stress-test plans, product launches, architectures, or life/business decisions using Charlie Munger's Inversion ("Invert, always invert") and Gary Klein's Pre-Mortem technique. Instead of asking how to succeed, assumes the project has already failed catastrophically and works backward to uncover hidden blind spots, single points of failure, and preventive safeguards. Use before launching, migrating, hiring, or committing major resources.
---

# Inversion & Pre-Mortem (Charlie Munger / Gary Klein)

Avoiding stupidity is often easier and more reliable than seeking brilliance. Instead of asking *"How do we make this succeed?"*, **invert**: assume it has already failed 6 months from now and uncover the exact causes *before* you ship.

**Language:** Match the user's language in all responses and outputs.

## Why Inversion + Pre-Mortem Works

Optimism bias makes teams ignore obvious risks during planning because nobody wants to sound negative. A **Pre-Mortem** legitimizes dissent by starting from a shared premise: *"It's 6 months in the future, and this launch was a total disaster. Why did it happen?"*

## Interaction Mode (Hybrid)

1. **Assess Context First:**
   - If the user describes the **plan, launch, architecture, or decision**, run the full Inversion & Pre-Mortem analysis directly.
   - If the stakes, timeline, or key dependencies are missing, ask **2–3 concise clarifying questions** first.

## End-to-End Workflow

### Step 1: Invert the Goal
Turn *"How do we win?"* into *"How do we guarantee failure?"*
- List 5–7 realistic ways to ruin the launch/project (technical, user adoption, operational, communication, financial).

### Step 2: Run the 6-Month Pre-Mortem
Categorize the failure modes by **Likelihood × Severity**:
1. **Silent Killers (High Likelihood, High Impact):** Things that quietly erode success (e.g., no one adopts it, hidden data migration bug, single-person bottleneck).
2. **Tail Risks (Low Likelihood, Catastrophic Impact):** Security breach, irreversible data loss, vendor lock-in outage.

### Step 3: Build Preventive Tripwires & Mitigations
For the top 3–5 risks, define:
- **Preventive Action (Before Launch):** What to change in the plan *today*.
- **Early Warning Tripwire:** What metric or signal tells you this failure mode is starting in week 1.
- **Fallback / Rollback Plan:** What to do if the tripwire fires.

## Output Template

```markdown
## Inversion & Pre-Mortem: [Project / Launch / Decision]

**Premise:** *It is 6 months from now, and this initiative failed completely.*

### 1. Top Failure Modes (Inverted Risks)
| Failure Mode | Category | Likelihood / Impact | Why It Happened |
| :--- | :--- | :---: | :--- |
| **[Risk 1]** | Product / Tech / Ops | High / High | [Root cause] |
| **[Risk 2]** | Adoption / GTM | Med / High | [Root cause] |
| **[Risk 3]** | Dependency / Team | High / Med | [Root cause] |

### 2. Safeguards & Early Warning Tripwires
1. **To prevent [Risk 1]:**
   - *Fix Today:* [Concrete pre-launch action]
   - *Tripwire:* [Early metric/signal to watch]
   - *Rollback:* [Fast recovery plan]
2. **To prevent [Risk 2]:**
   - *Fix Today:* [Concrete pre-launch action]
   - *Tripwire:* [Early metric/signal to watch]

### 3. Single Most Important "Don't Do" Rule
> "[The #1 thing that, if avoided, protects 80% of the outcome]"
```

## Deep Dive References

- `references/premortem-guide.md` — Facilitation script for team pre-mortems, Munger's inversion prompts, and risk triage matrix.
- `references/examples.md` — Database migration pre-mortem (tech) and SaaS/product launch pre-mortem (ID & EN).
