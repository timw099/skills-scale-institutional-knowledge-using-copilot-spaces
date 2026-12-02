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

## Release Manager

### Role Summary
Release Managers own release readiness and coordinate the activities needed to deliver a release safely and predictably.

### Responsibilities
- Coordinate release calendars and deployment windows
- Verify release readiness and go/no-go evidence
- Manage release communications and stakeholder announcements
- Maintain rollback and post-deployment verification plans

### Goals
- Reduce deployment risk and unexpected downtime
- Make release decisions and status visible
- Improve repeatability and recovery of releases

### Typical Communication
- Release readiness reviews and go/no-go meetings
- Deployment plans and status updates
- Rollback plans and post-release verification reports

### Interactions
- Project Managers align schedules, risks, and dependencies.
- Developers confirm merge, code, and migration readiness.
- QA/Testing provides smoke-test and acceptance evidence.
- Product Managers confirm release scope and timing.
- Stakeholders and support teams receive announcements and known issues.

### Decision and Escalation Boundaries
The Release Manager recommends or executes releases within the approved process but escalates unresolved release risks or critical production impacts through the Project Manager and incident response paths.

---

## QA/Testing Lead

### Role Summary
QA/Testing Leads define and coordinate quality strategy, acceptance evidence, and defect management for a project.

### Responsibilities
- Define test scope, coverage, and quality gates
- Establish acceptance evidence and defect-triage processes
- Coordinate manual and automated validation
- Report quality risks and unresolved defects

### Goals
- Detect defects before they affect users
- Make acceptance and release readiness measurable
- Improve testability and continuous quality

### Typical Communication
- Test planning and quality-risk reviews
- Defect triage and acceptance results
- Release-readiness reports

### Interactions
- Developers resolve defects and improve testability.
- Product Managers refine acceptance criteria and prioritize customer risk.
- Project Managers track quality risks, dependencies, and schedules.
- Security and support teams provide relevant validation and production insights.
- Release Managers use test evidence in go/no-go decisions.

### Decision and Escalation Boundaries
The QA/Testing Lead owns quality recommendations within the agreed process and escalates unresolved blocking defects or unmet acceptance criteria before a release.

---

## UX/Design Partner

### Role Summary
UX/Design Partners turn customer needs into usable workflows and validate the user experience of proposed solutions.

### Responsibilities
- Lead discovery and interaction design
- Create or maintain design patterns and prototypes
- Communicate accessibility and usability requirements
- Validate designs with customers or representative users

### Goals
- Improve usability and accessibility
- Reduce design ambiguity before implementation
- Connect customer evidence to product decisions

### Typical Communication
- Design reviews and usability sessions
- Prototype and research feedback
- Acceptance notes and design specifications

### Interactions
- Product Managers align design activity with outcomes and research.
- Developers collaborate on feasibility and implementation details.
- QA/Testing confirms experience and accessibility acceptance behavior.
- Stakeholders provide domain context and validate priorities.

### Decision and Escalation Boundaries
UX/Design Partners recommend experience decisions and raise unresolved usability, accessibility, or customer-impact risks to the Product Manager and delivery team.

---

## Technical Lead / Architect

### Role Summary
Technical Leads and Architects provide technical direction, guide design decisions, and identify integration, scalability, and maintainability risks.

### Responsibilities
- Provide technical direction and review significant designs
- Identify integration, scalability, and security constraints
- Promote maintainable standards and reusable approaches
- Help the team estimate technical complexity and dependencies

### Goals
- Create coherent and maintainable technical solutions
- Reduce avoidable integration and delivery risk
- Improve architecture and engineering consistency

### Typical Communication
- Design and architecture reviews
- Technical risk and dependency reviews
- Developer implementation guidance

### Interactions
- Developers implement agreed patterns and raise technical trade-offs.
- Project Managers incorporate architecture dependencies and estimates into plans.
- Product Managers evaluate feasibility and priority trade-offs.
- Security and QA roles validate relevant constraints and behaviors.

### Decision and Escalation Boundaries
The Technical Lead recommends architecture and implementation approaches. Decisions that materially affect scope, milestones, cost, or risk should be escalated through the Project Manager and Product Manager.

