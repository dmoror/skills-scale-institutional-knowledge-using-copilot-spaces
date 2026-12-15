# OctoAcme Project Management Docs

OctoAcme uses a lightweight, stage-based project lifecycle that begins by validating a business need and establishing a clear outcome. During initiation, the team defines the problem, SMART goal, success metrics, stakeholders, timeline, risks, and resource needs in a project one-pager. Work moves into planning only after success criteria, stakeholder alignment, and team availability support a go-ahead. Planning turns the approved initiative into prioritized backlog items with acceptance criteria, estimates, owners, dependencies, milestones, a release plan, a Definition of Done, and an initial test approach.

Execution follows a transparent, iterative workflow. Teams use GitHub Projects with Backlog, Ready, In Progress, In Review, QA, and Done stages, while developers implement small testable increments and open concise pull requests linked to issues and acceptance criteria. PRs run automated tests and linting in CI, receive team review and at least one approval under team policy, and follow the documented branching conventions. The team tracks velocity and burndown, monitors project success metrics, and updates dashboards and the risk register as work progresses.

Delivery is coordinated through clear personas and regular communication. The Project Manager owns schedules, risks, dependencies, documentation, facilitation, and status reporting; the Product Manager defines outcomes, prioritizes the backlog, and measures customer and business value; developers deliver and test the solution; QA validates quality and acceptance; and stakeholders provide input and approvals. Weekly PM–Product alignment, delivery standups, weekly delivery syncs, sprint demos, monthly stakeholder updates, and ad-hoc escalation keep responsibilities visible and decisions timely.

Quality and release practices protect each deployment and create a learning loop. Work is verified with unit and integration tests, end-to-end smoke tests for critical flows, CI and security scans, and manual QA when needed. Before production, teams confirm acceptance criteria, passing checks, release notes, rollback plans, backups, staging smoke tests, and post-deploy verification. Failures trigger incident and rollback procedures, while retrospectives after sprints, releases, milestones, or incidents capture what went well, what needs improvement, and owned follow-up actions.

## Process documents

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution & Tracking](octoacme-execution-and-tracking.md)
- [Risks & Communication](octoacme-risks-and-communication.md)
- [Release & Deployment](octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](octoacme-roles-and-personas.md)
