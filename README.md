# Awesome Gemini Skills

> A curated starter pack of 6 high-signal Agent Skills for **Gemini CLI**, **Google Antigravity**, and any [Agent Skills](https://agentskills.io)-compatible coding agent.

Every skill in this repository is designed for **progressive disclosure**—concise, step-by-step `SKILL.md` instructions with checkable completion criteria, and bulky reference checklists tucked into `references/` so they never bloat your context window.

## Included Skills

| Skill | Category | What it does |
| :--- | :--- | :--- |
| [`root-cause-debugger`](./skills/root-cause-debugger/SKILL.md) | Debugging | Reproduces failures first, traces the exact divergence, tests falsifiable hypotheses, and locks in a regression test. |
| [`diff-reviewer`](./skills/diff-reviewer/SKILL.md) | Code Review | Reviews staged diffs, branches, or PRs by verifying callers/contracts and ranking real blockers vs. nits. |
| [`commit-and-changelog`](./skills/commit-and-changelog/SKILL.md) | Git | Checks diffs for leaked secrets or debug leftovers, then drafts Conventional Commits, PR descriptions, or Keep a Changelog entries. |
| [`security-audit-lite`](./skills/security-audit-lite/SKILL.md) | Security | Traces untrusted inputs to sensitive sinks (IDOR, injection, SSRF, secret leaks) with concrete exploit paths and minimal patches. |
| [`readme-architect`](./skills/readme-architect/SKILL.md) | Writing & Docs | Writes or audits a GitHub `README.md` strictly grounded in the real codebase—zero invented flags or stale commands. |
| [`refactor-safely`](./skills/refactor-safely/SKILL.md) | Coding | Refactors code in small, reversible steps backed by blast-radius analysis and characterization tests. |

## Quickstart

### Option 1: Install for a Single Project (Recommended for Teams)

Copy the skills you want into your project's `.agents/skills/` directory so everyone on your team gets them automatically:

```bash
git clone https://github.com/medicas11226-prog/awesome-gemini-skills.git /tmp/awesome-gemini-skills
mkdir -p .agents/skills
cp -r /tmp/awesome-gemini-skills/skills/* .agents/skills/
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/medicas11226-prog/awesome-gemini-skills.git $env:TEMP\awesome-gemini-skills
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
Copy-Item -Recurse -Force $env:TEMP\awesome-gemini-skills\skills\* .agents\skills\
```

### Option 2: Install Globally (All Projects on Your Machine)

Copy the skills into your global Gemini/Antigravity config folder (`~/.gemini/config/skills/`):

```bash
mkdir -p ~/.gemini/config/skills
cp -r /tmp/awesome-gemini-skills/skills/* ~/.gemini/config/skills/
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force $env:TEMP\awesome-gemini-skills\skills\* "$HOME\.gemini\config\skills\"
```

### Option 3: Install a Single Skill

Pick only what you need—for example, just `root-cause-debugger`:

```bash
cp -r /tmp/awesome-gemini-skills/skills/root-cause-debugger ~/.gemini/config/skills/
```

## Example Prompts

Once installed, your agent automatically activates the right skill based on your request—or you can name it directly:

- **Debug a stubborn failure:** *"Use `root-cause-debugger` to find why `npm test` fails on the checkout flow."*
- **Review before merging:** *"Run `diff-reviewer` on my staged changes before I open a PR."*
- **Clean git hygiene:** *"Use `commit-and-changelog` to split my changes into atomic Conventional Commits."*
- **Pre-release security check:** *"Run `security-audit-lite` on `src/api/` and flag any auth or injection risks."*
- **Polish a repo README:** *"Use `readme-architect` to rewrite `README.md` based on our current CLI flags and scripts."*
- **Pay down tech debt:** *"Use `refactor-safely` to split `src/billing.ts` into smaller modules without changing behavior."*

## Repository Structure

```text
skills/
├── commit-and-changelog/
│   └── SKILL.md
├── diff-reviewer/
│   ├── SKILL.md
│   └── references/
│       └── review-checklist.md
├── readme-architect/
│   ├── SKILL.md
│   └── references/
│       └── readme-template.md
├── refactor-safely/
│   └── SKILL.md
├── root-cause-debugger/
│   ├── SKILL.md
│   └── references/
│       └── bug-patterns.md
└── security-audit-lite/
    ├── SKILL.md
    └── references/
        └── owasp-quick-checks.md
```

## Contributing

Have a workflow that saves you hours every week? See [CONTRIBUTING.md](./CONTRIBUTING.md) for skill quality standards and how to submit a PR.

## License

[MIT](./LICENSE)
