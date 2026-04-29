# Role Responsibility Matrix (RACI) — OctoAcme

Purpose: provide a simple, reusable RACI-style matrix to clarify who is Responsible, Accountable, Consulted and Informed for common project activities. Add a filled matrix to each project one-pager or project README to reduce ambiguity.

## How to use
- Responsible (R): person(s) who do the work or drive the activity.
- Accountable (A): single person who signs off and owns the outcome.
- Consulted (C): people who provide input (two-way communication).
- Informed (I): people who are kept up-to-date (one-way communication).

## Template (example)

Activity | PM | PdM | Dev | QA Lead | UX | DevOps | Tech Writer | Customer Success
---|---:|---:|---:|---:|---:|---:|---:|---:
Project Kickoff | A | C | I | I | C | I | I | I
Requirements / Acceptance Criteria | C | A | C | C | C | I | C | I
Design / UX | I | C | I | I | A / R | I | I | I
Development / Implementation | I | I | A / R | C | C | I | I | I
Test & Validation | I | I | C | A / R | C | I | I | I
CI/CD / Release Ops | I | I | I | C | I | A / R | I | I
Documentation & Release Notes | I | I | I | I | I | I | A / R | C
Post-release Customer Follow-up | I | C | I | I | I | I | I | A / R

## Recommended action
- Copy this matrix into the project one-pager and update names for the current team.
- Use the matrix during planning to identify gaps in coverage and owners.
