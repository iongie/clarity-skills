---
name: fb-variable-reward
description: Design and audit high-retention Facebook creator content using Nir Eyal's Variable Rewards of the Tribe and Hunt. Generates content ideas, hooks, drafts, and discussion prompts for Facebook Feed, Reels, and Groups — or audits and upgrades existing posts — while avoiding engagement-bait penalties. Use when creating Facebook content, boosting comments/shares/saves, building FB Group engagement, or diagnosing flat post performance.
---

# Facebook Variable Reward (Tribe & Hunt)

Help Facebook creators move beyond predictable, low-engagement posts by engineering **Variable Rewards of the Tribe** (social validation, belonging, peer debate) and **Variable Rewards of the Hunt** (novelty, useful discoveries, curiosity loops) across **Feed Text/Photo**, **Reels**, and **Facebook Groups**.

**Language:** Match the user's language in all responses and outputs.

## Why Tribe & Hunt Work on Facebook

Predictable posts ("Here are 5 tips...") get scrolled past because the brain already knows the payoff before reading. Variable rewards keep readers hooked and returning:
1. **Reward of the Tribe (Social Belonging & Status):** Readers engage to feel seen, defend an identity, share a relatable struggle, or compare experiences with peers in the comments.
   - *Facebook Signals:* Long meaningful comments, replies-to-replies, @mentions/tags, Group debates.
2. **Reward of the Hunt (Curiosity & Resource Discovery):** Readers stop scrolling, watch till the end, or save/share because they are hunting for an unexpected insight, shortcut, framework, or "aha" payoff.
   - *Facebook Signals:* Saves, Shares, Reels watch-through/rewatches, "See more" clicks.
3. **The Combo (Hunt → Tribe):** Hook with **Hunt** (curiosity/discovery) in the first 2 lines or 3 seconds, then hand off to **Tribe** (identity/shared debate) in the closing prompt.

## Interaction Mode (Hybrid)

1. **Detect the Mode:**
   - **Generate Mode:** User gives a niche, topic, or goal → produce Tribe, Hunt, and Combo content concepts + full ready-to-post drafts.
   - **Audit & Rewrite Mode:** User pastes an existing draft or script → diagnose why the reward is flat/predictable, check for engagement-bait risk, and provide an upgraded rewrite.
2. **Clarify If Needed:** If the **niche/topic**, **target audience**, or **format** (Feed / Reels / Group) is missing, ask **2–3 concise clarifying questions** before generating.

## End-to-End Workflow

### Step 1: Identify Format & Audience Itch
- **Facebook Feed (Text / Photo / Carousel):** Win the **"See more"** click in the first 2 lines; optimize for Saves & Shares (Hunt) or relatable comment threads (Tribe).
- **Facebook Reels:** Win the **first 3 seconds** with an open curiosity loop (Hunt) and a payoff that sparks opinionated comments (Tribe).
- **Facebook Groups:** Optimize for **peer-to-peer conversation** (Tribe) — vulnerable confessions, "unpopular opinion" polls, or crowd-sourced Hunt threads (*"Drop your best X"*).

### Step 2: Engineer the Variable Reward
Choose the primary reward lever (see `references/tribe-hunt-mechanics.md` for detailed patterns):
- **Tribe Levers:** Identity mirror (*"If you've ever..."*), polarized-but-safe dilemma (A vs. B trade-off), behind-the-scenes vulnerability, or status-elevation (*"People who do X usually..."*).
- **Hunt Levers:** Open curiosity gap (delay the twist/answer until the middle/end), counter-intuitive teardown, real-world experiment/case study with numbers, or rare curated resource.

### Step 3: Anti-Engagement-Bait & Ethical Check
Facebook actively demotes cheap engagement bait and rage-bait. Before finalizing, verify:
- **No Explicit Bait:** Never use *"Comment YES if you agree"*, *"Like for Part 2"*, *"Share to win"*, or *"Tag 3 friends"*.
- **Earned Discussion:** Replace forced CTAs with **natural Tribe prompts** (*"Which one burned you worse — A or B?"*, *"What did I miss here?"*).
- **Real Payoff (No Hollow Clickbait):** If you open a Hunt curiosity loop, actually deliver a satisfying answer — never leave the reader cheated.

## Output Templates

### Mode A: Content Generation
```markdown
## Facebook Variable Reward Plan: [Topic / Niche]

**Format:** [Feed Text/Photo / Reels / FB Group] | **Target Audience:** [Who] | **Reward Mix:** [Tribe / Hunt / Combo]

### 1. Hook & Reward Architecture
- **The Itch (Internal Trigger):** [What emotion/curiosity makes them stop]
- **Variable Reward Mechanism:** [How Tribe and/or Hunt is triggered]
- **Algorithm Signal Targeted:** [Meaningful Comments / Saves / Shares / Watch Time]

### 2. Ready-to-Post Draft(s)
#### Draft 1: [Tribe / Hunt / Combo Angle]
> [Hook line 1–2]
>
> [Body with pacing/visual or Reels [0–3s / 3–20s / End] cues]
>
> [Natural conversation closer — zero engagement bait]

*(Include 2–3 angles: 1 Tribe-heavy, 1 Hunt-heavy, 1 Combo)*

### 3. Engagement & Safety Check
- **Engagement-Bait Risk:** [Clean — why]
- **Creator Reply Strategy:** [How to reply to the first 5 comments to multiply Tribe momentum]
```

### Mode B: Audit & Rewrite
```markdown
## Facebook Post Audit: [Post Title / Summary]

### 1. Diagnosis
- **Current Tribe Score:** [X/5] — [Why readers do/don't feel compelled to comment or relate]
- **Current Hunt Score:** [X/5] — [Why readers do/don't stop scrolling, watch, or save]
- **Engagement-Bait / Algorithm Risk:** [None / Warning — specific phrase to fix]

### 2. Key Upgrades Applied
1. [Hook upgrade]
2. [Reward/payoff upgrade]
3. [Natural CTA upgrade]

### 3. Upgraded Rewrite (Ready to Post)
> [Full rewritten post/script]
```

## Deep Dive References

- `references/tribe-hunt-mechanics.md` — Detailed Tribe & Hunt triggers per Facebook format (Feed, Reels, Groups), creator reply loops, and Anti-Engagement-Bait rules.
- `references/examples.md` — Ready-to-study Facebook examples (Feed Status, Reels Script, Group Discussion, and Before/After Audit).
