# README Blueprint Reference

Adapt this structure to the project type—omit any section that does not earn its space.

```markdown
# <Project Name>

> One-sentence value proposition: what it does and why someone should care.

<!-- Optional: 1 concise screenshot, terminal GIF, or architecture diagram -->

## Why <Project Name>?
- 3–4 concrete bullets contrasting with the painful alternative (no fluff).

## Quickstart

### Prerequisites
- Exact runtime versions (e.g., Node.js 20+, Python 3.11+).

### Install & Run
```bash
# Copy-pasteable commands verified against package.json / pyproject.toml
```

## Usage
Show the 1–2 most common real-world workflows with actual expected output.

## Configuration
| Variable / Option | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `EXAMPLE_KEY` | Yes | — | What it controls |

## Project Structure (for apps / monorepos / packs)
Short annotated tree of only the top-level directories a contributor needs.

## Contributing & License
Link to `CONTRIBUTING.md` and `LICENSE`.
```

## Editing Rules
- Keep badges to at most 4 meaningful ones (build status, version, license, downloads).
- Put the **Quickstart** above Architecture and Contributing—readers install first, read internals later.
- Use collapsible `<details>` blocks for long reference tables or platform-specific install notes.
