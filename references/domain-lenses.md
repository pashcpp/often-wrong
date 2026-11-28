# Domain Lenses for `often-wrong`

Use these domain-specific failure modes, diagnostic questions, and examples to sharpen `Frame`, `Audit`, and `Reframe` without bloating the core loop.

---

## Lens A: Business, Product, Management & Semantic Work

Applies to: product strategy, PRDs, business processes, operations, org design, hiring/team workflows, go-to-market plans, stakeholder proposals, and text-based LLM workflows.

### Common Failure Modes

- **#3 Disguised Solution:** Framing a deliverable as the problem (*"We need a weekly cross-functional sync"*, *"We need an AI chatbot"*, *"We need a new CRM workflow"*).
- **#3 Symptom Chasing:** Treating a downstream annoyance (*"too many Slack pings"*) instead of the upstream cause (*"unclear ownership and missing decision boundaries"*).
- **#3 Multi-Stakeholder Mush:** Combining three competing goals into one vague sentence so nobody objects—and nobody knows what wins in a tradeoff.
- **#4 Process Theater:** Adding approvals, templates, committees, or status docs to create the *feeling* of control instead of solving the bottleneck.
- **#4 Premature Scaling:** Designing an enterprise-grade SOP for a problem that has happened twice.
- **#5 Activity-as-Goal:** Measuring outputs (*"ship deck"*, *"run 5 workshops"*, *"publish policy"*) instead of outcomes (*"cut onboarding time from 14 days to 3 days"*).

### Sharp Diagnostic Questions

1. *If we do nothing for 30 days, what concretely breaks and for whom?*
2. *Are you describing a pain point, or your favorite solution to an unstated pain point?*
3. *What is the manual, duct-tape version of this we could test with 3 people this week before building a full process?*
4. *Which step in this plan exists only because of organizational habit or politics, not because it solves #3?*
5. *Who is the single owner who can say "no" to scope additions?*
6. *What observable behavior change will prove this actually worked—not just that we finished the checklist?*

### Before → After Example (Business / Process)

- **Blurry Plan:**
  - *Problem:* "Our customer onboarding is inconsistent and needs better alignment across Sales, CS, and Support."
  - *Approach:* "Create a cross-functional working group, build a 25-step Notion playbook, run weekly calibration meetings, and configure automated HubSpot alerts for every handoff stage."
  - *Goal:* "Launch the new onboarding process by Q3."
- **After `often-wrong` Audit:**
  - **#3 Problem:** "New customers wait an average of 9 days after signing before their first working setup because Sales doesn't capture 4 required technical details at close."
  - **#4 Simple Approach:** "Add 4 required fields to the deal-close form and have CS refuse handoff until filled. Run it for 2 weeks on the next 10 deals before writing any playbook."
  - **#5 Goal:** "Median time from signature to first working setup drops from 9 days to ≤ 3 days across the next 10 customers."
  - **What Would Prove Us Wrong:** "If time-to-setup stays > 5 days even when all 4 fields are filled, the real bottleneck is downstream (e.g., customer IT delays or CS capacity), so loop back to #3."

---

## Lens B: Engineering, Code & Systems Architecture

Applies to: feature implementation, system design, debugging, refactoring, migrations, performance work, and AI/agent pipelines.

### Common Failure Modes

- **#3 Solution-First Ticket:** *"Add Redis caching"*, *"Refactor auth into a microservice"*, *"Switch to event sourcing"* without measuring what is actually slow, fragile, or failing.
- **#3 Fixing the Symptom:** Adding retries, sleeps, null-checks, or catch-all exception handlers without understanding why the invalid state occurs.
- **#3 Phantom Bottleneck:** Optimizing hypothetical scale or latency without profiling, logs, or production metrics (#1–2 skipped).
- **#4 Premature Abstraction:** Building a generic plugin/framework/config DSL for one concrete use case (*"in case we need 5 providers later"*).
- **#4 Big-Bang Rewrite:** Rewriting a working system from scratch instead of isolating and replacing the broken seam incrementally.
- **#5 Vague Definition of Done:** *"Make it cleaner"*, *"improve reliability"*, *"better test coverage"* with no verifiable acceptance check or rollback plan.

### Sharp Diagnostic Questions

1. *What evidence (logs, repro, profiler, user bug) proves this problem actually exists right now?*
2. *Are we fixing the root cause or papering over a symptom?*
3. *If we had to ship a safe, working fix in 1/3 of the time, what abstraction or subsystem would we delete first?*
4. *How many files/services does this touch—and could a smaller seam achieve 90% of the value?*
5. *How will we verify #5 deterministically (test, benchmark, metric), and how do we roll back if we're wrong?*
6. *What is the cheapest experiment or spike to test our riskiest technical assumption before committing to the full build?*

### Before → After Example (Engineering)

- **Blurry Plan:**
  - *Problem:* "Our background jobs are unreliable and hard to maintain; we need a cleaner architecture."
  - *Approach:* "Introduce a generic job orchestration layer with pluggable queues, custom retry DSL, dead-letter dashboard, and migrate all 18 workers."
  - *Goal:* "Complete migration with zero regressions."
- **After `often-wrong` Audit:**
  - **#3 Problem:** "Two billing workers silently drop jobs on transient DB timeouts (~15 failures/week) because they catch errors without re-queuing and lack idempotency keys."
  - **#4 Simple Approach:** "Add idempotency keys and built-in exponential backoff retries to those 2 billing workers first, plus an alert on dead-letter count > 0. Do not touch the other 16 workers."
  - **#5 Goal:** "Zero silently dropped billing jobs over 14 days in production, verified by automated timeout-injection tests and dead-letter alerts."
  - **What Would Prove Us Wrong:** "If dropped jobs continue after fixing those 2 workers, inspect queue broker visibility timeouts and worker OOM kills—loop back to #2–3."

---

## Healthy Churn vs. Unhealthy Thrash

Updating priors is good. Spinning in circles without new evidence is not. Use this check during `Reframe`:

| Dimension | Healthy Churn (Loop Back!) | Unhealthy Thrash (Stop & Inspect) |
| :--- | :--- | :--- |
| **Trigger** | Concrete new data, user feedback, failed experiment, or newly discovered constraint | Anxiety, boredom, ungrounded opinion, or shiny-object syndrome |
| **Scope of Change** | Cleanly redefines #3–5 based on what changed | Rewrites everything from scratch without naming what was wrong |
| **Memory** | Explicitly records what assumption failed so you don't repeat it | Loops between the same 2–3 options repeatedly |
| **Complexity Trend** | Plan gets *clearer and simpler* after each reset | Plan gets *bigger and more hedged* after each reset |
