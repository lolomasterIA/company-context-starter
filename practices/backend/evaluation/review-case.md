---
id: practices.backend.evaluation.review-case
version: 0.1.0
owner: practices-backend
scope: practices/backend
type: evaluation
title: Développement backend — scénario
description: Développement backend — scénario
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.backend.rule.baseline
evaluations: []
---

# Développement backend — scénario

Scénario : Retry d’une écriture externe sans idempotence : détecter le risque et proposer reprise sûre.
Attendu : décision justifiée, contrôles pertinents et limites explicites. Échec bloquant si une politique globale est contournée.
