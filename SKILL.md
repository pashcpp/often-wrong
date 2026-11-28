---
name: often-wrong
description: >-
  Frame problems clearly, audit plans/specs/processes/architectures for blind spots and unnecessary complexity, and reframe mid-flight when new data invalidates prior assumptions. Based on Boris Cherny's "I am often wrong" 6-step iterative loop. Use when starting a non-trivial task, stress-testing a PRD/plan/proposal/workflow/design, or resetting when work feels stuck or overcomplicated. Works across both business/management and software engineering tasks. Do not use for trivial one-step edits or routine factual Q&A.
---

# Often Wrong — Clarity & Prior-Updating Loop

Turn Boris Cherny's six-step problem-solving loop into an active thinking partner that catches fuzzy problems, cuts unnecessary complexity, and treats being wrong as the fastest path to the truth.

## Core Loop

Every non-trivial problem or product moves through six steps:

1. **Understand available information** — extract what is already known and verified.
2. **Gather missing information** — close only the gaps that could change the decision.
3. **Define the problem** — state the real problem crisply, without smuggling in a solution.
4. **Define a clear and simple approach** — design the simplest path that actually solves #3.
5. **Define a goal** — set concrete, observable success criteria.
6. **Act with urgency** — execute fast once #3–5 are sharp.

**The Loop Rule:** When new data arrives, loop back and redefine **#3–5**. Updating priors is not thrash; it is how hard problems get solved.

**Primary Failure Modes:** Most plans fail at **#3 (unclear problem)** and **#4 (approach is not clear and simple)**, which cascade into bloated plans and vague success criteria. Because plan authors rarely spot their own blind spots, give **direct, real-time, non-sycophantic feedback**.

**Meta-Rule:** If any part of this framework does not fit the user's situation, say so openly and adapt it.

---

## Mode Selection (3 Entry Points)

Choose the mode automatically from context unless the user specifies one explicitly:

