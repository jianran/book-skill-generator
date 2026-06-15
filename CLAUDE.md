# Book Skill Generator

Generate Claude Code reference skills from any book using web search and synthesis.

## Available Skills

- `/book-to-skill` — Generate skills from a book title

## Usage

```
/book-to-skill "Book Title"
```

Claude will:
1. Web-search the book's key concepts (3 queries, 3–5 sources)
2. Extract 6–8 core frameworks and mental models
3. Write skill files to `~/.claude/skills/<book-slug>/`
4. Append a discovery block to `~/.claude/CLAUDE.md`

After generation, each concept is available as a slash command:

```
/contrarian-thinking    ← from Zero to One
/habit-loop             ← from Atomic Habits
/build-measure-learn    ← from The Lean Startup
```
