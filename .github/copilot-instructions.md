# GitHub Copilot Instructions — Observability Platform (cortex-sentinel)

## System Context
You are working on **cortex-sentinel** (Observability Platform) in the Cortex Bank system.
Read the central [Cortex Bank README](https://github.com/lizersaizcabeza/cortex-bank-context#cortex-bank) for system architecture and [AGENTS.md](https://github.com/lizersaizcabeza/cortex-bank-context/blob/main/AGENTS.md) for cross-repository agent rules. These remote files are not automatically loaded, so follow the critical local constraints below even when they are unavailable.

## Local Rules (Specific to this repository)
- Consume business events from `banking.events` and telemetry; detect incidents with deterministic, reproducible rules using explicit thresholds and time windows.
- Do not use Spring AI or any LLM for detection.
- Own incident creation, updates, grouping, and closure.
- Filter analysis-result events to prevent feedback loops, and configure a dead-letter path for consumers that cannot process messages after retries.
