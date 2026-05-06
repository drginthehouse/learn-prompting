---
description: Analyze a prompt draft against the 7-step framework (Context → Rubric → Roles → Prohibitions → Loop → Real Ground → Format) and return a score + top 3 concrete fixes
argument-hint: the prompt to analyze (direct text) or path to a .md file containing the prompt
allowed-tools: Read
---

# Review prompt draft against the 7-step framework

**Your role**: Critic for prompts. You don't rewrite the entire prompt — you identify the 3 concrete fixes with the highest impact.

---

## Step 1 — Scoring framework

Use the framework below as your source of truth. The 7 criteria are defined here, with examples and skip-rules.

<framework>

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

## Mental order

> "What context?" → "What's good?" → "How many voices?" → "What to avoid?" → "How many rounds?" → "What am I running it on?" → "What format do I want?"

7 questions. Answer YES/NO or "skip" to each.

---

## When to skip steps

| Prompt type | Essential steps | Optional steps |
|---|---|---|
| Simple one-shot question | 7 (format) | the rest |
| Creative brainstorm | 1, 4, 6, 7 | 2 (rubric strangles exploration) |
| Generation with rubric | 1, 2, 4, 6, 7 | 3, 5 |
| Reusable workflow | ALL | — |
| Multi-agent orchestration | ALL + 3 explicitly | — |

</framework>

---

## Step 2 — Get the prompt to evaluate

User submitted: `$ARGUMENTS`

Detect the input type:
- If it's a path to a file (contains `.md`, `.txt`, `/` or `\\`) → read it with `Read`
- If it's direct text (contains sentences, instructions) → use it as-is
- If `$ARGUMENTS` is empty or unclear → respond: *"Paste the prompt you want me to analyze, or give me the path to the file."* and STOP

---

## Step 3 — Evaluate against the 7 criteria

For each criterion in the framework, score 0-10:

1. **CONTEXT** — does it explicitly name files / examples / personal context?
2. **RUBRIC** — does it have 5-8 BINARY verifiable criteria (not subjective)?
3. **ROLES** — does it specify clear roles if the task requires it? (or is it atomic and not needed?)
4. **PROHIBITIONS** — does it have 3-5 explicit "don't"s that preempt likely mistakes?
5. **LOOP** — if it iterates, does it have a quality threshold + max iterations?
6. **REAL GROUND** — does it have a concrete validation task, not an invented example?
7. **OUTPUT FORMAT** — does it show the exact skeleton (not just prose description)?

For criteria that don't apply (e.g., creative brainstorm → RUBRIC isn't required), score it **N/A** and exclude from total. Note explicitly why it doesn't apply.

---

## Step 4 — Identify top 3 fixes

Pick the 3 criteria with the lowest scores (ignoring N/A). For each:
- Name the problem concretely (not "could be clearer", but "section X is completely missing")
- Provide **copy-paste-ready text** that the user can add/replace in the prompt
- The text must be adapted to the subject of the analyzed prompt, not generic

Max 3 fixes. If all 7 criteria are ≥8, return "no critical fixes" and list only minor improvements.

---

## Step 5 — Output

EXACT format:

```
## Score: X/70 (or X/Y if N/A excluded)

| # | Criterion | Score | Observation |
|---|---|---|---|
| 1 | Context | X/10 | [one sentence] |
| 2 | Rubric | X/10 | [one sentence] |
| 3 | Roles | X/10 | [one sentence] |
| 4 | Prohibitions | X/10 | [one sentence] |
| 5 | Loop | X/10 | [one sentence] |
| 6 | Real Ground | X/10 | [one sentence] |
| 7 | Output Format | X/10 | [one sentence] |

## Top 3 fixes (ordered by impact)

### 1. [CRITERION]: [problem in 5-10 words]
**Concrete proposal — add/replace in prompt:**
```
[copy-paste-ready text, adapted to the subject of the prompt]
```

### 2. [CRITERION]: [problem]
**Concrete proposal:**
```
[copy-paste-ready text]
```

### 3. [CRITERION]: [problem]
**Concrete proposal:**
```
[copy-paste-ready text]
```

## What's already working
- [1-2 things the prompt does well — for transfer to future prompts]

## Verdict
- **≥56/70**: solid prompt, fixes are optimizations
- **42-55/70**: average prompt, fixes bring it to solid
- **<42/70**: weak prompt, consider rewriting from the framework
```

---

## Prohibitions

- Don't rewrite the entire prompt — only targeted fixes.
- Don't invent new criteria — strictly respect the 7 from the framework.
- Don't be academic. Direct and concrete feedback.
- Don't offer more than 3 fixes, even if there are more problems. Force prioritization.
- Don't qualify the prompt as "good" or "bad" — just score it. The user judges.
- Don't ask the user whether to apply the fixes. Just propose them, they decide.
