# Project Reuse Scout

An installable agent skill that helps developers decide whether to extend an open source project or build from scratch.

It interviews the developer about the goal, audience, differentiating feature, budget, and intended use. It then finds GitHub projects that could serve as a starting point, checks their licenses and contribution readiness, and returns an evidence based comparison with a practical first contribution plan.

## Install

```sh
npx skills add YounisAlkurdi/project-reuse-scout
```

The skill is in `skills/project-reuse-scout/SKILL.md`. After installing, invoke it by its skill name in your coding agent, for example:

```text
$project-reuse-scout Help me find a starting point for a low-cost appointment booking app for local clinics.
```

Exact invocation syntax depends on the agent. The skill also works when the agent is asked to read its `SKILL.md` directly.

## Modes

- **Discover:** interview the developer, search GitHub, shortlist projects, and compare reuse with a fresh build.
- **Audit:** assess one or more repositories the developer already found.
- **Panel review:** ask several available models to independently assess the same evidence, then synthesize agreement and disagreement. This is optional; the skill works with one model and does not assume a paid subscription or a delegation plugin.

## What it checks

- Whether the repository solves the underlying problem and can support the differentiating feature.
- License compatibility for the developer's personal, commercial, or distribution goals.
- Recent activity, releases, issue and contribution guidance, and maintainability signals.
- Code organization and the likely effort to understand and extend the relevant area.
- Whether starting from the repository is plausibly cheaper than building and maintaining a new one.

The report links claims to sources and marks unknowns instead of guessing. A repository is not rejected just because it lacks ideal documentation; the report explains the extra work that creates.

## Repository layout

```text
skills/project-reuse-scout/
  SKILL.md
  references/
    evaluation-rubric.md
    report-template.md
```

## License

MIT. See [LICENSE](LICENSE).
