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

Save the report to the requested path or to `technology-comparison.md` in the working directory. Write for the intended reader in the requested language, defaulting to the user's language.

### Draft and edit in the report language

- **Persian:** Draft with [Persian Writing](https://github.com/ali2000hos/persian-writing), then edit with [Persian Humanizer](https://github.com/mohamadreza-rezaei/persian-humanizer). Use natural technical Persian, consistent terms, and Persian orthography. Keep identifiers, commands, and links intact. Check mixed Persian and Latin text in Markdown.
- **English:** Draft in plain technical English, then edit with [Humanizer](https://github.com/blader/humanizer).
- **Both:** Apply the prose guidance from [Anti-Slop](https://github.com/miqdadbadjuber/anti-slop) to remove filler, stock phrasing, and unsupported adjectives. Apply [I Have ADHD](https://github.com/ayghri/i-have-adhd) to make the answer easy to find, keep paragraphs short, and number actions that must happen in order. Apply these passes to this report. Use available installed skills first, then the linked sources. If a guide is unavailable, apply the corresponding editorial checks and disclose the fallback.
- Preserve the meaning, evidence, numbers, uncertainty, citations, and technical distinctions during each edit.

### Organize around the reader's decision

1. **Open with the decision.** In a short introduction, name the problem, explain why a decision is needed now, and give the recommendation and its main reason. Explain any condition that could immediately qualify the recommendation. Define unfamiliar terms when they first matter.
2. **Introduce the options in this use case.** Include the current setup. Use the same lens for each option: where it fits, how a representative request or workflow would operate, and its main benefit and limitation. A shared example or compact diagram can replace repeated descriptions.
3. **Compare the differences that could change the choice.** Explain why each criterion matters to this reader. Use a short matrix for parallel facts and prose for tradeoffs that need explanation. Distinguish unmet requirements, unverified capabilities, and preferences. Score options only when the scale, weights, and evidence are defensible. Include performance when it affects the choice. Label measurements, estimates, and proposed thresholds.
4. **Close with the decision in practice.** State what to adopt, who owns the next step, how to verify it, and what evidence would change the recommendation. Put implementation inventories, version history, detailed methods, and secondary evidence in linked sections or an appendix of the same file. Keep decisive evidence near the claim and preserve meaningful caveats in the main text.

### Review before delivery

- Read the opening and headings as a one-minute skim. Can the reader find the choice, why it fits, what changes, what remains uncertain, and what to do next?
- Read the body as a technical reviewer. Check like-for-like coverage, sources, version and edition caveats, and the distinction between observed behavior and future validation. Check that the recommendation follows from the criteria.
- Delete repeated explanations and break up dense paragraphs or table cells. Keep each paragraph focused on one idea. Check Markdown links and rendering. Return the file path and a short decision summary.
