---
name: rule-of-three-reply
description: Craft high-engagement, non-spammy replies to someone else's social media post (LinkedIn, X/Twitter, Threads, etc.) using the Rule of Three. The user only needs to paste the original post; the agent then asks for the reply's goal (e.g., soft-plugging a product, building authority, networking, or nuanced pushback) before generating tailored 3-beat replies. Use when replying to posts, commenting for growth/leads, or weaving a product mention naturally into a comment.
---

# Rule of Three Reply

Turn any social media post into an opportunity for **meaningful engagement, authority, or natural product discovery** using the **Rule of Three** — without sounding like a generic AI bot or a pushy salesperson.

**Language:** Match the user's language (or the language of the original post when drafting the reply; ask if unsure).

## Interaction Flow (Goal-First)

1. **User Pastes the Original Post:**
   - The user only needs to paste or summarize someone else's post.
2. **Ask for the Goal (If Not Already Provided):**
   - If the user has **not** stated their goal yet, briefly note the post's core angle and **ask what the goal of the reply is** before drafting. Offer clear options:
     1. **Soft-plug / Insert a product or service** *(if selected, ask for the product name, 1-line value prop, and whether to include a link/CTA — unless already known)*
     2. **Build authority / Thought leadership** *(add a sharp, memorable insight)*
     3. **Networking / Warm connection** *(build rapport with the author and spark a 1-on-1 reply)*
     4. **Nuanced disagreement / Alternative angle** *(respectful pushback that stands out)*
     5. **Other custom goal**
   - If the user **already** provided both the post and their goal (plus product context if applicable), skip the question and draft immediately.

## The 3-Beat Reply Formula

Every effective comment follows a tight **3-beat structure**:

1. **Beat 1 — Specific Hook / Bridge (No Generic Praise):**
   - Reference a concrete detail, tension, or phrase from the original post.
   - *Never* open with *"Great post!"*, *"Couldn't agree more!"*, or *"Thanks for sharing!"*.
2. **Beat 2 — Value in Threes (The Triad):**
   - Deliver the core value using a **3-part pattern**:
     - *3 quick takeaways / lessons*
     - *3-word / 3-phrase tricolon* (e.g., *"clearer scope, fewer handoffs, faster shipping"*)
     - *Problem → Shift → Outcome*
   - **If Soft-Plugging a Product:** Follow the **80/20 Value-First Rule**. Give genuine insight first, then weave the product naturally as:
     - **Beat #3 of the triad** (*"1. X, 2. Y, 3. That's actually why we built [Product] to..."*), OR
     - A **lived-experience aside** (*"We hit this exact wall last year — ended up building [Product] to automate step 2."*).
     - Avoid hard CTAs (*"Check out our tool!"*, *"DM me for a demo!"*) unless the original post explicitly asks for tool recommendations.
3. **Beat 3 — Clean Closer / Conversation Spark:**
   - End with a punchy 1-liner or a genuine follow-up question that invites the author (and other readers) to reply.

*See `references/reply-patterns.md` for goal-specific templates and soft-plugging rules.*

## Platform & Tone Adaptation

Provide **2–3 ready-to-paste options** so the user can pick the best fit:
- **Option A: Short & Punchy** (ideal for X/Twitter, Threads, or quick LinkedIn comments — 2–4 lines, tight tricolon).
- **Option B: Value-Add / Structured** (ideal for LinkedIn — mini 1-2-3 breakdown with breathing room).
- **Option C: Conversational / Curious** (warm, human tone ending with a question to the author).

## Anti-Slop Quality Check

Before presenting the replies, verify:
- Does it sound like a real human who read the post, not an AI summary?
- Is the **Rule of Three** clearly felt (either 3 structured points or a rhythmic 3-part phrase)?
- If a product is mentioned, does the comment still provide standalone value even if the reader ignores the product?

## Output Template

```markdown
## Reply Options (Goal: [Selected Goal])

**Angle on Original Post:** [1-sentence summary of what you're latching onto]

### Option 1: Short & Punchy (X / Threads / Quick Comment)
> [Ready-to-paste reply]

### Option 2: Structured Value (LinkedIn / Long-Form Comment)
> [Ready-to-paste reply with 3-point or 3-beat flow]

### Option 3: Conversational + Question (Engagement / Author Reply)
> [Ready-to-paste reply ending with a thoughtful question]

**Pro Tip:** [1-line advice on timing, tagging, or whether to drop a link vs. keep it linkless]
```

## Deep Dive References

- `references/reply-patterns.md` — Goal-by-goal reply structures, soft-plugging guardrails, and EN/ID bridge phrases.
- `references/examples.md` — Real-world examples across LinkedIn, X/Twitter, and Threads (including natural product mentions).
