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

## QA/Testing

### Role Summary
QA/Testing validates that implemented work meets agreed acceptance criteria and quality standards. The QA/Testing Lead expands this role to define the overall test strategy and release quality evidence.

### Responsibilities
- Define test coverage and acceptance evidence
- Execute functional and regression tests
- Triage defects and coordinate reproduction and retesting
- Report quality risks and unresolved acceptance gaps
- Participate in release readiness and post-release verification

### Goals
- Prevent defects from reaching production
- Provide clear, repeatable evidence for acceptance decisions
- Improve testability and defect detection across the delivery lifecycle

### Typical Communication
- Test plans and quality summaries
- Defect triage and regression updates
- Go/no-go readiness input

### Interactions
- **Developers:** QA/Testing works with Developers on testability, reproducible defect reports, fixes, and regression coverage.
- **Product Managers:** QA/Testing validates that acceptance criteria are measurable and that product behavior meets agreed outcomes.
- **Project Managers:** QA/Testing raises quality risks and schedule impacts for tracking and escalation.
- **Stakeholders:** QA/Testing provides transparent acceptance and quality evidence without substituting stakeholder approval.

### Decision and Escalation Boundaries
The QA/Testing Lead recommends release quality gates and escalates unresolved critical defects, but Product and Project leadership retain scope and delivery trade-off decisions.

---

## Stakeholders

### Role Summary
Stakeholders provide domain knowledge, approvals, constraints, and feedback. Depending on the project, they may include sponsors, users, support teams, and representatives from dependent organizations.

### Responsibilities
- Provide business and domain context
- Review proposals, readiness plans, and release impacts
- Approve decisions within their assigned authority
- Share feedback and adoption needs

### Goals
- Ensure delivered work is aligned with organizational needs
- Identify risks and dependencies early
- Support adoption and effective change

### Typical Communication
- Milestone reviews and stakeholder updates
- Approval requests and decision records
- Feedback and change-readiness sessions

### Interactions
- **Project Managers:** Stakeholders receive coordinated plans and status, and route decisions or approvals through agreed channels.
- **Product Managers:** Stakeholders contribute needs and priorities, while the Product Manager is accountable for the backlog and outcomes.
- **Developers and QA/Testing:** Stakeholders provide domain context and acceptance insight, especially for business-critical scenarios.

### Decision and Escalation Boundaries
Stakeholders make decisions within their delegated authority. Cross-team impact or unresolved approval risks are recorded by the Project Manager and escalated through the established communication path.

---

## Release Manager

### Role Summary
Release Managers own release readiness and coordinate deployment activities, communications, rollback plans, and post-release verification.

### Responsibilities
- Maintain the release calendar and deployment plan
- Verify merge, test, security, approval, and communication readiness
- Coordinate deployment windows and release communications
- Maintain rollback and mitigation plans
- Track post-deploy verification and known issues

### Goals
- Deliver releases predictably with minimal customer impact
- Ensure clear go/no-go evidence and rollback readiness
- Improve release visibility and handoffs

### Typical Communication
- Release readiness reviews
- Deployment schedules and status updates
- Rollback, incident, and post-release reports

### Interactions
- **Project Managers:** Align schedules, dependencies, and release risks.
- **Developers:** Confirm code, merge, and release-artifact readiness.
- **Product Managers:** Confirm scope, timing, customer messaging, and go/no-go priorities.
- **QA/Testing:** Validate smoke-test evidence and unresolved defects.
- **Stakeholders:** Coordinate release announcements and approval or support needs.

### Decision and Escalation Boundaries
The Release Manager recommends release readiness and can pause or escalate a release when required evidence is missing. Scope and business trade-off decisions remain with Product and Project leadership.

---

## QA/Testing Lead

### Role Summary
The QA/Testing Lead owns the quality strategy and ensures test coverage, acceptance evidence, defect triage, and quality gates are clear across projects.

### Responsibilities
- Define the test strategy and quality gates
- Establish acceptance evidence and coverage expectations
- Coordinate defect triage and release-quality reporting
- Support testability reviews and test automation priorities
- Contribute quality evidence to release decisions

