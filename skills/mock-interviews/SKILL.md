---
name: mock-interviews
description: Use when the user is preparing for a job interview, wants coding challenges tailored to a job posting, needs system design practice problems, or mentions interview prep. Triggers on "interview", "job posting", "coding challenge", "system design", "mock interview", "practice problems", "job link", "JD", "role prep".
---

# Mock Interviews

Generate tailored coding challenges and system design problems from a job posting, delivered as a self-contained browser-based LeetCode-style environment with Python execution via Pyodide (no server needed).

## When to Use

- User shares a job posting link or job description
- User asks for interview prep, coding challenges, or system design practice
- User wants problems tailored to a specific role/company

## Workflow

```dot
digraph mock_interview {
    "User provides JD link or text" -> "Fetch and analyze JD";
    "Fetch and analyze JD" -> "Identify key technical skills";
    "Identify key technical skills" -> "Generate 3 coding problems";
    "Generate 3 coding problems" -> "Generate test cases per problem";
    "Generate test cases per problem" -> "Build self-contained HTML file";
    "Build self-contained HTML file" -> "Open in default browser";
    "Identify key technical skills" -> "Generate system design prompt (if requested)";
    "Generate system design prompt (if requested)" -> "User sketches in tldraw";
    "User sketches in tldraw" -> "Evaluate via tldraw-offline agent";
}
```

## Coding Challenges

### HTML File Requirements

Generate a single `.html` file with:

1. **LeetCode-style UI** — dark theme, split-panel (problem left, editor right)
2. **3 problems** navigable via Prev/Next buttons and dot indicators
3. **Escalating difficulty** — Medium → Medium-Hard → Hard
4. **10-15 test cases per problem** — visible via "Show Test Cases" button
5. **Multi-language support** — dropdown selector with Python, TypeScript, Rust
6. **Monaco-style editor** — tab support, monospace font, syntax-friendly
7. **Per-problem AND per-language code persistence** — switching doesn't lose work
8. **Deterministic grading** — compare actual output to expected output

### Language Execution Engines

| Language | Runtime | Network | Load |
|----------|---------|---------|------|
| **Python** | Pyodide (CPython → WASM) | No — fully offline | ~10MB first load, cached |
| **TypeScript** | TS compiler CDN → transpile → eval() | No — fully offline | ~3MB |
| **Rust** | Rust Playground API (play.rust-lang.org) | Yes — requires internet | None local |

Include these CDN scripts:
```html
<script src="https://cdn.jsdelivr.net/pyodide/v0.24.1/full/pyodide.js"></script>
<script src="https://cdn.jsdelivr.net/npm/typescript@5.3.3/lib/typescript.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/ace-builds@1.32.2/src-min-noconflict/ace.js"></script>
<script src="https://cdn.jsdelivr.net/npm/ace-builds@1.32.2/src-min-noconflict/mode-python.js"></script>
<script src="https://cdn.jsdelivr.net/npm/ace-builds@1.32.2/src-min-noconflict/mode-typescript.js"></script>
<script src="https://cdn.jsdelivr.net/npm/ace-builds@1.32.2/src-min-noconflict/mode-rust.js"></script>
<script src="https://cdn.jsdelivr.net/npm/ace-builds@1.32.2/src-min-noconflict/theme-one_dark.js"></script>
```

### Syntax Highlighting (Ace Editor)

Use Ace Editor (`<div id="editor">`, not textarea) with:
- Theme: `one_dark` (matches the dark UI)
- Modes: switch via `aceEditor.session.setMode(ACE_MODES[lang])` on language change
- Options: `fontSize: 14px`, `tabSize: 4`, `useSoftTabs: true`, `showPrintMargin: false`
- Read code: `aceEditor.getValue()`
- Set code: `aceEditor.setValue(code, -1)` (the -1 moves cursor to start)

For Rust, POST to `https://play.rust-lang.org/execute` with:
```json
{"channel": "stable", "mode": "debug", "edition": "2021", "crateType": "bin", "tests": false, "code": "..."}
```

### Per-Language Requirements

- Each problem needs **starter code in all 3 languages** (function signature + types)
- Each problem needs **test code builders per language** (how to call the function and capture result)
- TypeScript: use interfaces for type definitions in starter
- Rust: use structs + derive macros, serialize output as JSON via manual format! in main()
- Show a badge: "offline" (green) for Python/TS, "requires internet" (yellow) for Rust
- Default language: Python

### Problem Generation Strategy

1. **Fetch the job posting** via WebFetch
2. **Extract**: tech stack, required skills, domain, responsibilities
3. **Design 3 problems** that test role-relevant skills:
   - Problem 1: Core skill (e.g., data processing, algorithms relevant to domain)
   - Problem 2: System-level thinking (e.g., safety filters, caching, rate limiting)
   - Problem 3: Multi-signal integration (e.g., routing, scoring, ranking systems)
4. **Ground problems in the company's domain** (healthcare for health tech, finance for fintech, etc.)
5. **Generate reference solutions internally** to verify test case expected outputs
6. **Standard library only** — tests understanding, not library familiarity
7. **Write starter code in all 3 languages** — proper types, idiomatic signatures

### Test Case Design

- Cover happy path, edge cases, and domain-specific scenarios
- Include cases that test: empty/null inputs, boundary values, ordering/tie-breaking
- For float-based outputs, use tolerance in comparison (0.002)
- Test cases must be viewable in a modal (input + expected output as formatted JSON)

### File Naming

`{company}-{role-slug}-challenge.html`

Example: `doctolib-senior-ai-engineer-challenge.html`

## System Design

When user requests system design practice:

1. **Generate a system design prompt** tailored to the role
2. **Provide evaluation rubric** (components to include, trade-offs to discuss)
3. **User sketches in tldraw** (desktop app or local instance)
4. **Evaluate using tldraw-offline agent** — read shapes, connections, labels and assess:
   - Completeness (all required components present?)
   - Data flow correctness (arrows make sense?)
   - Scalability considerations
   - Missing components or concerns
   - Trade-off awareness

## Opening in Browser

After generating the HTML file, ALWAYS open it in the default browser:

```bash
# macOS
open <filepath>.html

# Linux
xdg-open <filepath>.html

# WSL/Windows
wslview <filepath>.html 2>/dev/null || cmd.exe /c start <filepath>.html
```

Detect the platform and use the appropriate command.

## Example Interaction

```
User: "I'm preparing for this role: [link to job posting]"

→ Fetch JD
→ Generate 3 tailored coding problems + test cases
→ Build HTML file
→ Open in browser
→ (Optional) Generate system design prompt for tldraw
```

## Key Principles

- **Python/TypeScript are fully client-side** — Pyodide WASM + TS compiler, no backend needed
- **Rust uses Rust Playground API** — free, no auth, but requires internet
- **Problems must be role-relevant** — not generic LeetCode, but grounded in the company's actual domain
- **Test cases are deterministic** — no LLM-based grading of code output
- **Single file** — no build step, no dependencies, works offline (Python/TS) after initial cache
- **Healthcare/fintech/etc. context** — use domain-appropriate examples in problem descriptions
- **Multi-language** — all problems have starter code in Python, TypeScript, and Rust with proper idioms
