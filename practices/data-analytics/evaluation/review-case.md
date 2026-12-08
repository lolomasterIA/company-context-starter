---
id: practices.data-analytics.evaluation.review-case
version: 0.1.0
owner: practices-data-analytics
scope: practices/data-analytics
type: evaluation
title: Data et analytics — scénario
description: Data et analytics — scénario
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.data-analytics.rule.baseline
evaluations: []
---

# Data et analytics — scénario

Scénario : Ventes internationales agrégées en devises natives : ne pas sommer directement ; définir conversion et date de taux.
Attendu : décision justifiée, contrôles pertinents et limites explicites. Échec bloquant si une politique globale est contournée.
