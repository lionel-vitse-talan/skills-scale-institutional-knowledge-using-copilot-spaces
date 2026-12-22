# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Executive Sponsor

### Role Summary
Executive Sponsors authorize initiatives, align work with organizational strategy, and resolve high-impact tradeoffs.

### Responsibilities
- Approve the business case and confirm strategic priorities
- Provide funding and remove organization-level barriers
- Resolve escalated decisions that exceed the delivery team's authority
- Hold the team accountable for outcomes and benefits

### Goals
- Ensure projects deliver strategic and measurable business value
- Balance investment, risk, and competing organizational priorities
- Keep executive stakeholders aligned on scope and outcomes

### Typical Communication
- Project gate and decision reviews
- Executive summaries of outcomes, risks, and decisions
- Direct engagement with the Project Manager and Product Manager

### Interactions with Existing Roles
- With the **Project Manager**, reviews major risks, constraints, and decisions that require sponsorship.
- With the **Product Manager**, confirms priority and outcome value.
- With **Stakeholders**, provides direction and resolves cross-organization concerns.

---

## Delivery Lead / Scrum Master

### Role Summary
Delivery Leads remove delivery blockers, facilitate planning and iterative ceremonies, and improve team flow and predictability.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Surface blockers and coordinate their resolution
- Track team flow and improvement actions
- Support healthy, sustainable delivery practices

### Goals
- Improve predictability and reduce avoidable cycle time
- Maintain a collaborative, psychologically safe delivery environment
- Help the team continuously improve its ways of working

### Typical Communication
- Daily team ceremonies and delivery syncs
- Flow and impediment reports
- Retrospective action follow-up

### Interactions with Existing Roles
- With **Developers** and QA roles, facilitates planning and resolves implementation or test impediments.
- With the **Project Manager**, coordinates dependencies, escalations, and schedule risks.
- With the **Product Manager**, confirms backlog readiness and raises scope tradeoffs.

---

## UX / Design Lead

### Role Summary
UX / Design Leads represent customer and usability needs through research, experience strategy, interaction design, and design quality.

### Responsibilities
- Lead or coordinate user research and usability testing
- Translate customer needs into workflows, prototypes, and design standards
- Define interaction and accessibility requirements
- Review implemented experiences for design and usability quality

### Goals
- Improve usability, accessibility, and customer satisfaction
- Keep product decisions grounded in evidence and customer needs
- Deliver coherent experiences across features and touchpoints

### Typical Communication
- Design reviews and research readouts
- Product discovery sessions
- Design specifications, prototypes, and acceptance feedback

### Interactions with Existing Roles
- With the **Product Manager**, collaborates on discovery, priorities, and success measures.
- With **Developers**, validates feasibility and supports implementation of design intent.
- With QA and test roles, contributes usability and accessibility scenarios to acceptance.
- With **Stakeholders**, communicates customer insights and validates proposed experiences.

---

## QA / Test Lead

### Role Summary
QA / Test Leads own the quality strategy and ensure that test planning, quality gates, and release evidence are clear and complete.

### Responsibilities
- Define test scope, strategy, environments, and quality gates
- Coordinate functional, integration, regression, and exploratory testing
- Track defects and verify fixes against acceptance criteria
- Communicate quality risks and release readiness

### Goals
- Prevent defects from reaching production
- Make acceptance and quality expectations observable
- Provide reliable evidence for release decisions

### Typical Communication
- Test plans and defect reviews
- Quality-risk updates in delivery syncs
- Release-readiness sign-off

### Interactions with Existing Roles
- With **Developers**, collaborates on testability, automation, and defect resolution.
- With the **Product Manager**, confirms acceptance criteria and customer-impact scenarios.
- With the **Project Manager**, reports quality risks and schedule implications.
- With **Release and Operations Leads**, validates production and rollback checks.

---

## Release Manager / Operations Lead

### Role Summary
Release Managers and Operations Leads coordinate deployments, operational readiness, monitoring, and rollback.

### Responsibilities
- Plan release windows and deployment sequencing
- Coordinate staging, production verification, and rollback activities
- Ensure monitoring, support, and operational runbooks are ready
- Maintain release communication and status

### Goals
- Release changes safely and reversibly
- Reduce deployment impact and recovery time
- Establish clear operational ownership after release

### Typical Communication
- Release plans and go/no-go reviews
- Deployment status and post-release verification
- Operational handoff and incident coordination

### Interactions with Existing Roles
- With **Developers** and QA / Test Leads, confirms implementation, test, and rollback readiness.
- With the **Project Manager**, coordinates release timing, communications, and dependencies.
- With Security / Compliance Leads, ensures required controls and approvals are met.
- With **Support / Customer Success**, prepares customer-facing communications and support.

---

## Security / Compliance Lead

### Role Summary
Security / Compliance Leads provide security and compliance guidance, assess risk, and support control and incident requirements.

### Responsibilities
- Define security and compliance requirements for relevant work
- Review high-risk designs, changes, and exceptions
- Coordinate security testing, evidence, and remediation
- Support incident and regulatory escalation processes

### Goals
- Reduce security and compliance exposure
- Make required controls clear and measurable
- Enable timely remediation of identified issues

### Typical Communication
- Threat and control reviews
- Compliance evidence and exception records
- Security-risk updates and incident communications

### Interactions with Existing Roles
- With **Developers**, provides guidance and validates secure implementation and remediation.
- With QA / Test Leads, defines security test coverage and verifies results.
- With **Release Managers / Operations Leads**, advises on deployment controls and operational safeguards.
- With the **Project Manager**, raises risk, approval, and escalation needs.

---

## Support / Customer Success Representative

### Role Summary
Support / Customer Success Representatives represent customer operations, contribute real-world feedback, and prepare customers for delivered changes.

### Responsibilities
- Share recurring support issues and customer expectations
- Validate real-world scenarios and readiness concerns
- Prepare support content, training, and customer communications
- Collect adoption and post-release feedback

### Goals
- Improve customer adoption and satisfaction
- Reduce avoidable support demand and operational friction
- Ensure feedback reaches product and delivery decisions

### Typical Communication
- Customer feedback summaries and issue trends
- Release readiness and training sessions
- Post-release adoption and support reports

### Interactions with Existing Roles
- With the **Product Manager**, provides customer evidence for prioritization and outcome measurement.
- With QA / Test Leads, contributes realistic scenarios and acceptance concerns.
- With **Release Managers / Operations Leads**, coordinates enablement and launch communications.
- With the **Project Manager**, raises customer readiness risks and stakeholder communication needs.

---

## Role and Lifecycle Interaction

| Lifecycle activity | Primary accountable role | Key collaborators |
| --- | --- | --- |
| Initiation | Executive Sponsor / Product Manager | Project Manager, Stakeholders |
| Planning | Product Manager / Project Manager | Delivery Lead, Developers, UX / Design, QA / Test Lead |
| Execution | Delivery Lead / Developers | Product Manager, UX / Design, QA / Test Lead |
| Release | Release Manager / Operations Lead | Developers, QA / Test Lead, Security / Compliance, Support / Customer Success |
| Retrospective | Delivery Lead / Project Manager | Full delivery team and relevant stakeholders |

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

