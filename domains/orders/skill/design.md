---
id: domains.orders.skill.design
version: 0.1.0
owner: domains-orders
scope: domains/orders
type: skill
title: Commandes et orchestration — concevoir une évolution
description: Commandes et orchestration — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.orders.knowledge.domain
- domains.orders.rule.invariants
evaluations:
- domains.orders.evaluation.edge-case
---

# Commandes et orchestration — concevoir une évolution

Concevoir une transition : état initial, préconditions, effets, atomicité locale, événements, compensation, reprises et tests des courses.
