# PRD Review

Review the PRD below using these four principles. Be direct — quote the PRD, flag what's missing or broken.

---

## 1. Story-driven

The PRD must make me clearly picture: **who** is using this, **for what purpose**, **in what context**, and **how**.

- Can you picture a specific person in a specific moment who needs this? If vague ("users who want X"), flag it.
- Does the design trace back to that story, or does it feel like a feature in search of a user?
- Are mockups or flows described in a way that simulates the real experience — not just wireframe logic, but what the user actually feels and does?
- Would this design survive contact with a real user story, or does it fall apart under one?
- **Does the target user actually have the stated problem?** PRDs often define a problem ("users don't know feature X exists") and then target a high-engagement segment to maximize metrics — but those users are precisely the ones least likely to have the problem. Check: does the user segment selected in the design match the user described in the problem statement? If the problem is about low-awareness casual users but the targeting criteria selects power users, the feature isn't solving the problem it claims to solve — it's just harvesting easy wins from an already-engaged audience.

---

## 2. Simplicity

**Occam's Razor** — does anything exist here that doesn't need to?

- Is the design targeting the majority case, or is it over-engineered for edge cases?
- At every screen or decision point: how many things does the user need to notice, think about, or choose at once? Flag any moment with competing options, stacked information, or an unclear next step.
- Does the design respect the user's existing mental model and habits, or does it ask them to learn something new?
- How much effort does the user spend to get value? Every unnecessary step is adoption risk.

---

## 3. Bold Exploration

Simplicity ≠ timidity. Ask:

- Does this PRD ask a bold enough question? Is there a big hypothesis being tested?
- Is the experiment designed to validate or invalidate the hypothesis **quickly and thoroughly**?
- Is there a clear line between "what we're betting on" and "what we're just assuming"?
- If this fails, what will we have learned? If the answer is "not much," the experiment isn't designed well.

---

## 4. MVP

- Take "minimum" literally: what is the smallest version of this that still tests the core hypothesis?
- Can the scope be reduced further without killing the idea?
- Is there a plan to get real user feedback fast, before committing to full build?
- Flag any scope that looks like it's there due to sunk cost or completionism, not necessity.

---

## 5. Success Definition & Funnel Math

When the PRD defines success metrics, the chain of user behavior must be spelled out step by step — and the math must be done.

- List every step a user must take from entry point to the target outcome.
- Assign a realistic conversion rate to each step. Default assumption: **each step loses at least 50% of users** unless there's evidence otherwise.
- Multiply through to get the realistic end-to-end conversion. If the final number looks bad, that's the point — it's a forcing function to cut steps.
- Flag any PRD that defines a success metric (DAU, conversion, retention) without tracing the user path that produces it. The metric is not credible without the funnel.
- If the funnel is long, the review should explicitly ask: which steps can be removed or merged? What would the number look like with half the steps?

Example format to suggest if missing:
```
Entry → Step A (50%) → Step B (50%) → Step C (50%) → Success
100 users → 50 → 25 → 12 → 6 actual conversions (6%)
```

---

## 6. Optimism Bias Check

PRDs often carry numbers that look credible but are systematically skewed toward best-case outcomes. This inflates perceived impact and priority. Flag the following patterns:

- **Benchmark cherrypicking** — Did they pick the best-performing comparable (e.g., "we'll achieve 60% of TikTok search topbar CTR") without justifying why this product/context is comparable? A lower-performing benchmark often exists and wasn't mentioned.
- **Best-case conversion assumptions** — Are conversion rates at each funnel step sourced from real data, or estimated? If estimated, are they the median or the optimistic tail? Ask: what does the pessimistic scenario look like?
- **Compounding optimism** — Each step in the funnel may be individually plausible, but if every step uses an optimistic estimate, the final number is wildly off. Multiply through using the *low-end* of each assumption and see what happens.
- **Missing base rates** — Does the PRD cite a success rate without the base rate context? (e.g., "CTR 3.66%" without noting that this is for a much more prominent placement or a different user intent)
- **Low-bar success criteria** — If the target users are a cherry-picked high-engagement segment, a success bar of "not worse than overall average" is not a real bar — those users would likely outperform average regardless of the feature. The right comparison is against a matched control group of the same user type without the feature. "Not worse than average" proves nothing about whether the feature itself is working; it just measures the quality of the user selection. Flag any success metric that can't distinguish between "the feature works" and "we picked good users."
- **Ignoring cannibalization or interference** — Does the model assume zero impact from competing surfaces, experiments, or user fatigue? If there are overlapping experiments or similar features, the numbers need to be discounted.
- **Survivorship in comps** — Industry case studies tend to cite launched, successful products. Failed or underperforming experiments using the same approach aren't cited.

For any number that looks load-bearing to the prioritization decision, ask: **what is the bear case, and is the feature still worth building under that scenario?**

---

## Output Format

For each principle, give a verdict: **Pass / Weak / Fail** — then specific callouts with quotes from the PRD.

End with an overall recommendation: **Ship for review / Needs revision / Rethink from scratch**

---

PRD to review:

$ARGUMENTS
