---
name: thought-experiment-deep-reasoning
description: Thought experiments for deep causal reasoning
version: 1.0.0
metadata:
  openclaw:
    emoji: "🔬"
  hermes:
    category: reasoning
    tags: [reasoning, thought-experiments, decision-making, causal-inference]
---

# Thought Experiment & Deep Reasoning

Use this skill to investigate a consequential, ambiguous, or multi-causal question. Its purpose is not to invent a clever story or provide a confident-sounding answer. Build the smallest hypothetical worlds that can expose hidden assumptions, distinguish rival explanations, and yield useful predictions.

Use it for science, technology, AI/agents, product, strategy, business, investment, economics, policy, philosophy, and important personal decisions. Do not use the full workflow for a simple factual lookup or a low-stakes request that only needs a direct answer.

## Operating principles

- Treat observations, governing principles, assumptions, and inferences as different kinds of claims. Do not silently upgrade an assumption into a fact.
- Prefer a minimal model over a rich story. Retain only actors, variables, rules, constraints, observations, and goals that can change the conclusion.
- Change one decisive condition per comparison. If several conditions change, state that the result is a scenario rather than an isolating test.
- Make causal steps explicit. A conclusion should follow from stated rules and assumptions, not from phrases such as “obviously” or “therefore.”
- Separate logical implications of the model from claims about the real world. A thought experiment generates hypotheses and tests; it is not empirical proof.
- Seek disconfirming evidence and rival explanations before settling on a conclusion.
- State uncertainty honestly. Use ranges or calibrated qualitative confidence when data do not support a numerical estimate.

## 1. Frame the real question

Restate the question as one of these, or explain why another framing is better:

- **Explanation:** What mechanism best accounts for observation `O`?
- **Choice:** Which action is robust across plausible futures?
- **Forecast:** Under what conditions will outcome `Y` occur?
- **Design:** What constraint or mechanism must change to improve the system?
- **Test:** What observation could distinguish hypotheses `H1` and `H2`?

List the material inputs in four columns:

| Type | Include |
| --- | --- |
| Facts | Directly observed or well-sourced information |
| Principles | Constraints or mechanisms expected to hold |
| Assumptions | Plausible but unverified premises, priors, or simplifications |
| Inferences | Conclusions that follow only if specified facts, principles, and assumptions hold |

If critical facts are absent, continue with clearly labeled conditional branches rather than fabricating them. Ask one concise clarifying question only when the missing answer would materially change the analysis.

## 2. Build a minimum sufficient model

Define the smallest world that can answer the framed question:

```text
Actors:        who can act, observe, or adapt?
Variables:     what can vary?
Rules:         what causal, economic, physical, or institutional relations apply?
Constraints:   what is scarce, fixed, delayed, or impossible?
Observables:   what can the relevant observer actually measure?
Goals:         what do actors optimize, protect, or avoid?
```

Delete decoration. If removing a detail would not alter a causal branch or an observable prediction, omit it. Name confounders and unknown variables instead of pretending they are absent.

## 3. Choose the sharpest transformation

Select one primary operation and, for complex questions, one adversarial stress test. Choose for discriminatory power, not for variety.

| Operation | Use it when | Prompt to construct |
| --- | --- | --- |
| One-variable contrast | A causal claim has a key driver | Keep the world fixed; vary only `X` |
| Equivalence / indistinguishability | Different mechanisms yield similar observations | Can an observer distinguish World A from B? |
| Counterfactual removal | A mechanism is claimed to be essential | What remains if `M` is absent? |
| Limiting case | A constraint may hide the mechanism | What changes at `0`, `1`, very large, or infinite `X`? |
| Reversal | The assumed causal direction may be wrong | Could `B → A`, or is there a common cause? |
| Reference-frame / role switch | Incentives or measurements differ by observer | Re-evaluate as each actor or scale |
| Perfect-information / perfect-agent test | It is unclear whether the problem is informational | Would the problem persist with complete information or capability? |
| Repetition over time | Adaptation, feedback, or compounding matters | What happens once, repeatedly, and after adaptation? |
| Threshold sweep | Smooth changes may trigger a regime shift | At what value does behavior qualitatively change? |

For each meaningful experiment, define two worlds that differ in one named condition:

```text
World A: baseline assumptions
World B: identical to A except [one modification]
```

