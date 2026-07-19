# Skills for Claude Code

A collection of Claude Code skills that extend Claude's capabilities with domain-specific workflows.

## Install

### Option 1: Skills CLI (recommended)

```bash
npx skills@latest add JSHANMU/skills
```

This copies all skills into your `~/.claude/skills/` directory where Claude Code picks them up automatically.

### Option 2: Manual install

```bash
git clone https://github.com/JSHANMU/skills.git
cp -r skills/skills/* ~/.claude/skills/
```

## Available Skills

### mock-interviews

Generate tailored coding challenges and system design problems from any job posting, delivered as a self-contained browser-based LeetCode-style environment.

**Triggers:** Share a job posting link, ask for interview prep, coding challenges, or system design practice.

**What it does:**
1. Fetches and analyzes the job description
2. Generates 3 domain-grounded coding problems (Medium → Hard)
3. Builds a single HTML file with a full coding environment (Ace Editor, dark theme)
4. Opens it in your browser — no server needed

**Languages supported:**
| Language | Runtime | Network Required |
|----------|---------|-----------------|
| Python | Pyodide (WASM) | No — fully offline |
| TypeScript | TS compiler (CDN, cached) | No — fully offline |
| Rust | Rust Playground API | Yes |

**Example output:** [`examples/doctolib-senior-ai-engineer-challenge.html`](examples/doctolib-senior-ai-engineer-challenge.html)

#### System Design with tldraw

The skill optionally integrates with **tldraw offline** for system design practice:

1. **Install tldraw offline:** [github.com/tldraw/tldraw-offline](https://github.com/tldraw/tldraw-offline)
2. **User manual:** [tldraw offline user manual](https://tldraw.notion.site/User-manual-tldraw-offline-39a3e4c324c080e7b2eacc5afd078e85?source=copy_link)

Sketch your architecture in tldraw, then Claude reads your diagram via the local API and evaluates completeness, data flow, scalability, and trade-offs.

## Skill Structure

```
skills/
└── mock-interviews/
    └── SKILL.md
examples/
└── doctolib-senior-ai-engineer-challenge.html
```

## Adding More Skills

Create a new directory under `skills/` with a `SKILL.md` file following the [Claude Code skill format](https://docs.anthropic.com/en/docs/claude-code/skills).

## License

MIT
