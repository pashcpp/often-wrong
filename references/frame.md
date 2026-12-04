# Mode: Frame (Before Acting)

Use when starting a non-trivial task, feature, process, or decision before jumping to execution (step 6).

## Steps

1. **Knowns & assumptions (step 1):** 3 to 5 tight bullets split into verified facts and unverified assumptions.
2. **Critical gaps (step 2):** verify everything readable first. Ask at most **3 to 5** decision-changing questions (skip minor implementation trivia). If asked for a fast first pass, state working assumptions and proceed.
3. **Problem (step 3):** 1 to 2 plain sentences describing the real bottleneck, with zero disguised solution (e.g. not *"we need a dashboard"*, but *"ops leads spend 4h/week reconciling numbers manually and miss SLA breaches until Monday"*).
4. **Clear, simple approach (step 4):** 3 to 5 short steps or 1 to 2 core principles serving step 3 directly. Apply a simplicity **razor**: list what is intentionally excluded.
5. **Goal (step 5):** concrete, observable, testable success criteria (plus non-goals if scope creep is likely).
6. **Falsify triggers:** 2 to 3 early signals that would disprove this framing and force a **loop** back to steps 3 to 5.

## Output Template

```markdown
### 1. Knowns & Assumptions
- **Verified:** ...
- **Assumed:** ...

### 2. Missing Info (Decision-Critical Only)
- ...

### 3. Problem
<1 to 2 plain sentences. No disguised solution.>

### 4. Clear & Simple Approach
- ...
- *(Intentionally excluded: ...)*

### 5. Goal (Success Criteria)
- ...

### What Would Prove Us Wrong
- If <signal>, loop back to step <3/4/5> because <reason>.
```