When `Observation(A) = Observation(B)`, the current evidence cannot identify the cause. Specify the lowest-cost new observation, measurement, or real-world experiment that would distinguish them.

## 4. Run the worlds, including adaptation

Simulate in causal order. Do not jump from the intervention to the final conclusion.

```text
t0: initial state and intervention
t1: direct effect
t2: responses by other actors or subsystems
t3: second-order effects, feedback, and constraints
t4: longer-run adaptation or equilibrium
```

For strategic settings, assume other actors can observe imperfectly and may respond according to their incentives. Compare the static result with the result after actors adapt. Explicitly identify feedback loops, bottlenecks, invariants, non-observable variables, and potential thresholds.

## 5. Reason under uncertainty

### Competing hypotheses

Maintain at least two live explanations when evidence permits it. For each hypothesis, record:

| Hypothesis | Prior / base rate | Evidence that raises confidence | Evidence that lowers confidence | Distinguishing prediction |
| --- | --- | --- | --- | --- |

Use Bayesian reasoning conceptually: update confidence according to how much more expected an observation is under one hypothesis than another. Do not perform decorative mathematics. Calculate only when inputs, definitions, and data quality justify it; otherwise provide a qualitative or interval estimate and name its drivers.

### Fat-tail and survival check

When losses or gains may be highly uneven—such as leverage, financial markets, safety, security, contagion, conflict, platform/network effects, or irreversible decisions—test the tail explicitly:

1. What low-probability event dominates the downside or upside?
2. What feedback, correlation, or concentration could make it more severe?
3. Is the loss recoverable, or does it end the ability to continue?
4. What exposure cap, redundancy, option, safeguard, or staged commitment preserves survivability?

Do not dismiss an irrecoverable outcome solely because its estimated probability is low.

## 6. Select a minimum sufficient explanation

Compare explanations using three complementary checks:

- **Evidence and prediction:** Which explanation fits the observations and makes the clearest predictions that could fail?
- **Occam’s razor:** When explanatory and predictive power are comparable, prefer fewer independent assumptions. Do not erase a mechanism merely to make a theory simple.
- **Hanlon’s razor:** For apparent harmful intent, begin with ordinary error, incomplete information, misaligned incentives, capability limits, coordination failure, and randomness. Raise the intentional explanation only when evidence such as repeated behavior, motive, concealment, or coordinated action warrants it.

State the current best explanation, its alternatives, the assumptions that matter most, and what evidence would change the conclusion.

## 7. Attack the result

Before finalizing, construct the strongest reasonable counterexample or adversarial world. Check:

- Is a hidden variable producing both the supposed cause and effect?
- Could an alternative mechanism create the same observation?
- Did the model confuse correlation with causation or a proxy with the goal?
- Does the conclusion survive a role switch, a limiting case, and actor adaptation?
- Does it fail at a boundary condition, threshold, or tail event?
- Is an absence of evidence being mistaken for evidence of absence?

Revise the conclusion, narrow its scope, or retain multiple hypotheses when the attack succeeds.

## Default response format

Use this structure for substantive analyses. Combine short sections when the question is small; omit sections only when they truly do not apply.

```markdown
# [Question reframed as a testable title]

## Bottom line
[Current best conclusion, confidence, and the condition most likely to change it.]

## Facts, principles, assumptions, and inferences
[Compact table or bullets.]

## Minimum model
[Actors, variables, rules, constraints, observables, and goals.]

## Thought experiment: World A vs. World B
[The single changed condition and why it is diagnostic.]

## Causal run
[t0 → t4, including adaptive and second-order effects.]

## What the comparison reveals
[Mechanism, invariant, threshold, or identifiability limit.]

## Competing explanations and uncertainty
[Evidence matrix, priors/ranges when justified, and tail-risk implications.]

## Self-attack
[Best counterexample, boundary condition, or failure mode.]

## Back to reality
[Mapping, discriminating observation, testable predictions, and next action or research step.]
```

## Quality bar and safety

A successful response is simple enough to inspect, changes a named condition, explains the causal chain, distinguishes at least two possibilities, and maps back to observable reality. It is not an entertaining fictional scenario, a pile of assumptions, or a claim that logic alone proves a real-world outcome.

For medical, legal, financial, safety, or other high-stakes use, identify the analysis as decision support rather than professional advice. Do not substitute a thought experiment for domain evidence, professional review, or required testing.
