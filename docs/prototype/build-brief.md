# Prototype v0.1 — Build specification

Date: 2026-12-03
Status: prototype v0.1 implemented and browser-tested; hosted deployment not verified.

## Experience
Responsive English SaaS prototype for TalentDNA. Mock intern and manager registration with name, email, optional nationality, company, department and internship dates. Personalized role dashboards explaining the platform.

Intern navigation: Overview, AI Mentor, My Tasks, Learning Path, Knowledge Hub, Feedback, My Progress. Mentor workspace: left navigation, central simulated conversation, right task context, deliverables, sources and rubric.

Manager navigation: Overview, Interns, Assignments, Company Knowledge, Reviews, Progress. Demonstrate task creation, submission and approval using fictional data.

## Design and implementation
Midnight navy #14243A, deep teal #174E50, mint #40D3B5, soft white #F5F7FA. Prefer React, TypeScript and Vite; final implementation stack pending verification. Accessible, responsive, reusable components.

## Boundaries
No real authentication, external AI calls, API keys, or personal-data collection. Clearly label simulations. Production authorization and RAG integration are subsequent work.

## Delivery workflow
The direct implementation supersedes the external-builder route. See [implementation architecture](architecture.md) and [browser test record](testing.md). The prototype uses standalone HTML, CSS and JavaScript for this first demonstration; React, TypeScript and Vite remain possible future choices. A public hosted URL is not configured or verified.
