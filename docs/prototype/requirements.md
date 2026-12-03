# TalentDNA website prototype requirements

Status: Draft for owner review | 2026-12-03

## Confirmed requirements from owner
- Two role-specific entry experiences: manager and intern.
- Collect name, email and nationality; no real passwords or authentication in prototype.
- Personalized dashboard greeting using entered name; explain the platform and how to use it.
- Sidebar navigation to distinct functional pages.
- Intern's future registration includes internship field and start/end dates; role-specific access and AI context.
- AI workspace: navigation on left, AI conversation in center, task/context panel on right.

## Proposed UX (pending owner review)
- Intern navigation: Overview, AI Mentor, My Tasks, Learning Path, Knowledge Hub, Feedback, My Progress.
- Manager navigation: Overview, Interns, Assignments, Company Knowledge, Reviews, Progress, Settings.
- Right panel: active assignment, deadline, deliverables, relevant sources, rubric, submission action.
- Dashboard explains the learn/apply/improve/demonstrate journey and provides next actions.
- Shared visual identity; responsive layouts; dark navy navigation, light content, teal accents as a provisional design direction.
- Prototype uses fictional profiles, mock AI responses and synthetic documents; no real data or credentials. Nationality optional and excluded from evaluation.

## Production boundary
Real authentication and company membership are future features. Server-enforced tenant, role, assignment and document permissions are required; department and dates alone are not authorization. Filter retrieval by permitted company and role/task scope before generation; internship dates govern active access according to company policy. Do not treat user-entered fields as verified authorization. Retrieval filters may reduce irrelevant context but do not guarantee lower latency or cost.

## Acceptance criteria for initial prototype
Role selection and mock registration personalize the dashboard; navigation opens distinct pages; mentor view presents a three-column layout with task context and demonstrable interactions; manager workspace illustrates task and review workflows; simulated functions are clearly labeled; no real passwords, API keys or personal data are collected. Responsive and keyboard-accessible navigation should be tested.

## Open decisions
Exact visual identity, detailed manager workflows, frontend framework, hosting and demo scenarios remain open. No implementation authorized by this draft alone.
