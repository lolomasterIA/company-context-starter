---
id: practices.frontend.rule.baseline
version: 0.1.0
owner: practices-frontend
scope: practices/frontend
type: rule
title: Développement frontend — standards
description: Développement frontend — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.frontend.knowledge.practice
evaluations:
- practices.frontend.evaluation.review-case
---

# Développement frontend — standards

Ne pas exposer secrets ni données privées dans bundles/cache ; gérer erreurs réseau, latence, navigation et double soumission ; respecter design system.
