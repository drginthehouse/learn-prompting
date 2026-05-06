
## 1. CONTEXT — "What does the model need to know upfront?"

**Question**: What files, examples, or prior conversations should Claude see so it doesn't start from zero?

**Fascinating example**: *"Read my CLAUDE.md and any existing brand/voice documents in this vault."* — doesn't ask for copy from scratch; asks for copy anchored in your history.

**Skip if**: it's a one-shot question with no personal context.

**Concrete output**: a list of 1-4 documents named explicitly in the prompt (paths or clear descriptions).

---

## 2. RUBRIC — "What does GOOD actually mean?"

**Question**: Write 5-8 BINARY (pass/fail) criteria for excellent output. If you can't write them, it means you don't yet know what you want — stop and clarify first.

**Fascinating example**: *"no metaphor-piling", "every user flow has entry point, happy path, 2+ edge cases, and KPI", "every feature links to a strategic goal from the Playing-to-Win doc"* — all visually verifiable, not subjective.

**Skip if**: free creative prompt (brainstorm) where you want exploration, not judgment.

**Concrete output**: a `<rubric>` section with 5-8 lines, each starting with a verifiable verb ("has", "doesn't have", "includes", "excludes", "links to", "contains N+ of").

---

## 3. ROLES — "One brain or several?"

**Question**: Do I just need a **Writer**, or does the output get better with tension between roles?

**Common patterns**:
- Writer + Critic + Judge
- Planner + Executor + Reviewer
- Researcher + Synthesizer
- Devil's Advocate + Defender

**Fascinating example**: *"spawns three parallel Task agents: a Writer (drafts 3 variants), a Critic (scores each variant against the rubric with line-by-line feedback), and a Judge (picks the best or demands a rewrite)."*

**Rule**: if you can't articulate what each role does IN ADDITION to the others, the prompt doesn't need it. Max 3 roles to start; 4+ becomes noise.

**Skip if**: simple atomic task ("summarize this text").

**Concrete output**: 1-3 roles, each with one sentence: "WHAT it does" + "based on WHAT".

---

## 4. PROHIBITIONS — "What should NOT happen?"

**Question**: Where does Claude tend to mess up on this kind of task? Write 3-5 explicit prohibitions.

**Fascinating example**: *"Do NOT create any files I didn't ask for, and ask before writing feedback files."* — preempts the anticipated failure itself.

**Rule**: prohibitions are as important as positive instructions. The model doesn't guess what you DON'T want — you have to tell it.

**Useful prohibition patterns**:
- No unrequested files
- No unnecessary jargon when plain language works
- No invented sources (`[to verify]` if uncertain)
- No closing summary unless I ask
- No verbosity (X words max)

**Concrete output**: a `<prohibitions>` / "Never:" section with 3-5 lines.

---

## 5. LOOP — "Iteration with a budget, not aspirational"

**Question**: Is there an automatic stopping criterion? Minimum quality threshold? Maximum iterations?

**Fascinating example**: *"Iterate up to 4 cycles automatically, only returning drafts that score ≥8/10 on the rubric."* — NOT "iterate until it's good", always with a number.

**Skip if**: single-pass task (direct generation, no self-critique).

**Concrete output**: an explicit sentence like *"max N iterations, threshold X/Y, if exceeded return best-effort + transparent note."*

---

## 6. REAL GROUND — "What am I testing this on right now?"

**Question**: What's the CONCRETE task from my life that I'm running for validation? Not an invented example — a real task you have on your plate today anyway.

**Fascinating example**: *"Test it on a real task: draft a LinkedIn post about your team's next milestone."* — not "write a generic LinkedIn post", but one you're writing this week anyway.

**Rule**: if you don't have a real task, don't write the prompt yet — it's a dream, not a tool. Prompts built on invented examples fail when you run them on reality.

**Concrete output**: one sentence: *"I'm testing on [concrete task with context]."*

---

## 7. OUTPUT FORMAT — "What does the answer look like exactly?"

**Question**: What structure do I want back? Headers? Bullets? JSON? Table?

**Fascinating example**: *"returns a JSON report of which rubric items pass/fail with specific line references."* — zero parsing ambiguity.

**Rule**: show the format, don't describe it. Put the exact skeleton with `[placeholders]` if needed. Claude follows the format much more faithfully than prose description.

**Concrete output**: an `<output_format>` section with the exact skeleton, including headers, fields, types.

---

## Mental order (2 min/prompt after internalization)

> "What context?" → "What's good?" → "How many voices?" → "What to avoid?" → "How many rounds?" → "What am I running it on?" → "What format do I want?"

7 questions. Answer YES/NO or "skip" to each. The prompt almost writes itself afterward.

---

## When to skip steps

| Prompt type | Essential steps | Optional steps |
|---|---|---|
| Simple one-shot question | 7 (format) | the rest |
| Creative brainstorm | 1, 4, 6, 7 | 2 (rubric strangles exploration) |
| Generation with rubric | 1, 2, 4, 6, 7 | 3, 5 |
| Reusable workflow | ALL | — |
| Multi-agent orchestration | ALL + 3 explicitly | — |

The rule: **the more times the prompt will be run, the more it's worth investing in ALL 7 steps.** For one-shot prompts, 3-4 is enough.

---

## Signals your prompt is still weak

- **Can't articulate the rubric** → you don't know what you want. Don't write yet.
- **Vague verbs**: "improve", "optimize", "make it better" → replace with verifiable verbs.
- **Zero prohibitions** → the model will hallucinate in directions you didn't anticipate.
- **"Write a general X"** → missing Real Ground. Add a concrete task.
- **Format described in prose** → replace with skeleton.
- **No quality threshold in a loop** → infinite or zero iterations.

---

## How to use this file

1. **Mentally** — 7 questions in your head before hitting Enter. Free, 2 min.
2. **Reference** — open `framework.md` on your second screen when writing important prompts.
3. **Slash command** — run `/review-prompt [draft]`; get a score + top 3 concrete fixes.

Recommended: combinations 1+3 for daily use, 2 for important prompts.
