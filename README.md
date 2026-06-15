# Book Skill Generator

A Claude Code plugin that generates interactive reference skills from any book.

## What It Does

Invoke `/book-to-skill "Book Name"` and Claude will:

1. Search the web for the book's key concepts (3 queries, 3–5 sources)
2. Extract 6–8 core frameworks and mental models
3. Generate skill files at `~/.claude/skills/<book-slug>/`
4. Update `~/.claude/CLAUDE.md` so skills auto-load in future sessions

## Installation

```bash
claude plugin install https://github.com/<your-username>/book-skill-generator
```

## Usage

```
/book-to-skill "Zero to One"
/book-to-skill "Atomic Habits"
/book-to-skill "The Lean Startup"
```

Once generated, invoke any skill by its concept slug:

```
/contrarian-thinking
/habit-loop
/build-measure-learn
```

## Requirements

- Claude Code with web search enabled
- Write access to `~/.claude/skills/` and `~/.claude/CLAUDE.md`

## Generated Skill Format

Each generated skill is a markdown file with:
- YAML frontmatter (`name`, `description`)
- 2–3 sentence concept summary
- Framework bullet points (the core mental model)
- 2–3 application questions for Q&A with Claude
- Book reference

## License

MIT
