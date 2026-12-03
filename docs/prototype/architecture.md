# Prototype v0.1 — implementation architecture

Date: 2026-12-03 | Status: implemented browser-only demonstration

## Decision
Use a dependency-free HTML, CSS and JavaScript document at prototype/index.html instead of the earlier proposed React/Vite stack for this initial delivery. This removes setup friction and allows teammates to open the downloaded file directly. A framework migration remains an option after the prototype is reviewed; no production stack has been chosen.

## Components
- Entry: role selection, fictional profile form, date order check, sample profiles.
- Application shell: responsive navigation, personalized greeting, role-specific pages.
- Intern: overview, mentor, assignments, learning path, knowledge hub, feedback and progress.
- Manager: overview, intern profile, assignments, company knowledge, reviews, progress and settings.
- Mentor: active assignment context, checklist, scripted chat, illustrative document references and work submission.
- Shared demo state: profiles, task IDs and statuses, knowledge entries, chat messages, review comments and checklist progress. State resides in memory and resets on reload.

## Data flow
Manager creates assignment and fictional guidance -> intern sees department-matching tasks and guidance -> intern interacts with scripted mentor and submits work -> manager approves or requests revision -> intern sees feedback and updated progress. No data is sent to a backend. Entered company, department and internship dates are self-reported fields, not verified credentials. Dates are collected and validated but do not control access; department filtering is illustrative, not a security boundary. The manager view is intentionally a shared single-company demonstration.

## Styling and layout
Midnight navy #14243A, deep teal #174E50, mint #40D3B5, light gray #F4F7FA. Desktop navigation left, mentor center, task context right. At narrower widths context moves below chat; mobile sidebar navigation scrolls horizontally.

## Production boundary
Real authentication, tenant isolation, permission enforcement, persistence, file ingestion, semantic retrieval, LLM generation, structured evaluations, progressive-assistance control and validated knowledge transfer are not implemented. Chat is a deterministic template using a demo document, not semantic search. Progress shows approved-task counts, not ability scores. A company name is display-only. Do not enter real personal or company data. No API keys are required.

## Next
Review prototype with stakeholders, revise interaction and design, audit existing implementation separately, define backend contracts and security model, and replace simulations with tested services.