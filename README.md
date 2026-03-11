# ServiceNow Demo Dev — Claude Code Skill

A Claude Code skill for building ServiceNow demo scripts, AI Agent configurations, and demo data for platform demonstrations.

## What it does

When you ask Claude to build anything for a ServiceNow demo, this skill automatically loads and guides Claude to produce production-quality output. It covers:

- **Demo data scripts** — Script Includes with `createRecord()` and `resetDemo()` methods
- **AI Agent instructions** — Role statements, capabilities, behavioral guidelines, and hints
- **Demo scenarios** — 2–3 minute narrative arcs with business problem, demo flow, and value close
- **GlideRecord patterns** — Correct bypass settings, encoded queries, helper methods
- **Troubleshooting** — Common pitfalls and debugging approaches

## Install

```bash
git clone https://github.com/Rawsejet/servicenow-demo-dev.git ~/.claude/skills/servicenow-demo-dev
```

The skill loads automatically on your next Claude Code session. No configuration required.

## Update

```bash
git -C ~/.claude/skills/servicenow-demo-dev pull
```

## Usage

Just describe what you need in natural language:

- "Build me demo data for a PTO request scenario"
- "Write AI Agent instructions for a contract renewal agent"
- "Create a Script Include that sets up incident demo data with a reset method"
- "Design a 2-minute day-in-the-life demo for IT Operations"

Claude will automatically apply the skill's standards and patterns.

## Structure

```
SKILL.md                        ← Core skill with templates and quick reference
references/
├── scripting-standards.md      ← GlideRecord patterns, Script Include template
├── ai-agent-guide.md           ← Agent instructions, voice vs chat optimization
├── demo-design.md              ← Scenario structure, narrative patterns
└── troubleshooting.md          ← Debugging guide
```

## Author

TJ Togatapola — tj.togatapola@servicenow.com
