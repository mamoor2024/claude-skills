# claude-skills

Personal Claude Code skill library.

## Skills

### `code-only`

Constrains Claude to answer exclusively from what is written in the codebase.

- Every claim must cite a `file:line` reference.
- Nothing is inferred, assumed, or extrapolated beyond what is literally in the code.
- If information is absent from the codebase the answer is **"Can't say based on code"** — no guesses.

#### Usage

Invoke with `/code-only` in a Claude Code session, or reference it in a `CLAUDE.md`:

```md
Use the `code-only` skill for all explanations in this repo.
```

#### Install into a project

```bash
mkdir -p .claude/skills
curl -sL https://raw.githubusercontent.com/mamoor2024/claude-skills/main/.claude/skills/code-only.md \
  -o .claude/skills/code-only.md
```
