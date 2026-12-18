# Compare Technology

A Codex skill for choosing among technology options with evidence tied to your use case and current stack. It produces a Markdown decision report covering fit, performance, switching costs, and operational impact.

## Install

Clone the repository and copy the `compare-technology` folder into your user-level Codex skills directory.

```sh
git clone https://github.com/mohamadreza-rezaei/compare-technology-skill.git
mkdir -p ~/.agents/skills
cp -R compare-technology-skill/compare-technology ~/.agents/skills/
```

## Use

> $compare-technology Compare PostgreSQL with pgvector and Qdrant for our RAG service. We already operate PostgreSQL. Consider retrieval quality, p95 latency under concurrent load, migration, and on-call overhead. Save the recommendation to docs/vector-search-decision.md.
