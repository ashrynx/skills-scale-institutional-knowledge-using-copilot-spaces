# OctoAcme Project Management Docs

## Project Management Processes

OctoAcme manages cross-functional projects through a structured lifecycle: initiation, planning, execution, release, and retrospective closeout. Initiation establishes the business need, measurable success criteria, stakeholders, timeline, initial risks, and resource requirements in a Project One-pager. Once approved, planning creates a prioritized backlog with acceptance criteria and estimates, identifies dependencies and a Definition of Done, and produces a release timeline and milestone map.

Delivery is coordinated through GitHub Projects and a clearly defined pull-request workflow. Work moves from backlog through ready, in progress, review, QA, and done, with small pull requests, linked issues, acceptance criteria, CI checks, security scans, and required approvals. Teams use daily standups for progress and blockers, weekly delivery or PM/Product alignment sessions, demos at sprint or milestone boundaries, and stakeholder updates. Risks and dependencies are maintained in a shared register and escalated from the team through the PM, Product Lead, and Sponsor as needed.

Project ownership is distributed across named personas: the Project Manager coordinates schedules, risks, dependencies, and communications; the Product Manager defines outcomes, prioritizes the backlog, and measures success; developers implement and test features; and QA validates acceptance. Stakeholders provide requirements and approvals. Clear status templates, a single source of truth, and defined escalation paths keep decisions, progress, and impediments visible across functional and organizational boundaries.

Quality assurance combines automated and manual practices. The team applies unit tests to new logic, integration tests where relevant, security scanning in CI, end-to-end smoke tests for critical release flows, and manual QA when feature acceptance requires it. Before deployment, teams verify that acceptance criteria are met, CI and security checks pass, release notes are drafted, rollback plans exist, and staging smoke tests succeed. Releases are followed by post-deployment verification and stakeholder announcements, while retrospectives capture lessons and turn improvement actions into backlog items with owners, due dates, and success criteria.

## Documentation

- [OctoAcme Project Management Overview](octoacme-project-management-overview.md)
- [OctoAcme Project Initiation Guide](octoacme-project-initiation.md)
- [OctoAcme Project Planning](octoacme-project-planning.md)
- [OctoAcme Execution and Tracking](octoacme-execution-and-tracking.md)
- [OctoAcme Risk Management and Communication](octoacme-risks-and-communication.md)
- [OctoAcme Release and Deployment Guide](octoacme-release-and-deployment.md)
- [OctoAcme Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [OctoAcme Roles and Personas](octoacme-roles-and-personas.md)
