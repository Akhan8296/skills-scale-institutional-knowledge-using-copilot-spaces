# OctoAcme Project Management Documentation

Welcome to OctoAcme's centralized project management knowledge base. This folder contains comprehensive guidance for running projects across all phases—from initial concept to retrospective and continuous improvement.

## Quick Navigation

### By Project Phase
- **[Project Initiation](octoacme-project-initiation.md)** – Validate ideas, define success criteria, align stakeholders
- **[Project Planning](octoacme-project-planning.md)** – Break work into deliverables, estimate scope, create release plans
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** – Manage day-to-day delivery, track progress, escalate blockers
- **[Release & Deployment](octoacme-release-and-deployment.md)** – Deploy to production safely, manage rollbacks
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** – Capture learnings, drive improvements

### Supporting Resources
- **[Project Management Overview](octoacme-project-management-overview.md)** – High-level framework, roles, principles, and lifecycle
- **[Risk Management & Communication](octoacme-risks-and-communication.md)** – Identify, track, and communicate risks and dependencies
- **[Roles & Personas](octoacme-roles-and-personas.md)** – Detailed role definitions and responsibilities

## OctoAcme Project Management Overview

OctoAcme operates on a structured yet iterative project lifecycle that prioritizes customer value, clear ownership, and data-informed decision-making. The organization applies five key phases to all cross-functional projects: **Initiation**, **Planning**, **Execution**, **Release**, and **Closure & Retrospective**. Each project is led by a **Project Manager (PM)** who coordinates delivery and manages risks, working closely with a **Product Manager (PdM)** who defines outcomes and measures success. This dual-leadership model ensures both operational efficiency and strategic alignment.

### Execution & Workflows

OctoAcme's execution model centers on a **daily standup rhythm** (15-minute standups, weekly delivery syncs, and sprint/milestone demos) paired with **GitHub Projects-based workflows** that organize work through columns: Backlog, Ready, In Progress, In Review, QA, and Done. Pull requests are kept small (≤400 lines when possible), require at least one approval, and must include issue links and acceptance criteria. Quality is enforced through mandatory unit tests, integration tests, end-to-end smoke tests, and security scanning in CI before any code is merged. The organization also maintains a structured **Risk Register** that captures identified risks with impact/likelihood assessments, owners, and mitigation plans—reviewed continuously at weekly syncs.

### Communication & Continuous Improvement

Communication is formal yet frequent—weekly PM/PdM syncs, twice-weekly standups for delivery teams, and monthly stakeholder updates ensure everyone has a single source of truth. Before any release, OctoAcme requires a pre-release checklist covering acceptance criteria validation, CI/security scanning, smoke tests, release notes, and rollback planning. After each sprint, release, or incident, the team conducts retrospectives to capture learnings and convert them into actionable improvements tracked in the backlog. This continuous improvement culture ensures that OctoAcme evolves its practices based on real team experience.

## OctoAcme Project Management Principles

OctoAcme delivers value through five core principles:

1. **Customer-First**: Prioritize customer value and usability in every decision
2. **Iterative Delivery**: Ship small, testable increments and gather feedback early
3. **Clear Ownership**: Every project has named owners with explicit responsibilities
4. **Data-Informed**: Measure impact and iterate based on evidence
5. **Psychological Safety**: Encourage feedback, learning, and continuous improvement

## Key Roles

- **Product Manager (PdM)**: Defines outcomes, prioritizes work, measures success
- **Project Manager (PM)**: Coordinates delivery, manages schedules and risks
- **Developers**: Implement solutions, collaborate on design and quality
- **QA/Testing**: Ensure quality and acceptance criteria are met

## Core Artifacts

- Project Charter / One-pager
- Roadmap and Release Plan
- Sprint/Iteration Backlog
- Risk Register
- Retrospective notes and action items

## How to Use These Docs

**For New Projects**: Start with [Project Initiation](octoacme-project-initiation.md), then progress through Planning, Execution, and Release phases.

**For Ongoing Projects**: Reference [Execution & Tracking](octoacme-execution-and-tracking.md) and [Risk Management & Communication](octoacme-risks-and-communication.md) during day-to-day work.

**For Role-Specific Guidance**: Consult [Roles & Personas](octoacme-roles-and-personas.md) for responsibilities and communication patterns.

**For Process Questions**: Use the table of contents above to find the relevant phase or topic.
