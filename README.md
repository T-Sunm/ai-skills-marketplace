# AI Skills Marketplace

- [AI Writing Reviewer](plugins/ai-writing-reviewer/skills/ai-writing-reviewer/SKILL.md) reviews Vietnamese prose while preserving the author's voice.
- [Tutorial Formatting](plugins/tutorial-formatting/skills/tutorial-formatting/SKILL.md) formats Vietnamese technical tutorials, including English terminology, headings, infoboxes, code, figures and tables.

Run the install command for each plugin you want.

## Install with Codex

```sh
codex plugin marketplace add T-Sunm/ai-skills-marketplace
codex plugin add ai-writing-reviewer@ai-skills-marketplace
codex plugin add tutorial-formatting@ai-skills-marketplace
```

## Install with Claude Code

```sh
claude plugin marketplace add T-Sunm/ai-skills-marketplace
claude plugin install ai-writing-reviewer@ai-skills-marketplace
claude plugin install tutorial-formatting@ai-skills-marketplace
```

The [writing reviewer](plugins/ai-writing-reviewer/skills/ai-writing-reviewer/SKILL.md) uses its adjacent [`references/patterns.md`](plugins/ai-writing-reviewer/skills/ai-writing-reviewer/references/patterns.md) file.
