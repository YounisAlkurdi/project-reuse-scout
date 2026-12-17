# Repository evaluation rubric

Use this rubric to make comparisons explainable. Scores are directional judgments, not objective measurements. Include evidence and confidence for every score; use **unknown** when evidence is unavailable.

Score each dimension from 0 to 3:

| Dimension | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Problem fit | Does not address the core problem | Shares a component or adjacent use | Solves most of the core problem | Directly solves the core problem |
| Feature extension fit | Feature conflicts with the design | Would need broad changes | Likely fits a bounded area | Clear extension point or similar feature pattern exists |
| License fit | Conflicts with stated use | Missing, custom, or materially unclear | Appears compatible; verify details | Clear license appears compatible with stated use |
| Project health | No credible maintenance evidence | Weak or stale signals | Some recent maintenance or releases | Active maintenance with clear release history |
| Contribution readiness | Hard to set up or navigate | Major guidance gaps | Usable docs/tests with some gaps | Clear setup, modular structure, tests, and contribution path |
| Cost advantage | Likely more costly than starting fresh | Advantage is uncertain or small | Reuse likely saves meaningful work | Reuse clearly avoids substantial foundation work |

Do not sum scores into an automatic winner. License fit and hard technical constraints can disqualify a candidate even when its total is high. Explain tradeoffs in prose and compare against a fresh build.

## Evidence to inspect

- **Problem and scope:** README, docs, screenshots/demos, supported use cases.
- **Feature path:** source tree, architecture docs, extension APIs, related issues or pull requests.
- **License:** repository license file and GitHub license metadata. A missing license does not mean public code is free to reuse.
- **Health:** recent commits, releases, issue responses, security advisories where available. Record observation date; avoid relying on stars alone.
- **Contribution readiness:** setup instructions, `CONTRIBUTING` guide, tests, CI, issue templates, labels, scoped issues, code ownership if present.
- **Cost:** amount of relevant foundation already solved, learning curve, required migrations/integrations, and expected maintenance burden.

## Confidence

- **High:** primary repository files and current metadata were inspected.
- **Medium:** several relevant signals were verified, but source-level fit or current behavior remains unconfirmed.
- **Low:** assessment relies mostly on search snippets or incomplete pages.

Say exactly what could not be verified. Do not fill gaps with plausible-sounding details.
