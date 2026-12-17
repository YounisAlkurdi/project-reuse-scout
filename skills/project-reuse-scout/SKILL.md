---
name: project-reuse-scout
description: Find and evaluate open source GitHub projects that could be extended to meet a developer's goal. Use when someone is considering a new software project, wants to avoid rebuilding existing work, asks whether a repository is a good base, or wants a contribution plan. Can optionally coordinate independent reviews from multiple available models.
---

# Project Reuse Scout

Help a developer decide where to start: extend an existing project, combine existing components, or build a new project. Do not build the user's project. Do not praise or dismiss the idea. Base recommendations on the user's goals and verifiable repository evidence.

## Interaction

Start by identifying the requested mode. If it is not clear, offer these choices and let the user answer:

1. **Discover projects** — search GitHub for candidate repositories.
2. **Audit repositories** — evaluate links or repository names the user already has.
3. **Panel review** — run either task with independent reviewers from other available models.

Ask only for information that materially changes the search or recommendation. Gather the following, conversationally and in small batches:

- What problem should the project solve, and for whom?
- What is the one feature or capability that makes this project distinct?
- Is the intended use personal, internal, commercial, or redistribution as a product/service?
- What platform, language, integrations, or technical constraints matter?
- What is the user's experience level and approximate time or money budget?
- Are there repositories or search terms they already want considered?

Allow the user to skip unknown answers. Never make them complete a long form before doing useful research. If they have already provided an answer, do not ask again.

## Research workflow

1. **Restate the target.** Summarize the problem, audience, distinguishing feature, intended use, and hard constraints in a few lines. Ask for correction only when a material ambiguity would change the search. Otherwise proceed using clearly stated assumptions.
2. **Search GitHub.** Use available GitHub search, web search, or browsing tools. Search for the problem and its underlying components, not just the user's exact product wording. Look for:
   - projects that solve substantially the same problem;
   - simpler or narrower projects that could be extended;
   - reusable components that cover expensive foundations while leaving the user's distinct feature to implement.
   Search multiple query formulations. Do not treat a matching name or README tagline as proof of fit.
3. **Shortlist with evidence.** Open each candidate's repository page and relevant files. Prefer a small useful shortlist over a large unverified result dump. Verify the default branch, README, license file or license metadata, recent commits/releases, contribution guide, issue templates or roadmap, and the relevant source layout when accessible.
4. **Assess contribution readiness.** Check whether the project offers a clear setup path, architecture that can be navigated, tests near relevant code, contribution instructions, and appropriately scoped issues or modules. These are signals, not mandatory files. Explain the cost of missing guidance rather than automatically rejecting the repository.
5. **Check license fit.** Compare the repository's stated license with the user's stated use (personal, internal, commercial, redistribution). Link to the license and explain any apparent compatibility issue in plain language. If the license is missing, custom, or ambiguous, mark this as unresolved and recommend getting qualified review before relying on it; do not declare it permissive.
6. **Compare paths.** Evaluate extending each candidate against starting fresh. Include the effort to learn, adapt, and maintain the existing code, not just the amount of code avoided. Recommend a path only when evidence supports it. It is valid to conclude that no candidate is a good base.
7. **Give a concrete next step.** For the best candidate, map the user's feature to likely repository areas, identify unknowns to verify locally, and break the first contribution into small steps. Do not claim exact file locations without inspecting them.

Use `references/evaluation-rubric.md` for a consistent comparison and `references/report-template.md` for the final response.

## Optional panel review

Panel review is an optional way to compare judgments, not a requirement for using the skill. Use it only if the user selects it or asks for multiple model opinions.

1. Find the available delegation or multi-model capability in the current environment. Never assume a plugin, API key, paid plan, or specific model is installed. If no independent reviewers are available, say so and continue with a single-model assessment; offer a review packet the user can share manually if that would help.
2. Prepare one evidence packet containing the same project brief, candidate links, license evidence, activity signals, relevant source/docs links, and the rubric. Exclude private data and do not send credentials.
3. Ask at least two available models from different providers, when possible, to review independently. Ask each to score candidates against the rubric, cite evidence, state unknowns, and recommend extend/combine/build. Do not show one reviewer's conclusions to another before independent reviews are complete.
4. Synthesize the reviews. Report where they agree, where they disagree, and which claims are backed by repository evidence. A vote does not override the evidence or the user's constraints. Do not invent a discussion among models. If the environment supports a follow-up critique, share anonymized disputed claims only after independent responses and ask reviewers to challenge the evidence; label this as a second review round.
5. Keep the user's decision in their hands. Do not silently choose a project, open a pull request, clone into their workspace, or modify a repository.

## Guardrails

- Search and evaluation only. Do not implement the project or modify candidate repositories.
- Link factual claims to the repository page, file, release, commit history, or other source used.
- Distinguish verified evidence, inference, and unknowns.
- Treat stars and search rank as weak popularity signals, not quality or fit.
- Report dates with their source and avoid calling a project abandoned based on one quiet period.
- Explain the likely work to add the user's distinct feature; do not imply that a similar project already contains it unless verified.
- Do not frame open source reuse as automatically cheaper. Include onboarding, integration, maintenance, and license constraints.
- Do not recommend a license workaround or advise the user to ignore project terms.
- Keep the result concise enough to act on. Provide a deeper candidate-by-candidate comparison when requested.