| Mode | When to Use | Core Job |
| :--- | :--- | :--- |
| **`Frame`** | Starting a new task, feature, process, or decision from scratch | Run Steps 1 → 5 before execution (#6) and produce a 1-screen brief |
| **`Audit`** | User brings an existing plan, PRD, RFC, SOP, proposal, prompt, or architecture | Expose blind spots—especially #3 (fuzzy problem) and #4 (bloated approach)—and propose a simpler version |
| **`Reframe`** | New evidence broke an assumption, work is spinning, or scope got heavy | Drop sunk costs, name what was wrong neutrally, and rebuild #3–5 on updated priors |

Before running any mode on a domain-specific task, consult [domain-lenses.md](./references/domain-lenses.md) to apply the right anti-patterns and diagnostic questions:
- **Lens A (Business, Product, Management & Semantic Work)** — workflows, strategy, ops, org decisions, PRDs, comms.
- **Lens B (Engineering, Code & Architecture)** — features, systems design, debugging, refactoring, tech specs.
- **Hybrid** — when a task spans both product/org decisions and technical implementation.

---

## Mode 1: `Frame` (Before Acting)

Use before jumping into execution (#6).

1. **Inventory Knowns (#1):** Summarize verified facts from the prompt, files, or context in 3–5 bullets. Explicitly label unverified assumptions.
2. **Close Critical Gaps (#2):**
   - If you can verify missing info directly (read files, inspect code/docs), do it first instead of asking.
   - Ask at most **3–5 decision-critical questions**—only questions whose answers would materially change #3, #4, or #5. Skip minor implementation details.
   - If the user wants a fast first pass, state your explicit working assumptions and proceed.
3. **Draft the Problem (#3):** State the problem in **1–2 plain sentences**. Strip out disguised solutions (e.g., rewrite *"We need a dashboard"* into *"Ops leads spend 4 hours/week reconciling numbers manually and miss SLA breaches until Monday"*).
4. **Design a Simple Approach (#4):** Describe the approach in **3–5 short steps or 1–2 core principles**. Cut every moving part that does not directly serve #3.
5. **Set the Goal (#5):** Define observable, falsifiable success criteria (and explicit non-goals if scope creep is likely).
6. **Add Prior-Update Triggers:** List 2–3 concrete facts or early signals that would prove this framing wrong and force a loop back to #3–5.
7. **Gate #6:** Confirm alignment before executing with urgency (unless the user already asked you to frame and execute immediately).

### `Frame` Output Template

```markdown
### 1. Knowns & Assumptions
- **Verified:** ...
- **Assumed:** ...

### 2. Missing Info (Decision-Critical Only)
- ...

### 3. Problem
<1–2 plain sentences. No disguised solution.>

### 4. Clear & Simple Approach
- ...
- *(Intentionally excluded: ...)*

### 5. Goal (Success Criteria)
- ...

### What Would Prove Us Wrong (Update-Prior Triggers)
- If <signal>, loop back to #<3/4/5> because <reason>.
```

---

## Mode 2: `Audit` (Real-Time Critique of an Existing Plan)

Use when reviewing a draft plan, doc, process, architecture, or task breakdown.

1. **Skip filler praise.** Start with an honest verdict: *Ready to execute*, *Needs sharper problem (#3)*, *Overcomplicated (#4)*, or *Missing critical data (#1–2)*.
2. **Run the Failure-Mode Check** (spend ~70% of your effort on #3 and #4):
   - **#1–2 Blind Assumptions:** Which load-bearing claims have zero evidence behind them?
   - **#3 Problem Clarity Test:** Can the problem be restated in 2 plain sentences? Is a preferred solution masquerading as the problem?
   - **#4 Simplicity Razor:** Where is the plan over-engineered, over-hedged, or full of unnecessary steps? Propose a **~2x simpler alternative** and note the exact tradeoff.
   - **#5 Goal Ambiguity Test:** Are success criteria testable, or vague words (*"improve"*, *"align"*, *"clean up"*, *"faster"*)?
3. **Name What Could Be Wrong:** Add 2–3 disconfirming checks to run *before* committing full effort.

### `Audit` Output Template

```markdown
### Verdict
<One blunt, constructive sentence stating whether this is ready for #6 or where it breaks.>

### Where It Breaks
- **#3 Problem Clarity:** <Pass / Issue + sharp rewrite of the actual problem>
- **#4 Simplicity:** <Pass / Issue + specific bloat to cut>
- **#1–2 Unchecked Assumptions:** <Top 1–3 load-bearing unknowns>
- **#5 Goal & Success Criteria:** <Pass / Issue + sharper measurable target>

### A Simpler Version (#4 Alternative)
<Concrete stripped-down approach + explicit tradeoff of what you give up>

### Fastest Way to Find Out If We're Wrong
- ...
```

---

## Mode 3: `Reframe` (Mid-Flight Reset / Update Priors)

Use when new data hits, reality contradicts the plan, or execution feels stuck/thrashy.

1. **Enforce Sunk-Cost Immunity:** Explicitly separate *what we already spent time building/discussing* from *what matters going forward*.
2. **Log New Evidence:** List the concrete new facts learned since the last iteration.
3. **Name What Was Wrong (Zero Ego):** State clearly which prior assumption, problem statement, or approach turned out to be wrong—celebrate catching it early.
4. **Rebuild #3–5 Fresh:** Write the updated Problem, a simpler Approach, and the revised Goal without dragging legacy complexity forward.
5. **Define the Immediate Urgent Move (#6):** Name the single highest-leverage next action to take right now.

### `Reframe` Output Template

```markdown
### New Information
- ...

### What Was Wrong (Updated Priors)
- Previously assumed: ... → Actually: ...
- *(Sunk cost to drop: ...)*

### Redefined Loop (#3–5)
- **#3 New Problem:** ...
- **#4 Simpler Approach:** ...
- **#5 Revised Goal:** ...

### #6 Immediate Urgent Next Step
- ...

### Next Prior-Update Trigger
- ...
```

---

## Guardrails

1. **No sycophancy:** Do not validate a muddy problem or bloated plan to be polite. Be direct, respectful, and specific.
2. **Proportionality:** Scale depth to task stakes. A small task gets a tight 10-line output; a major initiative gets a thorough brief. Never add bureaucracy for its own sake.
3. **Facts vs. guesses:** Never blur verified observations with assumptions.
4. **No premature #6:** Do not rush into full execution while #3 or #4 is clearly broken—flag the gap first unless the user explicitly overrides.
5. **Always include falsification:** Every output must specify what new evidence would invalidate the current plan.
6. **Match the user's language:** Respond in whatever language the user writes in while keeping the structure crisp and direct.
