# Clarity Skills

A curated collection of reusable [Agent Skills](https://agentskills.io) (`SKILL.md`) for **clarity of thought and communication** — covering product strategy, thinking frameworks, public speaking, and more — compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other `SKILL.md`-compatible AI agents.

---

## Available Skills by Category

### 1. Thinking

| Skill | Description | Path |
| :--- | :--- | :--- |
| **blue-ocean-strategy** | Apply Blue Ocean Strategy and the ERRC Grid (Eliminate-Reduce-Raise-Create) to break out of bloody Red Ocean competition through Value Innovation. | [`skills/thinking/blue-ocean-strategy`](skills/thinking/blue-ocean-strategy/SKILL.md) |
| **delta-4-framework** | Evaluate, diagnose, and redesign products or startup ideas using Kunal Shah's Delta 4 Framework ($\Delta \ge 4$ efficiency leap, Irreversibility, Bragging Rights, and Wealth/Tolerance tests). | [`skills/thinking/delta-4-framework`](skills/thinking/delta-4-framework/SKILL.md) |
| **hooked-model** | Design and audit habit-forming product loops (`Trigger → Action → Variable Reward → Investment`) using Nir Eyal's Hooked Model for user retention. | [`skills/thinking/hooked-model`](skills/thinking/hooked-model/SKILL.md) |

### 2. Public Speaking

| Skill | Description | Path |
| :--- | :--- | :--- |
| **past-present-future** | Structure compelling speeches, updates, storytelling, and vision pitches using the chronological `Past → Present → Future` arc with transition hooks and delivery cues. | [`skills/public-speaking/past-present-future`](skills/public-speaking/past-present-future/SKILL.md) |
| **prep-framework** | Structure clear, persuasive spoken or written answers using the PREP Framework (`Point → Reason → Example → Point`) for public speaking, impromptu Q&A, meetings, and pitches. | [`skills/public-speaking/prep-framework`](skills/public-speaking/prep-framework/SKILL.md) |
| **rule-of-three** | Structure memorable speeches, presentations, and soundbites into triads (3 macro pillars & micro tricolons) for maximum comprehension, rhythm, and recall. | [`skills/public-speaking/rule-of-three`](skills/public-speaking/rule-of-three/SKILL.md) |
| **rule-of-three-reply** | Craft high-engagement, non-spammy replies to someone else's social posts using the Rule of Three — asks your goal first (e.g., soft-plugging a product, authority, networking). | [`skills/public-speaking/rule-of-three-reply`](skills/public-speaking/rule-of-three-reply/SKILL.md) |

### 3. Content Creation

| Skill | Description | Path |
| :--- | :--- | :--- |
| **fb-variable-reward** | Design and audit high-retention Facebook creator content using **Variable Rewards of the Tribe & Hunt** across Feed, Reels, and Groups (with Anti-Engagement-Bait guardrails). | [`skills/content-creation/fb-variable-reward`](skills/content-creation/fb-variable-reward/SKILL.md) |
| **threads-variable-reward** | Design and audit high-engagement Threads creator content (`<=500` chars, Multi-Post Threads, Quote-Posts) using **Variable Rewards of the Tribe & Hunt** in a natural conversational voice. | [`skills/content-creation/threads-variable-reward`](skills/content-creation/threads-variable-reward/SKILL.md) |

---

## Installation

> Replace `<username>` with your GitHub username after pushing this repository.

### Option 1: Using `skills` CLI (Recommended)

Install all skills in this repository:
```bash
npx skills add <username>/clarity-skills --global
```

Or install a specific skill (e.g., `delta-4-framework` or `prep-framework`):
```bash
npx skills add <username>/clarity-skills --skill prep-framework --global
```

To install only for the current project (without `--global`):
```bash
npx skills add <username>/clarity-skills --skill prep-framework
```

### Option 2: Claude Code Plugin Marketplace

```text
/plugin marketplace add <username>/clarity-skills
/plugin install prep-framework@clarity-skills
```

### Option 3: Manual Installation

Clone this repository and copy the desired skill folder into your agent's skills directory:

```bash
git clone https://github.com/<username>/clarity-skills.git
```

- **Antigravity / Gemini:** copy `skills/<category>/<skill-name>` to `~/.gemini/config/skills/<skill-name>`
- **Claude Code:** copy `skills/<category>/<skill-name>` to `~/.claude/skills/<skill-name>` (global) or `.claude/skills/<skill-name>` (project)
- **Cursor:** copy `skills/<category>/<skill-name>` to `.cursor/skills/<skill-name>`

---

## Repository Structure

Skills are grouped by category under `skills/<category>/<skill-name>/` (`thinking/`, `public-speaking/`, and `content-creation/`), and registered in `.claude-plugin/marketplace.json` and this `README.md`.

```text
clarity-skills/
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   ├── thinking/
│   │   ├── blue-ocean-strategy/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       ├── case-studies.md
│   │   │       └── errc-guide.md
│   │   ├── delta-4-framework/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       ├── case-studies.md
│   │   │       └── scoring-rubric.md
│   │   └── hooked-model/
│   │       ├── SKILL.md
│   │       └── references/
│   │           ├── case-studies.md
│   │           └── loop-mechanics.md
│   ├── public-speaking/
│   │   ├── past-present-future/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       ├── delivery-guide.md
│   │   │       └── examples.md
│   │   ├── prep-framework/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       ├── delivery-guide.md
│   │   │       └── examples.md
│   │   ├── rule-of-three/
│   │   │   ├── SKILL.md
│   │   │   └── references/
│   │   │       ├── delivery-guide.md
│   │   │       └── examples.md
│   │   └── rule-of-three-reply/
│   │       ├── SKILL.md
│   │       └── references/
│   │           ├── examples.md
│   │           └── reply-patterns.md
│   └── content-creation/
│       ├── fb-variable-reward/
│       │   ├── SKILL.md
│       │   └── references/
│       │       ├── examples.md
│       │       └── tribe-hunt-mechanics.md
│       └── threads-variable-reward/
│           ├── SKILL.md
│           └── references/
│               ├── examples.md
│               └── threads-mechanics.md
├── LICENSE
└── README.md
```

## Adding New Frameworks

To add a new thinking or public speaking framework (e.g., *Pyramid Principle*, *SCQA*, *Jobs-to-be-Done*, *First Principles*):
1. Create `skills/<category>/<skill-name>/SKILL.md` (with `name` and `description` YAML frontmatter) and optional `references/`.
2. Register the skill in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) with its `category` and `source` path.
3. Add it under the appropriate category table in this `README.md` (or create a new category section).

