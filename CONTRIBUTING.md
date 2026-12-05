# Contributing

Contributions of new skills and improvements to existing ones are welcome!

## Skill Structure

Every skill lives in its own lowercase, hyphenated folder under `skills/`:

```text
skills/<skill-name>/
├── SKILL.md          # Required: YAML frontmatter + concise steps
├── references/       # Optional: detailed checklists, templates, or docs
└── scripts/          # Optional: deterministic helper scripts
```

## Quality Bar

Before opening a pull request, check that your skill meets these standards:

1. **Valid frontmatter:** `SKILL.md` starts with `name` (matching the folder name) and `description` (clear third-person summary stating *what* the skill does and *when* to trigger it).
2. **Progressive disclosure:** Keep `SKILL.md` focused and concise (ideally under 100 lines). Move long checklists, templates, or reference tables into `references/` and link to them with relative paths.
3. **Checkable completion criteria:** Each step should make it obvious when the agent is done—avoid vague instructions like *"be thorough"* or *"write clean code"*.
4. **No filler:** Only include rules that actually change agent behavior beyond defaults.
5. **README updated:** Add your skill to the table and directory tree in `README.md`.
