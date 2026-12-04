---
name: often-wrong
description: "Frame unclear problems, audit plans for blind spots and bloat, or reframe mid-flight when new evidence breaks assumptions. Based on Boris Cherny's 6-step loop."
---

# Often Wrong

Adapted from Boris Cherny, [I am often wrong](https://borischerny.com/management,/product/2026/09/19/I-am-often-wrong.html) (September 19, 2026).

Run a direct, zero-fluff thinking loop to sharpen problems, cut bloat, and update **priors** fast when new evidence hits.

**The 6-step loop:** (1) understand available info, (2) gather missing info, (3) **define the problem**, (4) **define a clear, simple approach**, (5) define a goal, (6) act with urgency. Most plans break at **step 3** (blurry problem or disguised solution) and **step 4** (overcomplicated approach). When new data arrives, **loop** back to steps 3 to 5.

## 1. Capture and Gate

Read the request, plan, or situation (if none is provided, ask in one line and stop).
- **Throwaway gate:** if the task is a trivial one-step edit or routine factual Q&A, **bail**: state why in one line, give the direct answer or action in ≤ 4 lines, and stop.
- **Fit check:** if part of the 6-step loop does not fit this situation, state that openly and adapt it.

*Done when:* the input is summarized in one line and trivial tasks have exited via **bail**.

## 2. Ground

Run read-only inspection on paths, files, logs, or docs directly relevant to the task before asking questions:
- When a referenced directory holds ≤ 6 primary files, read **every** primary file.
- Separate verified observations (`[verified]`) from unverified assumptions (`[assumed]`).
- Keep inspection scoped to the task; omit secrets, credentials, and unrelated private filenames.

*Done when:* every fact answerable from the available project has been verified, leaving only genuine decision-changing gaps.

## 3. Pick Mode and Read Reference

Choose **one** mode from context (or follow the user's explicit mode). **Read** its reference file before drafting:

| Mode | Fits when | Pointer |
| :--- | :--- | :--- |
| **`Frame`** | Starting a new task, feature, process, or decision from scratch | Read [`references/frame.md`](references/frame.md) |
| **`Audit`** | Reviewing an existing plan, PRD, RFC, SOP, proposal, or architecture | Read [`references/audit.md`](references/audit.md) |
| **`Reframe`** | New evidence broke an assumption, work is spinning, or scope drifted | Read [`references/reframe.md`](references/reframe.md) |

For business, product, ops, or engineering tasks, also read [`references/domain-lenses.md`](references/domain-lenses.md) to apply the matching failure modes.

*Done when:* the mode is named and its reference file (plus `domain-lenses.md` when domain-specific) has been read.

## 4. Deliver Sharp Output

Follow the loaded mode's template in the user's language. Single source of truth: state each fact, gap, or cut **once**.
- Scale depth to task stakes (small task: ~10 tight lines; major initiative: one crisp screen).
- Give direct, constructive feedback without filler praise.
- Always close with falsifiable triggers that would prove the current framing wrong (**falsify**).

*Done when:* every required template section is filled concisely, verified facts are separated from assumptions, and at least 2 concrete **falsify** triggers are included.

## 5. Gate Execution (Step 6)

Stop before executing step 6 unless the user explicitly instructed to proceed immediately. End with **one line** confirming alignment on steps 3 to 5 (or naming the single blocking question first).

*Done when:* no project edits have been executed and the next decision is one crisp line.
