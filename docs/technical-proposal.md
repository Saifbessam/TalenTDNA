# AI technical proposal — overview

Version 0.1 · 3 December 2026 · Proposed, not implemented

## Scope
Company-specific RAG, task-aware mentorship, rubric-based evaluation, progressive assistance and human-approved knowledge reuse. No automated employment decisions or universal competence score.

## Architecture
Authorized document upload → extraction → cleaning → contextual chunking → company-scoped metadata and embeddings → retrieval → grounded generation with sources. Optional hybrid retrieval and reranking require evaluation. Missing evidence must be acknowledged.

The mentor uses task instructions, rubric, company knowledge and assistance mode. The evaluator validates submissions, checks objective requirements, produces criterion-level evidence and uncertainty, and routes draft findings to a manager. Approved corrections can become versioned, reusable knowledge. Assistance is reduced based on reviewed evidence, not elapsed time alone.

## MVP and validation
Demonstrate one role and one complete workflow: document ingestion, task creation, mentor interaction, submission, evaluation, manager approval and comparable independent task. Test retrieval recall, grounding, rubric alignment, schema validity, authorization and failure cases. No claim of validated 30-day readiness.

## Open decisions
Frameworks, database, model provider, authentication, hosting and exact API schemas remain undecided pending requirements and code audit.

## Risks
Retrieval misses, hallucinations, subjective rubrics, external assistance and privacy risks require source attribution, explicit uncertainty, manager review, access isolation and repeatable tests.