## References & Credits

- **Delta 4 Theory:** Created by **Kunal Shah** (founder of CRED & Freecharge), introduced across his startup talks (such as TechSparks) and interviews including *The Knowledge Project* with Shane Parrish.
- **Blue Ocean Strategy & ERRC Grid:** Created by **W. Chan Kim** and **Renée Mauborgne** in *Blue Ocean Strategy* (Harvard Business Review Press, 2005; expanded edition 2015) and *Blue Ocean Shift* (2017) — [blueoceanstrategy.com](https://www.blueoceanstrategy.com/).
- **Hooked Model:** Created by **Nir Eyal** in *Hooked: How to Build Habit-Forming Products* (Portfolio/Penguin, 2014) — [nirandfar.com](https://www.nirandfar.com/) — incorporating BJ Fogg's Behavior Model ($B = MAT$).
- **PREP Framework:** Widely used impromptu and executive communication structure (Point, Reason, Example, Point), taught across business communication coaching and organizations such as Toastmasters International.
- **Past – Present – Future Framework:** Classic chronological storytelling and executive communication structure for speeches, introductions, and change narratives.
- **Rule of Three:** Classic rhetorical principle (tricolon & triadic structure) used from Aristotle and Cicero to modern keynote speaking for rhythm, persuasion, and recall.
- **Skill Specification:** Built on the [Agent Skills (`agentskills.io`)](https://agentskills.io) open standard.
- **Repository Inspiration:** Inspired by [wondelai/skills](https://github.com/wondelai/skills).

## License

MIT
