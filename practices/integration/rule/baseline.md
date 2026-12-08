---
id: practices.integration.rule.baseline
version: 0.1.0
owner: practices-integration
scope: practices/integration
type: rule
title: Intégrations et systèmes tiers — standards
description: Intégrations et systèmes tiers — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.integration.knowledge.practice
evaluations:
- practices.integration.evaluation.review-case
---

# Intégrations et systèmes tiers — standards

Valider provenance/signatures selon canal ; gérer duplicats, désordre, limites, reprise et dead-letter ; distinguer statut inconnu et échec. Pas d’accès prod implicite.
