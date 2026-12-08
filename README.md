# Framework of Thinking — Agent Skills

A collection of mental models and product-thinking frameworks packaged as reusable [Agent Skills](https://agentskills.io) (`SKILL.md`), compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and other `SKILL.md`-compatible AI agents.

## Available Skills

| Skill | Description | Path |
| :--- | :--- | :--- |
| **delta-4-framework** | Evaluate, diagnose, and redesign products or startup ideas using Kunal Shah's Delta 4 Framework ($\Delta \ge 4$ efficiency leap, Irreversibility, Bragging Rights, and Wealth/Tolerance tests). | [`skills/delta-4-framework`](skills/delta-4-framework/SKILL.md) |
| **blue-ocean-strategy** | Apply Blue Ocean Strategy and the ERRC Grid (Eliminate-Reduce-Raise-Create) to break out of bloody Red Ocean competition through Value Innovation. | [`skills/blue-ocean-strategy`](skills/blue-ocean-strategy/SKILL.md) |
| **hooked-model** | Design and audit habit-forming product loops (`Trigger → Action → Variable Reward → Investment`) using Nir Eyal's Hooked Model for user retention. | [`skills/hooked-model`](skills/hooked-model/SKILL.md) |

---

## Installation

> Replace `<username>` with your GitHub username after pushing this repository.

### Option 1: Using `skills` CLI (Recommended)

Install all skills in this repository:
```bash
npx skills add <username>/framework-of-thinking --global
```

Or install only `delta-4-framework`:
```bash
npx skills add <username>/framework-of-thinking --skill delta-4-framework --global
```

To install only for the current project (without `--global`):
```bash
npx skills add <username>/framework-of-thinking --skill delta-4-framework
```

### Option 2: Claude Code Plugin Marketplace

```text
/plugin marketplace add <username>/framework-of-thinking
/plugin install delta-4-framework@framework-of-thinking
```

### Option 3: Manual Installation

Clone this repository and copy the skill folder into your agent's skills directory:

```bash
git clone https://github.com/<username>/framework-of-thinking.git
```

- **Antigravity / Gemini:** copy `skills/delta-4-framework` to `~/.gemini/config/skills/delta-4-framework`
- **Claude Code:** copy `skills/delta-4-framework` to `~/.claude/skills/delta-4-framework` (global) or `.claude/skills/delta-4-framework` (project)
- **Cursor:** copy `skills/delta-4-framework` to `.cursor/skills/delta-4-framework`

---

## Repository Structure

```text
framework-of-thinking/
├── .claude-plugin/
│   └── marketplace.json
├── skills/
│   ├── blue-ocean-strategy/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── case-studies.md
│   │       └── errc-guide.md
│   ├── delta-4-framework/
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── case-studies.md
│   │       └── scoring-rubric.md
│   └── hooked-model/
│       ├── SKILL.md
│       └── references/
│           ├── case-studies.md
│           └── loop-mechanics.md
├── LICENSE
└── README.md
```

## References & Credits

- **Delta 4 Theory:** Created by **Kunal Shah** (founder of CRED & Freecharge), introduced across his startup talks (such as TechSparks) and interviews including *The Knowledge Project* with Shane Parrish.
- **Blue Ocean Strategy & ERRC Grid:** Created by **W. Chan Kim** and **Renée Mauborgne** in *Blue Ocean Strategy* (Harvard Business Review Press, 2005; expanded edition 2015) and *Blue Ocean Shift* (2017) — [blueoceanstrategy.com](https://www.blueoceanstrategy.com/).
- **Hooked Model:** Created by **Nir Eyal** in *Hooked: How to Build Habit-Forming Products* (Portfolio/Penguin, 2014) — [nirandfar.com](https://www.nirandfar.com/) — incorporating BJ Fogg's Behavior Model ($B = MAT$).
- **Skill Specification:** Built on the [Agent Skills (`agentskills.io`)](https://agentskills.io) open standard.
- **Repository Inspiration:** Inspired by [wondelai/skills](https://github.com/wondelai/skills).

## License

MIT
