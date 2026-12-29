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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure features are delivered to production safely and consistently.

### Responsibilities
- Plan deployment windows and coordinate release activities
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Maintain rollback and mitigation plans
- Communicate release status, risks, and outcomes to stakeholders
- Coordinate post-release verification and follow-up

### Goals
- Reduce deployment risk and release-related downtime
- Provide consistent, observable release processes
- Make rollback decisions quickly and confidently

### Typical Communication
- Release readiness reviews with Project Managers and QA
- Deployment coordination with Developers and Operations
- Stakeholder announcements and post-release summaries

### Interactions with Existing Roles
- With Project Managers: aligns timelines, dependencies, risks, and stakeholder communications.
- With Product Managers: confirms that the release contains the approved scope and supports the intended outcomes.
- With Developers: validates merge and deployment readiness and coordinates fixes or rollbacks.
- With QA/Testing: confirms required validation and smoke tests have passed.
- With Support/Operations: prepares operational handoffs and incident response.

---

## Business Analysts

### Role Summary
Business Analysts translate stakeholder needs into clear, measurable requirements and maintain traceability from project goals to delivered work.

### Responsibilities
- Facilitate discovery sessions and elicit stakeholder needs
- Define and document requirements, scenarios, and constraints
- Support creation of measurable success criteria and acceptance criteria
- Trace requirements to backlog items and test coverage
- Identify process, scope, and stakeholder gaps

### Goals
- Ensure the delivered solution reflects validated business needs
- Improve requirement clarity and traceability
- Reduce rework caused by ambiguity or conflicting stakeholder expectations

### Typical Communication
- Requirements workshops and stakeholder interviews
- Backlog refinement and acceptance-criteria reviews
- Scope and dependency updates with Project Managers

### Interactions with Existing Roles
- With Product Managers: clarifies customer and business needs and supports prioritization and outcome definition.
- With Project Managers: identifies scope changes, stakeholder dependencies, and delivery constraints.
- With Developers: resolves requirement ambiguity and validates feasibility and implementation details.
- With QA/Testing: provides scenarios and traceability to support test planning and acceptance.

---

## QA Leads

### Role Summary
QA Leads define and coordinate quality practices that ensure work meets functional, reliability, and operational expectations.

### Responsibilities
- Develop test strategies and quality gates
- Define unit, integration, end-to-end, and smoke-test coverage
- Coordinate feature acceptance and regression validation
- Track defects, quality risks, and release blockers
- Promote testability and defect-prevention practices

### Goals
- Prevent defects and reduce escaped risk
- Provide clear evidence that acceptance criteria are met
- Improve development, testing, and release feedback loops

### Typical Communication
- Test planning and quality-risk reviews
- Defect triage and acceptance sign-off
- Release readiness discussions

### Interactions with Existing Roles
- With Product Managers: validates that acceptance criteria reflect customer and business outcomes.
- With Project Managers: reports quality risks, test milestones, and release blockers.
- With Developers: reviews testability, reproduces and triages defects, and verifies fixes.
- With Release Managers: confirms required tests and quality gates before deployment.
- With Support/Operations: incorporates production incidents and recurring issues into test priorities.

---

## UX/Design Leads

### Role Summary
UX/Design Leads advocate for customer needs and usability throughout discovery, delivery, and validation.

### Responsibilities
- Facilitate discovery and usability research
- Define workflows, interaction patterns, and accessible experiences
- Maintain design systems and experience standards
- Validate prototypes and production behavior against user needs
- Communicate design decisions and trade-offs

### Goals
- Improve usability, accessibility, and consistency
- Reduce the risk of building a technically complete solution that does not meet user needs
- Create fast feedback loops between research, design, and implementation

### Typical Communication
- Design reviews and usability sessions
- Prototype feedback and acceptance discussions
- Cross-functional critiques with Product and Engineering

### Interactions with Existing Roles
- With Product Managers: turns customer insights and product goals into usable solutions and validates outcomes.
- With Project Managers: identifies design dependencies, review milestones, and decision points.
- With Developers: aligns implementation with interaction, accessibility, and design-system requirements.
- With QA/Testing: defines usability and accessibility acceptance expectations and reviews defects.

---

## Security Leads

### Role Summary
Security Leads ensure security requirements, threat models, controls, and remediation activities are integrated into project delivery.

### Responsibilities
- Define applicable security requirements and guardrails
- Facilitate threat modeling and security risk reviews
- Coordinate security findings, remediation, and verification
- Support secure design and implementation practices
- Escalate material security risks and production incidents through established channels

### Goals
- Reduce security risk across the project lifecycle
- Ensure security checks are repeatable and complete
- Resolve vulnerabilities before they become operational incidents

### Typical Communication
- Threat-model and architecture reviews
- Security-finding triage and remediation follow-up
- Release and incident escalations

### Interactions with Existing Roles
- With Product Managers: balances security obligations and risk with customer and delivery priorities.
- With Project Managers: identifies security milestones, dependencies, and blockers.
- With Developers: reviews secure design and implementation and validates remediation.
- With QA/Testing: aligns security tests and verification activities with acceptance evidence.
- With Release Managers: confirms security gates and mitigations before deployment.

---

## Support and Operations Leads

### Role Summary
Support and Operations Leads prepare teams for production support and bring operational experience and customer feedback into delivery decisions.

### Responsibilities
- Define operational readiness and support requirements
- Prepare runbooks, monitoring, escalation paths, and support documentation
- Coordinate support readiness and production handoff
- Triage customer-impacting issues and communicate status
- Feed production trends and recurring problems back into planning

### Goals
- Improve service reliability and supportability
- Reduce incident detection and recovery time
- Ensure customers and internal support teams are prepared for releases

### Typical Communication
- Operational readiness and release handoff reviews
- Incident and escalation updates
- Recurring issue and customer-feedback reviews

### Interactions with Existing Roles
- With Project Managers: reports operational dependencies, risks, staffing needs, and escalation status.
- With Product Managers: brings customer and production feedback into prioritization and roadmap decisions.
- With Developers: provides reproduction context, production evidence, and follow-through on fixes.
- With QA/Testing: contributes operational scenarios and validates regression coverage.
- With Release Managers: confirms support readiness, monitoring, rollback communication, and incident coordination.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

