# often-wrong

> *"All this to say, I love being wrong. It is my favorite, because it helps me more clearly define the problem, find the right solution, learn more quickly, and solve the problem."*
>
> Boris Cherny, [**"I am often wrong"**](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html) (September 19, 2026)

An open-source AI agent skill that turns Boris Cherny's 6-step problem-solving loop into a direct, practical thinking partner.

Most plans don't fail on execution. They fail on **step 3 (unclear problem)** and **step 4 (approach isn't clear and simple)**, and plan authors rarely spot their own blind spots. `often-wrong` inspects relevant project files first, routes to the single right mode, cuts bloat, separates verified facts from assumptions, and closes with falsifiable triggers to update priors fast.

Works across **business, product & ops workflows** (PRDs, SOPs, process design, strategy memos, LLM pipelines) and **software engineering** (specs, architecture, debugging, refactoring).

---

## The 6-Step Loop

1. Understand available information
2. Gather missing information
3. **Define the problem** *(top failure mode)*
4. **Define a clear and simple approach** *(top failure mode)*
5. Define a goal
6. Act with urgency to achieve the goal

Whenever new information arrives, **loop back and redefine steps 3 to 5**, then keep moving. Trivial one-step edits exit early via a `bail` gate (`≤ 4` lines) instead of forcing bureaucracy.

---

## 3 Modes (Progressive Disclosure)

Loads **only** the selected branch file from `references/` instead of dumping all three templates into context:

| Mode | When to Use | Loaded Reference |
| :--- | :--- | :--- |
| **`Frame`** | Starting a new task, feature, process, or decision from scratch | [`references/frame.md`](./references/frame.md) |
| **`Audit`** | Reviewing an existing plan, PRD, RFC, SOP, proposal, or architecture | [`references/audit.md`](./references/audit.md) |
| **`Reframe`** | Mid-flight when new facts hit, assumptions break, or work feels stuck | [`references/reframe.md`](./references/reframe.md) |

### 2 Built-in Domain Lenses

Loaded on demand from [`references/domain-lenses.md`](./references/domain-lenses.md):
- **Business, Product & Ops:** catches disguised solutions, process theater, premature scaling, activity-as-goal, and unhealthy thrash.
- **Engineering & Architecture:** catches solution-first tickets, symptom patching, phantom bottlenecks, premature abstraction, and vague done bars.

---

## Included Files

- [`SKILL.md`](./SKILL.md) - 5-step core protocol, throwaway `bail` gate, and mode routing table
- [`references/frame.md`](./references/frame.md) - `Frame` workflow and 1-screen brief template
- [`references/audit.md`](./references/audit.md) - `Audit` critique workflow and simpler-alternative template
- [`references/reframe.md`](./references/reframe.md) - `Reframe` sunk-cost reset workflow and template
- [`references/domain-lenses.md`](./references/domain-lenses.md) - business/ops and engineering failure modes + healthy churn vs. thrash table
- [`agents/openai.yaml`](./agents/openai.yaml) - metadata for OpenAI Codex compatibility (manual invocation by default)
- [`LICENSE`](./LICENSE) - MIT license

---

## Installation

### Agent Skills CLI (Antigravity, Claude Code, Cursor, Codex, etc.)

```bash
npx skills add pashcpp/often-wrong
```

### Manual Global Install

```bash
git clone https://github.com/pashcpp/often-wrong.git ~/.agents/skills/often-wrong
```

### Plain-Text LLMs (ChatGPT, Claude, Gemini Web UI)

Copy [`SKILL.md`](./SKILL.md) along with the mode file(s) you need from [`references/`](./references/) (plus [`references/domain-lenses.md`](./references/domain-lenses.md)) into your **Project Knowledge**, **Custom Instructions**, or **System Prompt**.

### Invocation Note

Heavy thinking skills work best when invoked deliberately (`/often-wrong`). On OpenAI Codex, `agents/openai.yaml` sets `allow_implicit_invocation: false` (manual-only). On Claude Code, add `disable-model-invocation: true` to `SKILL.md` frontmatter if you want strictly manual invocation with zero always-on context load.

---

## Example Prompts

**Business / Ops:**
- *"/often-wrong Audit this Q3 onboarding redesign doc. Tell me where the problem or approach is broken."*
- *"/often-wrong Frame a plan to cut our support escalation backlog before we jump into hiring or tooling."*
- *"/often-wrong Reframe: our customer interviews contradicted our main pricing assumption. Here are the notes."*

**Engineering / Product:**
- *"/often-wrong Audit this architecture RFC. Where am I over-engineering it?"*
- *"/often-wrong Frame this performance investigation before I start refactoring the pipeline."*
- *"/often-wrong Reframe our debugging plan. Production logs just showed the bottleneck isn't the database."*

---

## Related Skills

Part of a small set of composable thinking skills adapted from Anthropic engineers' field notes:

| Skill | Question It Answers | Inspired By |
| :--- | :--- | :--- |
| [**`often-wrong`**](https://github.com/pashcpp/often-wrong) | Am I solving the right problem simply? | Boris Cherny |
| [**`discover-unknowns`**](https://github.com/pashcpp/discover-unknowns) | What don't I see before work gets expensive? | Thariq Shihipar |
| [**`be-ambitious`**](https://github.com/pashcpp/be-ambitious) | Did I set the ceiling too low on outcome, rigor, or method? | Felix Rieseberg |

---

## Credits

Inspired by Boris Cherny's blog post [**"I am often wrong"**](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html) (September 19, 2026). Skill structure informed by Matt Pocock's progressive-disclosure and completion-criterion principles. This is an independent open-source skill.

## License

MIT
