# OctoAcme — Release & Deployment Checklist

Purpose: A concise checklist to improve release safety and ensure consistent handoffs for releases.

Pre-release
- [ ] All acceptance criteria met and PRs merged
- [ ] Passing CI and security scans
- [ ] Release notes drafted and linked
- [ ] Rollback / mitigation plan documented and tested
- [ ] Smoke tests defined and automated where possible
- [ ] Stakeholders notified of deployment window (if applicable)
- [ ] Backup or snapshot taken (if applicable)

Staging
- [ ] Deploy to staging
- [ ] Run automated and manual smoke tests
- [ ] Validate metrics and logs for regressions
- [ ] Confirm DB migrations (if any) complete and safe

Production
- [ ] Deploy to production following pipeline
- [ ] Run post-deploy verifications and smoke tests
- [ ] Monitor key dashboards and alerts for 30-60 minutes
- [ ] Confirm error rates and latency within expected bounds
- [ ] Announce release to stakeholders and support

Post-release
- [ ] Capture any incidents and create action items
- [ ] Update runbooks and release notes with observed issues
- [ ] Schedule retrospective or review if release issues occurred

Owner: Release Engineer / Release Manager
