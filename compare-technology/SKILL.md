---
name: compare-technology
description: Research and compare technology options such as tools, libraries, frameworks, GitHub projects, agents, services, and infrastructure for a specific use case. Use when choosing between candidates, assessing a replacement or addition to an existing stack, or documenting an evidence-backed technical recommendation in Markdown.
---

# Compare technology

Produce a Markdown decision report for the user's use case. Recommend an option, a combination, keeping the current approach, or deferring adoption pending specific evidence.

## Frame the decision

- Capture candidates, use case, current stack, workload, constraints, success metrics, and the decision the reader needs to make. Use available context. State assumptions and ask only when missing information would materially reverse the decision or prevent a fair test.
- Include the current approach as the baseline when known. Classify candidates by the jobs they do. Identify substitutes, partial overlaps, and complements before comparing them. Compare equivalent configurations or full solution bundles where a single component does not cover the same job.
- Separate hard requirements from preferences. Establish the priorities and any meaningful improvement threshold before evaluating results. Use explicit criteria tied to the use case, such as a latency SLO or the engineering time a migration must recover.

## Research each candidate

- Read primary material for the relevant version, edition, and deployment mode. Start with official documentation, release notes, pricing and licensing terms, source code, and security advisories. Record the date, version, and direct links for decision-critical findings. Use independent evidence to cross-check material vendor claims where available.
- Establish how each candidate fits into the real workflow, including prerequisites, integration points, feature coverage, and gaps. Separate general strengths and weaknesses from effects on this particular workload and team.
- Compare adoption and ownership costs over the same time horizon. Consider migration, onboarding, staffing, CI/CD, infrastructure, upgrades, security patching, observability, incident response, and rollback. Include dependencies, data portability, vendor lock-in, support, and recurring charges where relevant. Identify who would own the additional work.
- Distinguish observed results, external measurements, vendor claims, estimates, and unknowns. Keep unsupported claims out of the rationale. For conflicting sources, check versions, test conditions, and scope before drawing a conclusion.

## Compare under realistic conditions

- Apply the same decision criteria to each viable option and the baseline. Record failed or unverified hard requirements separately. Mark criteria that do not apply and explain consequential evidence gaps.
- When performance or load could affect the decision, read [the benchmark protocol](references/benchmarking.md). Run a comparable test when the environment, access, and authorization permit it. Otherwise report comparable published evidence and give a reproducible test plan for gaps that affect the outcome.
- Explain the tradeoffs using measurable workload or team effects. When performance is effectively tied, decide using integration, ownership, risk, or another relevant difference. Favor the existing stack when viable unless the documented gains justify added complexity and switching costs. Show which assumptions or thresholds would change the recommendation.

## Write the report

Save the report to the requested path or use a new Markdown file named `technology-comparison.md` in the working directory. Use the user's language. Include:

1. **Recommendation** with the chosen option, scope, confidence, and the evidence and tradeoffs that drove the decision. Make a conditional recommendation when decisive evidence is missing.
2. **Decision context** with the baseline, candidate relationships, hard requirements, and comparison criteria.
3. **Comparison matrix** with comparable findings for every option and evidence links. Include a short candidate profile where the matrix cannot capture the integration or operational implications.
4. **Performance and load** when relevant, with measurements or the proposed test, version and conditions, thresholds, and limitations.
5. **Adoption and alternatives** with the cost and side effects of the recommendation, why each feasible alternative lost or where it fits, and the next validation or migration step where applicable.

Before delivery, check that each decisive claim has a direct source or reproducible measurement, unknowns are visible, and the recommendation follows from the criteria. Return the file path and a short decision summary.
