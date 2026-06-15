---
name: book-to-skill
description: Generate Claude Code reference skills from any book. Invoke as /book-to-skill "Book Title" to web-search the book's key concepts and create skill files at ~/.claude/skills/<book-slug>/.
---

# Book to Skill Generator

Turn any book into a set of Claude Code reference skills you can invoke in any project.

## Usage

```
/book-to-skill "Book Title"
```

---

## Step 1 — Search

Web search using all three queries:

- `"<Book Title>" key concepts frameworks summary`
- `"<Book Title>" chapter breakdown table of contents`
- `"<Book Title>" main ideas <author name if known>`

Read at least 3 sources. Record the author's full name and the book's domain (e.g., startup/business, productivity, leadership, design, investing).

---

## Step 2 — Extract Concepts

Identify **6–8 core concepts** from your research. Prefer frameworks, mental models, and actionable principles over anecdotes or introductory chapters.

For each concept, capture:

| Field | Description |
|-------|-------------|
| `name` | Short memorable name, 2–4 words (e.g., "Contrarian Thinking") |
| `slug` | Kebab-case version (e.g., `contrarian-thinking`) |
| `description` | One sentence: what it is and why it matters |
| `framework` | 3–8 bullet points — the core mental model |
| `questions` | 2–3 specific application questions |

---

## Step 3 — Build the Slug

Convert the book title to a filesystem slug:

- Lowercase everything
- Replace spaces and special characters with hyphens
- Drop a leading article (a, an, the) only if the title starts with one
- Examples:
  - `"Zero to One"` → `zero-to-one`
  - `"The Lean Startup"` → `lean-startup`
  - `"Atomic Habits"` → `atomic-habits`
  - `"Deep Work"` → `deep-work`

---

## Step 4 — Generate Skill Files

Read the template at `~/.claude/skills/book-to-skill/skill-template.md` (installed alongside this skill). If that path does not exist, look for `skill-template.md` in the same directory as this file. For each concept, create a file at:

```
~/.claude/skills/<book-slug>/<concept-slug>.md
```

Follow the template exactly. No `<angle bracket>` placeholders may remain in any output file.

---

## Step 5 — Update ~/.claude/CLAUDE.md

Append this block to the end of `~/.claude/CLAUDE.md`:

```markdown
## <Book Title> — Skills

When a <domain> topic comes up, check `~/.claude/skills/<book-slug>/` — <N> skills based on *<Book Title>* by <Author>:

- `/<concept-1-slug>` — <concept-1 description>
- `/<concept-2-slug>` — <concept-2 description>
- ... (repeat for all N generated skills)
```

Replace `<domain>` with the book's subject area. If `~/.claude/CLAUDE.md` does not exist, create it with this block as the entire content. If it exists, append the block and match the style of existing entries.

---

## Step 6 — Confirm

Report:

1. Book title, author, and slug used
2. Full list of generated skills with slash commands and one-line descriptions
3. Path where files were saved (`~/.claude/skills/<book-slug>/`)
4. Confirmation that `~/.claude/CLAUDE.md` was updated

Example output:

```
Generated 6 skills from "Zero to One" by Peter Thiel → ~/.claude/skills/zero-to-one/

/contrarian-thinking  — Find truths that most people disagree with
/secrets              — Every great business is built on a secret others missed
/monopoly-power       — Competition destroys profits; aim to be a monopoly
/last-mover-advantage — It's better to be the last great company than the first
/sales-distribution   — Distribution matters as much as product
/founder-paradox      — Founders must be simultaneously insider and outsider

~/.claude/CLAUDE.md updated — skills will auto-load in future sessions.
```
