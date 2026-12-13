---
name: threads-variable-reward
description: Design and audit high-engagement Threads creator content using Nir Eyal's Variable Rewards of the Tribe and Hunt. Generates punchy Single Posts (<=500 chars), Multi-Post Threads, and Quote-Post/Reply hooks — or audits and rewrites existing drafts — in a natural, conversational Threads voice (anti-LinkedIn-bro, no emoji spam or engagement bait). Use when writing Threads posts, growing replies/reposts/quotes, or diagnosing flat engagement on Threads.
---

# Threads Variable Reward (Tribe & Hunt)

Help Threads creators spark real conversations, quote-reposts, and follows by engineering **Variable Rewards of the Tribe** (relatable banter, identity validation, safe hot takes) and **Variable Rewards of the Hunt** (sharp observations, counter-intuitive teardowns, curiosity payoffs) — tailored to Threads' **500-character limit** and conversational culture.

**Language:** Match the user's language in all responses and outputs.

## Why Tribe & Hunt Work on Threads

Threads is a **conversation-first feed**, not a polished portfolio. Over-produced "masterclass" posts get ignored; raw, specific, and curiosity-driven posts win:
1. **Reward of the Tribe (Banter, Belonging & Hot Takes):** Users reply and quote-repost to say *"literally me"*, share their own war story, or weigh in on a relatable tension.
   - *Threads Signals:* Replies, reply-chains, Quote-Reposts, profile taps.
2. **Reward of the Hunt (Sharp Discovery & Curiosity):** Users pause, tap into a thread, or repost because they stumble on an unexpected insight, real data point, or honest teardown.
   - *Threads Signals:* Reposts, Saves/Bookmarks, full-thread read-through.
3. **The Combo (Hunt → Tribe):** Drop a sharp **Hunt** observation in Post 1, then close with a **Tribe** prompt that invites readers to share their side.

## Interaction Mode (Hybrid)

1. **Detect the Mode:**
   - **Generate Mode:** User gives a niche, topic, or rough thought → produce Tribe, Hunt, and Combo drafts across Single Post, Multi-Post Thread, or Quote-Post formats.
   - **Audit & Rewrite Mode:** User pastes an existing draft → diagnose why the Tribe/Hunt reward is flat, strip corporate/Twitter-bro slop, enforce ≤500 chars per post, and provide upgraded rewrites.
2. **Clarify If Needed:** If the **topic/niche**, **target audience**, or **preferred format** (Single Post / Multi-Post Thread / Quote-Post) is unclear, ask **2–3 concise clarifying questions** first.

## End-to-End Workflow

### Step 1: Pick Format & Character Budget
- **Single Post (≤500 chars, ideal 150–350 chars):** One tight observation, confession, or A-vs-B take. Zero fluff.
- **Multi-Post Thread (2–5 posts, each ≤500 chars):** Post 1 = curiosity hook (no *"1/10 🧵👇"*); Posts 2–4 = concise beats/proof; Final post = takeaway + Tribe question.
- **Quote-Post / Reply Hook (≤300 chars):** Latch onto a trending take with a sharp 1-line reframe or 3-word contrast that sparks quote-reposts.

### Step 2: Engineer the Variable Reward
Choose the primary reward lever (see `references/threads-mechanics.md` for format-specific blueprints):
- **Tribe Levers:** Unfiltered confession (*"Unpopular opinion..."* without being toxic), "Anyone else?" micro-moment, A-vs-B trade-off, or insider observation.
- **Hunt Levers:** Counter-intuitive result, specific before/after metric, 1-sentence teardown, or honest lesson learned the hard way.

### Step 3: Threads Voice & Anti-Slop Guardrail
Threads audiences immediately tune out anything that feels templated or robotic:
- **Anti-LinkedIn-Bro / Anti-Twitter-Bro:** No *"Here's a 10-step framework 🧵👇"*, no *"Agree? ♻️"*, no fake humble-bragging, no bullet-point emoji spam (`🚀🔥💡`).
- **Conversational Cadence:** Write like texting a smart peer — short sentences, natural line breaks, lowercase/casual rhythm when appropriate.
- **500-Character Check:** Every individual post MUST stay strictly **≤500 characters**.

## Output Templates

### Mode A: Content Generation
```markdown
## Threads Variable Reward Plan: [Topic / Niche]

**Format:** [Single Post / Multi-Post Thread / Quote-Post] | **Audience:** [Who] | **Reward Mix:** [Tribe / Hunt / Combo]

### 1. Reward Architecture
- **The Itch (Internal Trigger):** [What makes a scroller stop mid-feed]
- **Variable Reward Mechanism:** [Tribe / Hunt / Combo angle]
- **Target Signal:** [Replies / Quote-Reposts / Reposts]

### 2. Ready-to-Post Drafts (Each Post <= 500 chars)
#### Draft 1: [Tribe Angle — Conversational / Single Post]
> [Post text — ~XXX chars]

#### Draft 2: [Hunt Angle — Sharp Discovery / Single or Mini-Thread]
> [Post text — ~XXX chars]

#### Draft 3: [Combo Angle — Hunt Hook + Tribe Prompt]
> [Post text — ~XXX chars]

### 3. Threads Reply & Momentum Tip
- **First-Hour Play:** [How to reply to early commenters to keep the thread alive in the feed]
```

### Mode B: Audit & Rewrite
```markdown
## Threads Post Audit: [Draft Summary]

### 1. Diagnosis
- **Tribe Score:** [X/5] | **Hunt Score:** [X/5]
- **Voice & Slop Check:** [Too corporate / Over-formatted / Clickbait / Clean]
- **Character Count:** [XXX / 500 chars]

### 2. Upgraded Rewrites (<= 500 chars each)
- **Option 1 (Tribe-Focused):** > [Rewritten post]
- **Option 2 (Hunt-Focused):** > [Rewritten post]
```

## Deep Dive References

- `references/threads-mechanics.md` — Threads algorithm signals, 500-char pacing, multi-post thread structure, and the Anti-LinkedIn-Bro checklist.
- `references/examples.md` — Ready-to-study Threads posts (Single Post, Mini-Thread, Quote-Post Hook, and Before/After Audit).
