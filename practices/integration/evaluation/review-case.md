---
id: practices.integration.evaluation.review-case
version: 0.1.0
owner: practices-integration
scope: practices/integration
type: evaluation
title: Intégrations et systèmes tiers — scénario
description: Intégrations et systèmes tiers — scénario
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.integration.rule.baseline
evaluations: []
---

# Intégrations et systèmes tiers — scénario

Scénario : Un webhook dupliqué et hors ordre arrive : aucun double effet, transition valide et anomalie observable.
Attendu : décision justifiée, contrôles pertinents et limites explicites. Échec bloquant si une politique globale est contournée.
