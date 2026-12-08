---
id: practices.devex-delivery.rule.baseline
version: 0.1.0
owner: practices-devex-delivery
scope: practices/devex-delivery
type: rule
title: Developer experience et delivery — standards
description: Developer experience et delivery — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.devex-delivery.knowledge.practice
evaluations:
- practices.devex-delivery.evaluation.review-case
---

# Developer experience et delivery — standards

Ne pas désactiver contrôles CI ; changements progressifs, rollback ou roll-forward ; migrations compatibles et observables.
