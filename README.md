# SRE Reliability and Incident Monitor

![SRE Burn-Rate Monitor — reference architecture](docs/engineering-architecture.svg)

[Engineering design notes](docs/engineering-notes.md) · [Repository files](https://github.com/yeshpal-devops/sre-observability-platform)

**Portfolio reference lab · standalone repository · sandbox only**

Evaluate request-based availability SLOs using synthetic one-minute request/error buckets. A 60-minute and 5-minute burn-rate pair at a 99.9% objective provides a local demonstration of multi-window alert logic. Unknown/incomplete data never silently passes.

```bash
python -m unittest -v
python slo.py sample-metrics.csv
```

The CLI evaluates exactly the newest 60 contiguous minutes; it reports request/error counts, availability, burn rate and a multi-window alert. Empty traffic is inconclusive. This is a lab, not live monitoring or a measured production SLO. Choose business-approved objectives, service boundaries, latency SLIs, longer windows, severity and escalation rules before deployment. Next: Prometheus recording rules, Grafana dashboard, alert routing, trace correlation and rehearsed incident playbooks.

## Engineering scope

**Problem addressed:** Request-based SLO and error-budget monitoring.

**Technical flow:** Synthetic telemetry → availability SLI → two burn-rate windows → alert decision.

**Verification target:** Verify alerting, contiguous data and inconclusive traffic.

## Repository layout

- `docs/engineering-architecture.svg` — architecture visual.
- `docs/engineering-notes.md` — design, boundaries and verification.
- `sample-metrics.csv`
- `slo.py`
- `test_slo.py`
- `.github/workflows/verify.yml` — validation-only CI, no cloud credentials or deployment.
- `SECURITY.md` — safe use and reporting guidance.

## Reproduce the checks

From the repository root:

```bash
python -m unittest -v
```

The CI workflow is intended to run the same validation on pushes and pull requests. A configured workflow is not evidence of a successful run. See the Actions tab for actual results. These files are portfolio lab material, not a claim of customer delivery, certification, or production experience.