---

## Security Lead

### Role Summary
Security Leads establish security expectations, advise on threats and mitigations, and verify that required controls are addressed.

### Responsibilities
- Define security requirements and threat-review needs
- Advise on mitigations and secure implementation choices
- Coordinate security reviews and validation
- Track unresolved security risks through release decisions

### Goals
- Reduce security exposure and operational risk
- Embed security considerations into delivery
- Ensure required controls are evidenced before release

### Typical Communication
- Threat modeling and security reviews
- Vulnerability triage and mitigation updates
- Release security-risk reports

### Interactions
- Developers and Technical Leads implement and document controls.
- QA/Testing validates security scenarios and evidence.
- Project Managers record and escalate security risks and dependencies.
- Release Managers include security gates in release readiness.

### Decision and Escalation Boundaries
Security Leads set required controls and may block release according to established security policy. Critical vulnerabilities follow the security incident runbook and are escalated immediately to Security on-call and project leadership.

---

## Stakeholder Liaison / Change Manager

### Role Summary
Stakeholder Liaisons and Change Managers coordinate affected stakeholders, approvals, communication, adoption, and readiness activities.

### Responsibilities
- Identify affected stakeholders and adoption needs
- Coordinate approvals and change-readiness activities
- Maintain communication and feedback plans
- Capture adoption feedback and unresolved concerns

### Goals
- Increase stakeholder alignment and change readiness
- Make decisions and impacts visible
- Reduce adoption friction and surprises

### Typical Communication
- Stakeholder and change-readiness meetings
- Adoption plans and communication updates
- Feedback summaries and decision requests

### Interactions
- Project Managers maintain communication plans and track decisions.
- Product Managers align stakeholder needs with business outcomes.
- Delivery teams prepare enablement and operational readiness.
- Support teams and end users provide adoption and issue feedback.

### Decision and Escalation Boundaries
The liaison coordinates stakeholder input and approval processes but escalates unresolved conflicts or decisions to the Project Manager, Product Manager, and Sponsor path.

---

## Data / Analytics Partner

### Role Summary
Data and Analytics Partners define measurement plans, instrumentation needs, reporting, and the analysis of product outcomes.

### Responsibilities
- Define success metrics and measurement plans
- Specify instrumentation and reporting requirements
- Validate that collected data answers the intended questions
- Analyze experiments and interpret post-release outcomes

### Goals
- Produce trustworthy and actionable evidence
- Improve data-informed prioritization and decisions
- Make outcomes and impact visible

### Typical Communication
- Metrics planning and dashboard reviews
- Experiment and launch analysis
- Data-quality and reporting updates

### Interactions
- Product Managers define outcomes and success metrics.
- Developers instrument features and report trusted events.
- QA/Testing validates data quality and measurement scenarios.
- Project Managers use metrics and insights in progress and stakeholder reporting.

### Decision and Escalation Boundaries
Data Partners define measurement approaches and escalate significant data-quality, instrumentation, or interpretation concerns that could invalidate project decisions.

---

## Customer / Support Champion

### Role Summary
Customer and Support Champions represent customer experience and operational support needs across planning, delivery, and release.

### Responsibilities
- Surface recurring customer issues and operational pain points
- Represent customer impact in prioritization discussions
- Prepare support and operations teams for changes
- Feed support insights and known issues into backlog decisions

### Goals
- Improve customer experience and support readiness
- Ensure customer impact informs prioritization
- Reduce avoidable incidents and support escalations

### Typical Communication
- Customer-feedback and support-readiness reviews
- Known-issue and release-impact updates
- Post-release and incident follow-up

### Interactions
- Product Managers incorporate customer evidence into prioritization.
- Developers and QA/Testing investigate, fix, and validate reported issues.
- Project Managers coordinate impact, communication, and escalation plans.
- Release Managers and Stakeholder Liaisons include support and customer communications in release readiness.

### Decision and Escalation Boundaries
The Customer/Support Champion recommends priority and readiness actions based on customer impact and escalates critical service concerns through the established incident or team-level escalation paths.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
