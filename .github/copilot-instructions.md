# GitHub Copilot Instructions — Observability Platform (cortex-sentinel)

## System Context
You are working on **cortex-sentinel** (Observability Platform) in the Cortex Bank system.
For the complete system architecture, communication matrix, Kafka topics, and global development rules, you MUST read the `AGENTS.md` file located in the central [cortex-bank-context](https://github.com/lizersca/cortex-bank-context) repository. Always apply those global rules in addition to the local ones below.

## Local Rules (Specific to this repository)
- Detection rules must be deterministic and reproducible (use thresholds and time windows).
- Do NOT use Spring AI or any LLM in this service. The detection logic must be 100% rule-based.
- Consume business events from `banking.events` and telemetry to detect incidents.
- Manage the full lifecycle of incidents (creation, updates, grouping, closure).
