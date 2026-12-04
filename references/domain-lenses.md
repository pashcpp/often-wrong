# Domain Lenses

Pick Lens A, Lens B, or Hybrid. Use these failure modes to diagnose plans sharply.

## Lens A: Business, Product, Ops & Management

Applies to: strategy, PRDs, workflows, ops, org design, hiring, GTM, stakeholder proposals, LLM content/ops pipelines.

**Failure modes:**
- **Disguised solution (step 3):** naming a deliverable as the problem (*"we need a weekly sync"*, *"we need an AI chatbot"*, *"we need a new CRM workflow"*).
- **Symptom chasing (step 3):** treating a downstream annoyance (*"too many Slack pings"*) instead of the cause (*"unclear ownership"*).
- **Multi-stakeholder mush (step 3):** stuffing competing goals into one vague sentence so nothing wins a tradeoff.
- **Process theater (step 4):** templates, committees, or automated routines built for the feeling of control instead of fixing the bottleneck.
- **Premature scaling (step 4):** enterprise SOPs or multi-bot fleets for a problem that happened twice.
- **Activity as goal (step 5):** counting outputs (*"ship deck"*, *"run 5 workshops"*) instead of outcomes (*"cut onboarding from 14 days to 3 days"*).

**Diagnostic questions:**
1. *If we do nothing for 30 days, what breaks and for whom?*
2. *What is the manual version we could test on 3 cases this week before building automation?*
3. *Which step exists from habit or sunk cost rather than solving step 3?*
4. *What observable behavior proves this worked beyond finishing the checklist?*

## Lens B: Engineering, Code & Architecture

Applies to: features, system design, debugging, refactoring, migrations, performance, agent harnesses.

**Failure modes:**
- **Solution-first ticket (step 3):** *"add Redis caching"*, *"refactor auth into a microservice"*, *"switch to event sourcing"* without measuring what is actually slow or failing.
- **Symptom patching (step 3):** adding retries, sleeps, or null-checks instead of finding why invalid state occurs.
- **Phantom bottleneck (step 3):** optimizing hypothetical scale without logs, profiles, or traffic numbers.
- **Premature abstraction (step 4):** generic plugin/CLI framework for one or three simple use cases.
- **Big-bang rewrite (step 4):** replacing a working setup from scratch instead of fixing the broken seam.
- **Vague done bar (step 5):** *"cleaner"*, *"more reliable"* with no checkable test, metric, or rollback plan.

**Diagnostic questions:**
1. *What measured evidence (logs, repro, traffic) proves this bottleneck exists now?*
2. *If forced to ship in 1/3 the time, which abstraction or service gets deleted first?*
3. *How do we verify step 5 deterministically and roll back safely if wrong?*

## Healthy Churn vs. Unhealthy Thrash (for Reframe)

| Dimension | Healthy Churn (Loop Back) | Unhealthy Thrash (Stop & Inspect) |
| :--- | :--- | :--- |
| **Trigger** | Concrete new data, failed test, or real constraint | Boredom, anxiety, shiny-object syndrome |
| **Scope** | Redefines steps 3 to 5 around what changed | Rewrites everything without naming what broke |
| **Complexity** | Gets *clearer and simpler* after each reset | Gets *bigger and more hedged* after each reset |
