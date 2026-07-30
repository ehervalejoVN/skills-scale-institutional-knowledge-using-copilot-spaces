# OctoAcme — Roles and Personas (Expanded)

This file expands the existing personas with additional cross-functional roles that influence project delivery, reliability, security, and customer outcomes.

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

## Expanded Personas

The following personas are commonly required for safe, reliable delivery but are not always listed in core project documentation. Adding these roles clarifies ownership for non-feature work (releases, reliability, security, analytics, accessibility) and improves cross-functional handoffs.

- Release Engineer / Release Manager
  - Responsibilities: Own release pipelines, deploy strategy, rollback plans, and release checklists. Coordinate staging/production verifications and post-deploy smoke tests.
  - Interaction: Works closely with PM, Developers, QA, and DevOps; escalates deployment risks to the Product Lead and Sponsor as needed.

- DevOps / Platform Engineer
  - Responsibilities: Maintain CI/CD, infrastructure-as-code, environment stability, and deployment automation.
  - Interaction: Supports Developers and Release Engineer; advises PM on technical constraints and timelines.

- Site Reliability / Observability Engineer (SRE)
  - Responsibilities: Define SLIs/SLOs, set up monitoring and alerting, own incident postmortems and operational runbooks.
  - Interaction: Partners with Developers and QA on reliability requirements; informs Product Lead and PM of operational risks.

- Security Lead / Security Champion
  - Responsibilities: Conduct threat assessments, ensure security scans are run, review changes for security impact, and own security-related mitigation tasks.
  - Interaction: Collaborates with Developers and PM on release gating for security items; escalates critical issues to Security on-call and Product Lead.

- Data Analyst / Measurement Lead
  - Responsibilities: Define and instrument success metrics, validate analytic signals, and provide reporting for experiments and releases.
  - Interaction: Works with Product Manager to set KPIs and with Developers to instrument telemetry; informs retrospectives and product decisions.

- UX / Design Lead (or Researcher)
  - Responsibilities: Own user experience validation, research, accessibility checks, and design handoffs.
  - Interaction: Partners with Product Manager on acceptance criteria; provides design assets and research findings to Developers and QA.

- Accessibility Specialist
  - Responsibilities: Review features for accessibility compliance and recommend fixes or acceptance criteria.
  - Interaction: Works with UX, QA, and Developers; flags issues to PM and Product Lead if accessibility risks affect release.

- QA Lead / Test Owner
  - Responsibilities: Define test strategy, coordinate manual QA when needed, and own acceptance test coverage and release sign-off for quality.
  - Interaction: Works with Developers and PM for acceptance criteria and with Release Engineer for release readiness.

- Compliance / Privacy Officer
  - Responsibilities: Ensure regulatory requirements are considered, review data handling, and own documentation for audits.
  - Interaction: Engages during planning and release; escalates blockers to PM and Sponsor.

- Customer Success / Support Liaison
  - Responsibilities: Provide customer impact insights, help draft communications, and own support runbooks and post-release monitoring of customer issues.
  - Interaction: Works with PMs and Product Lead to prioritize fixes and craft stakeholder communications.

### Suggested placement
Add an "Expanded Personas" section to docs/octoacme-roles-and-personas.md (this file) and cross-link to role-specific checklists in docs/ for release, observability, security, and measurement.
