# Release Checklist — OctoAcme (template)

Purpose: a concrete checklist to ensure release readiness and make release responsibilities explicit.

Before merge
- [ ] Acceptance criteria documented and met for all scoped items (PdM, PM)
- [ ] Code reviews completed and approvals obtained (Developers)
- [ ] Unit & integration tests passing in CI (Developers)
- [ ] Security and dependency scans passed (Developers/DevOps)
- [ ] Documentation updated for breaking changes or new user-visible features (Tech Writer)
- [ ] Release notes draft created (Tech Writer / PdM)

Pre-release (staging)
- [ ] Deploy to staging and run smoke tests (DevOps / QA)
- [ ] Run full automation test suite if available (QA)
- [ ] Run manual QA on critical flows (QA / PdM)
- [ ] Stakeholder review on visible product changes if required (PdM / PM)

Release
- [ ] Backup or snapshot prepared if applicable (DevOps)
- [ ] Deploy using automated pipeline (DevOps)
- [ ] Run post-deploy verifications (smoke tests) (DevOps / QA)
- [ ] Monitor for immediate regressions (first 30–60 minutes) (DevOps / PM)
- [ ] Announce release and publish release notes (PdM / Tech Writer / Customer Success)

Post-release
- [ ] Monitor error/usage dashboards and key metrics (PM / PdM / DevOps)
- [ ] Record customer feedback and support tickets (Customer Success)
- [ ] Triage and prioritize any follow-up fixes or small improvements (PdM / PM)
- [ ] Add retrospective notes on release execution (PM)

How to use
- Add specific names to the checklist for the release (e.g., "QA: @carol").
- Mark items as completed and attach evidence (links to CI run, staging smoke test logs, screenshots).
