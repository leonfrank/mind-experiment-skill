# Thought Experiment & Deep Reasoning Skill

An agent-agnostic reasoning skill for building minimal causal models, running controlled thought experiments, comparing alternative worlds, and turning the result into testable real-world predictions.

It incorporates the design from the referenced conversation:

- first-principles separation of facts, principles, assumptions, and inferences;
- Einstein-style simplification, observer isolation, equivalence, and one-variable changes;
- second- and third-order effects in adaptive systems;
- Bayesian-style uncertainty, base rates, fat tails, and survivability;
- reverse reasoning, counterexamples, Occam’s razor, and Hanlon’s razor.

## Skill location

The portable source is [SKILL.md](skills/thought-experiment-deep-reasoning/SKILL.md). It uses only standard `SKILL.md` frontmatter and no model-specific tools, scripts, secrets, or dependencies.

## Install

### OpenClaw

From this repository, install the skill directory into the active workspace:

```bash
openclaw skills install ./skills/thought-experiment-deep-reasoning
```

Or copy `skills/thought-experiment-deep-reasoning/` to `<workspace>/skills/`. Invoke it explicitly with `$mind-exp` (or `/mind-exp` where slash commands are supported).

### Hermes Agent

Copy the skill directory to either a project-local discovery path:

```text
<project-root>/.agents/skills/thought-experiment-deep-reasoning/SKILL.md
```

or a personal skill path:

```text
~/.hermes/skills/reasoning/thought-experiment-deep-reasoning/SKILL.md
```

If the project is untrusted, run `hermes skills trust` from that project before using project-local skills. The frontmatter `name: mind-exp` makes `/mind-exp` the preferred Hermes command. To publish this repository as a Hermes tap, retain the `skills/<skill-name>/SKILL.md` layout.

## Example prompts

- “Use the thought-experiment skill to test whether our AI support agent needs more model capability or better memory and tools.”
- “Why can a company’s revenue rise while its stock stagnates? Compare the most plausible causal worlds and say what data would distinguish them.”
- “Should we centralize approval decisions? Model the immediate effect, employee adaptation, failure modes, and long-run equilibrium.”

## Scope

The skill gives structured decision support. It clearly separates model conclusions from empirical claims and does not replace professional advice or domain-specific evidence in high-stakes decisions.
