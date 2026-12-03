# often-wrong

> *"All this to say, I love being wrong. It is my favorite, because it helps me more clearly define the problem, find the right solution, learn more quickly, and solve the problem."*
>
> Boris Cherny, [**"I am often wrong"**](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html)

An open-source AI agent skill that turns Boris Cherny's 6-step problem-solving loop into a direct, practical thinking partner.

Most plans don't fail on execution. They fail on **step 3 (unclear problem)** and **step 4 (approach isn't clear and simple)**, and plan authors rarely spot their own blind spots. `often-wrong` gives your agent a disciplined protocol to catch those blind spots early, cut complexity, and update priors fast whenever new information arrives.

Works across **business, product & management workflows** (PRDs, SOPs, org/process design, strategy memos) and **software engineering** (specs, architecture, debugging, refactoring).

---

## The 6-Step Loop

1. Understand available information
2. Gather missing information
3. **Define the problem** *(top failure mode)*
4. **Define a clear and simple approach** *(top failure mode)*
5. Define a goal
6. Act with urgency to achieve the goal

Whenever new information arrives, **loop back and redefine steps 3 to 5**, then keep moving.

---

## 3 Entry Points (Modes)

The skill automatically picks the right mode from context, or you can call one directly:

| Mode | When to Use | What You Get |
| :--- | :--- | :--- |
| **`Frame`** | Starting a new task, initiative, feature, or process | A crisp 1-screen brief (Knowns, Critical Gaps, Problem, Simple Approach, Goal, and *What Would Prove Us Wrong*) before jumping into execution |
| **`Audit`** | Reviewing an existing plan, PRD, SOP, spec, or architecture | Direct critique targeting fuzzy problems (step 3), unnecessary complexity (step 4), unchecked assumptions, and a simpler alternative |
| **`Reframe`** | Mid-flight when new facts hit, assumptions break, or work feels stuck | Sunk-cost reset: names what was wrong neutrally, rebuilds steps 3 to 5 on updated priors, and sets the next concrete step (step 6) |

### 2 Built-in Domain Lenses

Loaded on demand from [`references/domain-lenses.md`](./references/domain-lenses.md):
- **Business, Product & Management:** catches disguised solutions, process theater, activity-as-goal, and multi-stakeholder mush.
- **Engineering & Architecture:** catches solution-first tickets, symptom-patching, premature abstraction, and vague definitions of done.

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

Copy [`SKILL.md`](./SKILL.md) (and optionally [`references/domain-lenses.md`](./references/domain-lenses.md)) into your **Project Knowledge**, **Custom Instructions**, or **System Prompt**.

---

## Example Prompts

**Business / Management:**
- *"Use `often-wrong` in Audit mode on this Q3 onboarding redesign doc. Tell me where the problem or approach is broken."*
- *"Let's Frame a plan to cut our support escalation backlog before we jump into hiring or tooling."*
- *"Reframe: our customer interviews contradicted our main pricing assumption. Here are the notes, let's update priors."*

**Engineering / Product:**
- *"Audit this architecture RFC with `often-wrong`. Where am I over-engineering it?"*
- *"Frame this performance investigation before I start refactoring the pipeline."*
- *"Reframe our debugging plan. We just checked production logs and the bottleneck isn't the database."*

---

## Credits

Inspired by Boris Cherny's blog post [**"I am often wrong"**](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html) (September 19, 2026). This is an independent open-source skill adapting those principles for AI-assisted workflows.

## License

MIT
