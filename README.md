# learn-prompting

A 7-step framework for writing better prompts, plus a Claude Code slash command (`/review-prompt`) that scores a prompt draft against it.

## Why this exists

Most "prompt engineering guides" are encyclopedias. This one is a checklist: 7 questions you ask yourself before hitting Enter. After internalization, ~2 minutes per prompt.

The framework distills patterns from Anthropic's "Building Effective Agents", Hamel Husain's evals work, and a few hundred hours of practical iteration.

## Files

- **[framework.md](./framework.md)** — the 7 steps with explanations, fascinating examples, and skip-rules.
- **[sources.md](./sources.md)** — curated reading list across 5 layers (applied → fundamental).
- **[commands/review-prompt.md](./commands/review-prompt.md)** — Claude Code slash command, self-contained (framework is inlined).

## How to use the framework

Three modes, in order of investment:

1. **Mentally** — keep the 7 questions in your head. Free, 2 min/prompt after a week of practice.
2. **Reference** — open `framework.md` on a second screen when writing important prompts.
3. **Slash command** — run `/review-prompt [your draft]` in Claude Code; get a score + top 3 concrete fixes.

The 7 questions:

1. **Context** — what files/examples should the model see?
2. **Rubric** — what does GOOD mean, in 5-8 binary criteria?
3. **Roles** — one Writer, or Writer+Critic+Judge?
4. **Prohibitions** — what should NOT happen? (3-5 explicit don'ts)
5. **Loop** — if it iterates, what's the threshold + max iterations?
6. **Real Ground** — a concrete task you have on your plate, not an invented example.
7. **Output Format** — the exact skeleton, not a prose description.

## Installing the `/review-prompt` slash command

The slash command is **self-contained** — the framework is inlined inside it. One file, one step, no URL replacement.

### One-line install

**macOS / Linux:**
```bash
mkdir -p ~/.claude/commands && curl -o ~/.claude/commands/review-prompt.md https://raw.githubusercontent.com/drginthehouse/learn-prompting/main/commands/review-prompt.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands" | Out-Null
Invoke-WebRequest "https://raw.githubusercontent.com/drginthehouse/learn-prompting/main/commands/review-prompt.md" -OutFile "$env:USERPROFILE\.claude\commands\review-prompt.md"
```

### Use it

In Claude Code, run:

```
/review-prompt paste your prompt draft here
```

Or:

```
/review-prompt path/to/your-prompt.md
```

You'll get back a 7-criterion scorecard plus the top 3 concrete fixes (with copy-paste-ready text).

## License

MIT — use, fork, modify freely. Attribution appreciated but not required.