### Goals
- Establish consistent, risk-based quality practices
- Surface defects and quality risks early
- Make acceptance and release decisions evidence-based

### Typical Communication
- Quality strategy and test-plan reviews
- Defect triage summaries
- Release quality and risk updates

### Interactions
- **Developers:** Work together on testability, defect reproduction, fixes, and regression coverage.
- **Product Managers:** Validate and refine measurable acceptance criteria.
- **Project Managers:** Communicate quality risks, dependencies, and schedule impacts.
- **QA/Testing:** Provide leadership and coordination to the broader QA/Testing role.
- **Stakeholders:** Provide quality evidence and highlight decisions that require stakeholder visibility.

### Decision and Escalation Boundaries
The QA/Testing Lead defines test strategy and recommends quality gates. They escalate unresolved critical defects or missing acceptance evidence; release and scope trade-offs require Product and Project leadership approval.

---

## UX/Design Partner

### Role Summary
UX/Design Partners translate customer needs into usable workflows and validate interaction design through research and usability feedback.

### Responsibilities
- Conduct or coordinate discovery and usability research
- Design workflows, prototypes, and interaction patterns
- Maintain accessibility and design guidance
- Communicate usability constraints and trade-offs
- Validate implemented experiences against design intent

### Goals
- Improve usability and accessibility
- Connect customer evidence to product decisions
- Reduce rework caused by unclear interaction requirements

### Typical Communication
- Research findings and design reviews
- Prototypes and interaction specifications
- Accessibility and usability feedback

### Interactions
- **Product Managers:** Align discovery work and design outcomes with customer and business goals.
- **Developers:** Partner on feasibility, implementation patterns, and design validation.
- **Project Managers:** Flag design dependencies, research timing, and review milestones.
- **QA/Testing:** Agree on acceptance behavior and usability or accessibility scenarios.
- **Stakeholders:** Incorporate domain knowledge and relevant user feedback.

### Decision and Escalation Boundaries
UX/Design Partners recommend interaction and accessibility decisions. Significant scope, product-priority, or delivery trade-offs are escalated to the Product Manager and Project Manager.

---

## Technical Lead / Architect

### Role Summary
Technical Leads and Architects provide technical direction, review significant designs, and identify integration, scalability, and cross-team risks.

### Responsibilities
- Set implementation direction and technical standards
- Review substantial technical designs and dependencies
- Identify integration, scalability, maintainability, and reliability risks
- Guide reuse and cross-team technical decisions
- Support estimation and technical trade-off analysis

### Goals
- Create coherent, maintainable technical solutions
- Detect integration risks before implementation
- Improve reuse and consistent engineering practices

### Typical Communication
- Architecture and technical design reviews
- Risk and dependency assessments
- Cross-team implementation planning

### Interactions
- **Developers:** Guide implementation patterns and review significant technical decisions.
- **Project Managers:** Communicate dependencies, estimates, and technical risks.
- **Product Managers:** Explain feasibility, constraints, and alternative approaches.
- **QA/Testing:** Partner on testability, observability, and reliability risks.
- **Stakeholders:** Clarify technical constraints and major cross-team impacts.

### Decision and Escalation Boundaries
Technical Leads recommend architecture and implementation decisions within delegated standards. Cross-team, significant cost, or security-impacting choices are escalated with evidence to the appropriate owners.

---

## Security Lead

### Role Summary
Security Leads establish security expectations, advise on threat mitigation, coordinate reviews, and verify required controls.

### Responsibilities
- Define security requirements and review scope
- Advise on threats, mitigations, and secure design
- Coordinate security reviews and vulnerability response
- Verify required controls and compliance evidence
- Communicate security risks and release gates

### Goals
- Reduce security and compliance risk
- Embed security practices into delivery
- Maintain clear evidence for required controls

### Typical Communication
- Threat models and security reviews
- Control and compliance findings
- Security risk and incident updates

