# TalentDNA

**Hire for potential. Develop for performance.**

![Status](https://img.shields.io/badge/status-prototype%20v0.1-teal) ![Documentation](https://img.shields.io/badge/documentation-first-0d9488)

TalentDNA is a proposed AI-powered internship accelerator combining company-specific knowledge retrieval, contextual mentorship, evidence-based task evaluation and human review.

## Try the prototype

Open [prototype/index.html](prototype/index.html) on GitHub, download the raw file and double-click it in a browser. No packages, API key or account required. See the [demo guide](prototype/README.md), [architecture](docs/prototype/architecture.md) and [test record](docs/prototype/testing.md).

## Proposed workflow

```mermaid
flowchart LR
 A[Company knowledge] --> B[RAG]
 B --> C[AI mentor]
 C --> D[Task submission]
 D --> E[Evaluation]
 E --> F[Manager review]
 F --> G[Approved lessons]
 G --> B
```

## Roadmap

- [x] Technical proposal drafted
- [x] Interactive website prototype v0.1
- [ ] Stakeholder review and hosted preview
- [ ] Technical audit and architecture
- [ ] Implementation and testing

## Engineering principles

Documentation first. Record architecture decisions, maintain API contracts, test features, and protect credentials and company data. All capabilities are proposed until implemented and validated.
