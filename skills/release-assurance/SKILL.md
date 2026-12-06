---
name: release-assurance
description: Use when an approved project release candidate or risk-sensitive software change needs formal quality, defensive security, or release-readiness review.
---

# ourika release assurance

## Authority and sources

Use the project's approved procedures and current task authorization. If evidence is missing, stale or conflicting, flag the gap and hold dependent actions. Continue independent work where supported. Follow AGENTS.md and platform controls. Selecting this skill grants no additional authority.

## Inputs

Approved scope, candidate version, acceptance criteria, isolated test environment, synthetic data, and relevant data flows.

## Workflow

Reuse existing test evidence and prior verification. Map each relevant requirement to observed results, severity, and retest criteria. Check relevant permissions, secrets handling, dependency risk, data minimisation, and rollback readiness within approved scope. Record failed and unrun checks. Hold the release recommendation when critical issues or required evidence remain unresolved.

## Output and verification

A release recommendation with candidate version, evidence links, blockers, retest and rollback status, and outstanding approvals. Verify any pass claim against observed evidence. A recommendation confers no permission to push, merge, deploy, or act on live systems.