### Interactions
- **Developers and Technical Leads:** Review designs and implementation, and advise on secure remediation.
- **QA/Testing:** Collaborate on security validation and regression scenarios.
- **Project Managers:** Record and escalate security risks and release blockers.
- **Release Managers:** Include required security gates in release readiness.
- **Stakeholders:** Communicate high-impact risk and required approvals.

### Decision and Escalation Boundaries
The Security Lead approves or rejects work only against delegated security requirements and may block release when mandatory controls fail. Other scope and schedule decisions remain with Product and Project leadership.

---

## Stakeholder Liaison / Change Manager

### Role Summary
Stakeholder Liaisons and Change Managers coordinate stakeholder analysis, communication, approvals, readiness activities, and adoption feedback.

### Responsibilities
- Identify affected stakeholders and change impacts
- Maintain communication and engagement plans
- Coordinate approvals and readiness activities
- Prepare enablement or support content with delivery teams
- Collect adoption feedback and unresolved concerns

### Goals
- Make stakeholder decisions and communication timely
- Improve adoption readiness and feedback loops
- Reduce surprises from cross-organizational change

### Typical Communication
- Stakeholder and change-impact plans
- Approval and readiness updates
- Adoption feedback summaries

### Interactions
- **Project Managers:** Partner on communication plans, decisions, risks, and status.
- **Product Managers:** Align stakeholder needs and change impacts with product outcomes.
- **Developers and QA/Testing:** Coordinate enablement details and validate readiness for known changes.
- **Stakeholders:** Facilitate consultation, approval, and feedback.

### Decision and Escalation Boundaries
The Liaison recommends communication and change readiness actions but does not replace delegated approvers. Missing approvals or high-impact adoption risks are escalated to the Project Manager and Sponsor or affected stakeholder authority.

---

## Data/Analytics Partner

### Role Summary
Data and Analytics Partners define measurement plans, instrumentation, dashboards, and experiment analysis for project outcomes.

### Responsibilities
- Translate success criteria into measurable metrics
- Define instrumentation and data-quality requirements
- Create or maintain reporting and dashboards
- Analyze experiments and launch results
- Communicate data limitations and interpretation risks

### Goals
- Make outcomes measurable and observable
- Improve decisions with valid, timely evidence
- Detect measurement gaps and instrumentation defects

### Typical Communication
- Measurement plans and metric definitions
- Dashboards and experiment reports
- Data-quality findings and analysis summaries

### Interactions
- **Product Managers:** Define outcomes, success metrics, and experiment priorities.
- **Developers:** Specify telemetry and instrumentation requirements.
- **QA/Testing:** Validate metric calculations and data quality.
- **Project Managers:** Provide evidence for progress, risk, and stakeholder reporting.
- **Stakeholders:** Explain results, limitations, and implications for decisions.

### Decision and Escalation Boundaries
Data Partners own analytical methods within agreed standards and escalate unclear definitions or unreliable data. Decisions to change scope or priorities remain with Product leadership.

---

## Customer/Support Champion

### Role Summary
Customer and Support Champions represent customer needs, share recurring support themes, and prepare support teams for releases.

### Responsibilities
- Surface recurring customer issues and customer impact
- Represent support and customer perspectives in planning
- Prepare support documentation and readiness activities
- Feed validated insights into backlog prioritization
- Track known issues and support trends after release

### Goals
- Improve customer outcomes and support readiness
- Bring recurring issues to the right decision owners
- Reduce resolution time and release surprises

### Typical Communication
- Customer-impact summaries and support trend reports
- Known-issue and release-readiness updates
- Escalation summaries for critical customer concerns

### Interactions
- **Product Managers:** Share customer evidence and participate in prioritization discussions.
- **Developers:** Provide issue context and validate resolutions.
- **QA/Testing:** Help define customer-impact scenarios and validate fixes.
- **Project Managers:** Coordinate impact assessment, communications, and escalations.
- **Stakeholders:** Represent affected users and communicate support readiness.

### Decision and Escalation Boundaries
The Champion recommends priority and readiness actions but does not independently reprioritize backlog or approve releases. Critical customer impact is escalated through the Project Manager and Product Manager to Sponsor or incident leadership as applicable.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

