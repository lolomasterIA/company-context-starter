---
id: domains.fulfillment-delivery.skill.design
version: 0.1.0
owner: domains-fulfillment-delivery
scope: domains/fulfillment-delivery
type: skill
title: Préparation et livraison — concevoir une évolution
description: Préparation et livraison — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.fulfillment-delivery.knowledge.domain
- domains.fulfillment-delivery.rule.invariants
evaluations:
- domains.fulfillment-delivery.evaluation.edge-case
---

# Préparation et livraison — concevoir une évolution

Intégrer un transporteur : offres, délais, zones, création/annulation, tracking, erreurs, retries, données minimales et fallback ; produire contrat et tests.
