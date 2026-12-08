---
id: practices.backend.rule.baseline
version: 0.1.0
owner: practices-backend
scope: practices/backend
type: rule
title: Développement backend — standards
description: Développement backend — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.backend.knowledge.practice
evaluations:
- practices.backend.evaluation.review-case
---

# Développement backend — standards

Valider entrées et permissions côté serveur ; appels distants bornés, retries sûrs, compatibilité, erreurs stables et tests des invariants.
