---
id: practices.sre-platform.rule.baseline
version: 0.1.0
owner: practices-sre-platform
scope: practices/sre-platform
type: rule
title: SRE et plateforme — standards
description: SRE et plateforme — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.sre-platform.knowledge.practice
evaluations:
- practices.sre-platform.evaluation.review-case
---

# SRE et plateforme — standards

Éviter retries en cascade ; timeouts, backpressure et limites ; alertes actionnables, rollback et runbooks ; ne pas effectuer d’action production non autorisée.
