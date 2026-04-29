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

## QA / Testing (existing entry kept for clarity)

### Role Summary
QA / Testing roles validate quality against acceptance criteria and ensure that releases meet the agreed levels of stability.

### Responsibilities
- Define and execute test plans
- Coordinate automation and manual testing
- Track defects and verify fixes
- Sign-off on release readiness as defined by acceptance criteria

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## Additional Personas (PROPOSED ADDITIONS)

These personas are commonly involved in cross-functional delivery but are sometimes not explicitly documented. Adding them clarifies ownership and improves handoffs.

---

## UX Designer

**Role Summary:** Drives user-centric design for workflows, features, and visuals. Ensures product decisions reflect user needs and usability best practices.

**Responsibilities**
- Create wireframes, interaction flows, and visual designs for features
- Conduct usability testing and synthesize user feedback
- Produce design annotations and acceptance criteria for UI behavior
- Maintain and evangelize product design system / style guide

**Interactions**
- Works closely with Product Managers to translate user needs into designs
- Collaborates with Developers to clarify components and implementation constraints
- Partners with QA to define UI acceptance criteria and regression checkpoints

---

## Technical Writer

**Role Summary:** Produces and maintains clear, user-friendly documentation for internal and external audiences (end-users, support, engineers).

**Responsibilities**
- Create and update user guides, API documentation, and process docs
- Keep release notes and runbooks up to date with each release
- Ensure documentation is accessible and linked from product artifacts

**Interactions**
- Works with Product and Engineering to extract technical details and workflows
- Reviews deliverables with QA and Customer Success for accuracy and clarity
- Contributes to onboarding materials and playbooks

---

## QA Lead

**Role Summary:** Oversees QA strategy, test coverage, and release readiness across a project or team.

**Responsibilities**
- Define test strategy and acceptance criteria with Product and PM
- Coordinate manual and automated testing efforts and environments
- Lead defect triage and closure processes
- Maintain test coverage metrics and quality dashboards

**Interactions**
- Partners with Developers and DevOps/Platform to maintain test environments and CI pipelines
- Reports readiness and risk to the PM for release decisions
- Works with Product to ensure non-functional requirements are tested

---

## DevOps / Platform Engineer

**Role Summary:** Owns CI/CD pipelines, environment reliability, and operational readiness for services and releases.

**Responsibilities**
- Maintain and improve build, test, and deployment pipelines
- Manage staging/production environments and monitoring/alerting
- Support incident response and post-incident analysis
- Automate repeatable operational tasks and release processes

**Interactions**
- Works with Developers to debug CI failures and improve deployment scripts
- Coordinates with QA Lead on test environments and database snapshots
- Advises PMs on operational risk for release planning

---

## Customer Success Manager

**Role Summary:** Ensures customers derive value from releases, collects post-release feedback, and helps prioritize follow-up work.

**Responsibilities**
- Monitor adoption, usage metrics, and customer feedback after release
- Communicate recurring issues or feature requests back to Product and PM
- Support customer communications and coordinate escalations to engineering

**Interactions**
- Shares insights with Product to inform roadmap trade-offs
- Alerts Project Managers and QA about production issues affecting users
- Helps with release communications and helps define success metrics

---

## Notes on adoption
- When adding these personas into projects, define who on the team will be the person representing the persona (e.g., "UX Designer: @alice").
- Add persona responsibilities to the project one-pager and the project README to make expectations visible.
- Use the Role Responsibility Matrix (docs/role-responsibility-matrix.md) to clarify R/A/C/I for key activities.
