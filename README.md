# AI Skills Marketplace

- [AI Writing Reviewer](plugins/ai-writing-reviewer/skills/ai-writing-reviewer/SKILL.md) reviews Vietnamese prose and technical tutorials for natural phrasing, repetition, coherence and unsupported claims while preserving the author's voice.
- [Tutorial Outlining](plugins/tutorial-outlining/skills/tutorial-outlining/SKILL.md) helps plan technical tutorials, check prerequisites and align exercises with repository code.
- [Tutorial Formatting](plugins/tutorial-formatting/skills/tutorial-formatting/SKILL.md) formats Vietnamese technical tutorials, including English terminology, headings, infoboxes, code, figures and tables.

Run the install command for each plugin you want.

## Install with Codex

```sh
codex plugin marketplace add T-Sunm/ai-skills-marketplace
codex plugin add ai-writing-reviewer@ai-skills-marketplace
codex plugin add tutorial-outlining@ai-skills-marketplace
codex plugin add tutorial-formatting@ai-skills-marketplace
```

## Install with Claude Code

```sh
claude plugin marketplace add T-Sunm/ai-skills-marketplace
claude plugin install ai-writing-reviewer@ai-skills-marketplace
claude plugin install tutorial-outlining@ai-skills-marketplace
claude plugin install tutorial-formatting@ai-skills-marketplace
```

The writing reviewer selects [review guides](plugins/ai-writing-reviewer/skills/ai-writing-reviewer/references) by genre and task. Use Tutorial Formatting for layout, typography and bilingual terminology.
