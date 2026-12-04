# Mode: Audit (Critique an Existing Plan)

Use when reviewing a draft plan, PRD, RFC, SOP, architecture, or task breakdown. Spend ~70% of your effort on **step 3 (problem)** and **step 4 (simplicity)**.

## Steps

1. **Direct verdict first:** start with one blunt, constructive verdict (*Ready to execute*, *Needs sharper problem (step 3)*, *Overcomplicated (step 4)*, or *Missing critical data (steps 1 to 2)*). Skip warm-up praise.
2. **Failure-mode check:**
   - **Step 3 (problem clarity):** can it fit in 2 plain sentences? Is a preferred solution posing as the problem?
   - **Step 4 (simplicity razor):** name exact bloat, premature abstractions, or unnecessary moving parts to delete.
   - **Steps 1 to 2 (blind assumptions):** top 1 to 3 load-bearing claims with zero verified evidence.
   - **Step 5 (goal test):** replace vague words (*"improve"*, *"align"*, *"cleaner"*, *"faster"*) with observable pass/fail criteria.
3. **Simpler alternative:** propose a stripped-down approach (~2x simpler) and state the exact tradeoff given up.
4. **Fastest falsify checks:** 2 to 3 cheap disconfirming checks to run before committing full effort.

## Output Template

```markdown
### Verdict
<One blunt, constructive sentence stating whether this is ready or where it breaks.>

### Where It Breaks
- **Problem clarity (step 3):** <Pass / Issue + sharp rewrite>
- **Simplicity (step 4):** <Pass / Issue + exact bloat to cut>
- **Unchecked assumptions (steps 1 to 2):** <Top 1 to 3 load-bearing gaps>
- **Goal & criteria (step 5):** <Pass / Issue + observable target>

### A Simpler Version
<Concrete stripped-down alternative + explicit tradeoff.>

### Fastest Way to Find Out If We're Wrong
- ...
```
