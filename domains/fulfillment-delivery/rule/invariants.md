---
id: domains.fulfillment-delivery.rule.invariants
version: 0.1.0
owner: domains-fulfillment-delivery
scope: domains/fulfillment-delivery
type: rule
title: Préparation et livraison — invariants
description: Préparation et livraison — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.fulfillment-delivery.knowledge.domain
evaluations:
- domains.fulfillment-delivery.evaluation.edge-case
---

# Préparation et livraison — invariants

Ne pas confondre promesse et ETA ; confirmer éligibilité et disponibilité des options. Dédupliquer création d’étiquette, conserver les références externes, traiter événements hors ordre.
