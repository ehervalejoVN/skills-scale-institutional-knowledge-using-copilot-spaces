# OctoAcme — Observability & Reliability Checklist

Purpose: Help teams ensure features have basic observability and reliability coverage before release.

Before release
- [ ] Define success metrics and SLIs for the feature
- [ ] Instrument key metrics and traces (request latency, error counts)
- [ ] Add structured logging where useful for debugging
- [ ] Configure alerts for major regressions (error spike, high latency)
- [ ] Add dashboards for feature-level health signals

Operational handoff
- [ ] Document runbooks for common failure modes
- [ ] Ensure on-call understands new alerts and thresholds
- [ ] Define escalation path and incident owner

Post-release
- [ ] Review SLI/SLO behavior and tune alerts to reduce noise
- [ ] Add findings to retrospective if reliability gaps were detected

Owner: SRE / Observability Engineer
