# SRE Burn-Rate Monitor — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The local program evaluates request-based availability across the most recent 60 contiguous one-minute buckets.

## Security boundaries

A short and long burn-rate window determine a candidate alert for the reference objective.

No live telemetry, production uptime, operational pager, or measured reliability claims.

## Verification and failure behavior

Tests cover incomplete windows, empty traffic, healthy and high-burn cases.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add trusted telemetry ingestion, long-window rules, latency SLIs, alert ownership and incident exercises.
