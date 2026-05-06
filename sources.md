# Study sources — prompt engineering & agentic patterns

Consolidated list, organized in 5 layers, from applied to fundamental.

---

## Layer 1 — Prompt engineering & agentic patterns

*The practical core. Start here.*

- [Anthropic — Prompt Engineering docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) — official guide, XML tags, chain-of-thought, role prompting
- [Anthropic — Interactive Tutorial (Jupyter)](https://github.com/anthropics/prompt-eng-interactive-tutorial) — 9 hands-on chapters, separates instructions from data clearly, XML rubrics
- [Anthropic — Building Effective Agents (blog, Dec 2024)](https://www.anthropic.com/research/building-effective-agents) — CANONICAL for Writer/Critic/Judge, routing, orchestrator-workers
- [Anthropic — Claude Cookbooks](https://github.com/anthropics/claude-cookbooks) — folder `/patterns/agents` has complete code for evaluator-optimizer, prompt chaining, tool use *(verify the exact repo name, may also be `anthropic-cookbook`)*
- [Andrew Ng — Agentic AI course (DeepLearning.AI)](https://www.deeplearning.ai/courses/agentic-ai/) — short, code labs, 4 pillars (Reflection, Tool Use, Planning, Multi-Agent)
- [Andrew Ng — The Batch (newsletter)](https://www.deeplearning.ai/the-batch/) — "Agentic Design Patterns" series (4 editions, 2024) in archive, search by title
- [Lilian Weng — "LLM Powered Autonomous Agents"](https://lilianweng.github.io/posts/2023-06-23-agent/) — long technical article, conceptual map: memory, planning, tool use
- [Simon Willison — blog](https://simonwillison.net) — daily observer, the best for "what's happening right now"
- [LangGraph (GitHub)](https://github.com/langchain-ai/langgraph) + [docs](https://langchain-ai.github.io/langgraph/) — the standard for cyclical state machines (Writer→Critic loop with conditional edges)
- [Phoenix & Taylor — "Prompt Engineering for Generative AI" (O'Reilly)](https://www.oreilly.com/library/view/prompt-engineering-for/9781098153427/) — applied book: variables, logical chains
- [Elvis Saravia — promptingguide.ai](https://www.promptingguide.ai/) — comprehensive free reference, basic to advanced, different angle than Anthropic
- [Chip Huyen — "Agents" (Jan 2025)](https://huyenchip.com/2025/01/07/agents.html) — recent and technical overview of agentic patterns
- [Andrej Karpathy — "Intro to LLMs" (YouTube)](https://www.youtube.com/@AndrejKarpathy) — 1h foundational video (search "Intro to Large Language Models"), useful for understanding why everything above works

---

## Layer 2 — Evaluations & rubrics

*How you measure if output is good, systematically.*

- [Hamel Husain — "Your AI Product Needs Evals"](https://hamel.dev/blog/posts/evals/) — how to extract rubrics from examples, must-read
- [Eugene Yan — "LLM Evaluators"](https://eugeneyan.com/writing/llm-evaluators/) — evaluation + hallucination detection
- [Shreya Shankar — blog](https://www.sh-reya.com/) — ML evals, human-in-the-loop *(verify URL, may also be `shreya-shankar.com`)*

---

## Layer 3 — TDD & iteration cycles

*Why "loop until pass" works — software fundamentals applied everywhere.*

- [Kent Beck — "Test-Driven Development: By Example"](https://www.oreilly.com/library/view/test-driven-development/0321146530/) — canonical book, thin, read it
- [Michael Feathers — "Working Effectively with Legacy Code"](https://www.oreilly.com/library/view/working-effectively-with/0131177052/) — the "characterization tests" chapter = the pattern of "extract rubric from existing examples"

---

## Layer 4 — Systems thinking & metacognition

*Why you end up writing prompts like the fascinating ones — how people who build systems think, not tasks.*

- [Ethan Mollick — "Co-Intelligence" (book)](https://www.penguinrandomhouse.com/books/740690/co-intelligence-by-ethan-mollick/) — how you delegate entire processes to AI, not just tasks
- [Ethan Mollick — "One Useful Thing" (substack)](https://www.oneusefulthing.org/) — weekly articles, practical and well-argued
- [Donald Schön — "The Reflective Practitioner"](https://www.routledge.com/The-Reflective-Practitioner-How-Professionals-Think-In-Action/Schon/p/book/9781857423198) — the hidden pillar: how you turn tacit expertise into explicit rules (exactly what prompts with rubrics do)
- [Donella Meadows — "Thinking in Systems"](https://www.chelseagreen.com/product/thinking-in-systems/) — short, classic
- [Gerald Weinberg — "The Secrets of Consulting"](https://leanpub.com/thesecretsofconsulting) — "if I see something sounds bad, what rule would detect that?"

---

## Layer 5 — Clear imperative writing

*The form — how you deliver prompts so they work.*

- [John Ousterhout — "A Philosophy of Software Design"](https://web.stanford.edu/~ouster/cgi-bin/book.php) — the "deep modules" chapter explains why good prompts have FEW roles with THICK responsibilities (Writer/Critic/Judge, not 12 micro-roles)
- [Working Backwards — Amazon PR/FAQ](https://www.workingbackwards.com/) — book site + public articles, the best model for writing under constraints

---

## How to use this list

- **Don't read it linearly.** Pick 1 source/week, apply it to a real problem from [framework.md](./framework.md) (step 6 — Real Ground).
- **Layer 1 first.** If you don't know where to start: Anthropic Prompt Engineering docs + Interactive Tutorial + Building Effective Agents. Those 3 get you 80% of the technique.
- **Layer 4 when you feel stuck.** When you no longer understand WHY a technique works, climb to Schön / Weinberg / Meadows. Slow, but they develop the mental model.
- **Integrate with your own workflows**: any custom slash command or workflow you build can take the week's source as input — e.g., *"topic: Anthropic Tutorial ch 4-6"*. That way you integrate this list into your weekly planning without deciding each time.
