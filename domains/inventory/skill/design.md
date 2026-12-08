---
id: domains.inventory.skill.design
version: 0.1.0
owner: domains-inventory
scope: domains/inventory
type: skill
title: Stock et disponibilité — concevoir une évolution
description: Stock et disponibilité — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.inventory.knowledge.domain
- domains.inventory.rule.invariants
evaluations:
- domains.inventory.evaluation.edge-case
---

# Stock et disponibilité — concevoir une évolution

Concevoir une réservation : concurrence, TTL, allocation, compensation, reprise, rapprochement WMS et tests de charge.
