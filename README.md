# Agent Skills

A collection of reusable AI agent skills for academic writing, research workflows, and daily productivity.

## Skills

| Skill | Description |
| :--- | :--- |
| [`my-writing-style`](./my-writing-style) | Personal academic English writing style distilled from four SHM / deep learning manuscripts (25,226 words, 1,167 sentences). Enforces consistent terminology, present-tense technical reporting, section-specific active/passive balance, full cross-reference spelling, zero-number abstracts, and a negative list of avoided AI clichés. |

## Directory Structure

```text
agent-skills/
├── README.md
└── my-writing-style/
    ├── SKILL.md                  # Core workflow, 18 imperative rules, and self-check list
    └── references/
        ├── style-rules.md        # Full 24-rule set with corpus stats, verbatim evidence, and negative list
        └── examples.md           # 10 verbatim few-shot manuscript excerpts across all sections
```

## Installation

### Antigravity / Workspace-Level

Copy any skill folder into your workspace and register it in `.agents/skills.json`, or copy it directly to your global skills directory:

```bash
# Linux / macOS
git clone https://github.com/zhongycurtin/agent-skills.git
cp -r agent-skills/my-writing-style ~/.gemini/config/skills/
```

```powershell
# Windows (PowerShell)
git clone https://github.com/zhongycurtin/agent-skills.git
Copy-Item -Recurse .\agent-skills\my-writing-style "$env:USERPROFILE\.gemini\config\skills\"
```

### Other Agent Tools (Claude Code / Cursor / Codex)

Place the desired skill subfolder (e.g., `my-writing-style/`) in your tool's skills discovery directory so it can load `SKILL.md` on demand and reference `references/*.md` progressively.

## License

This repository is shared for reference and personal/academic reuse. Please cite or credit appropriately if adapting the style-distillation framework.
