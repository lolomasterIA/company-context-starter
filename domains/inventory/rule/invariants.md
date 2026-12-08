---
id: domains.inventory.rule.invariants
version: 0.1.0
owner: domains-inventory
scope: domains/inventory
type: rule
title: Stock et disponibilité — invariants
description: Stock et disponibilité — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.inventory.knowledge.domain
evaluations:
- domains.inventory.evaluation.edge-case
---

# Stock et disponibilité — invariants

Réservation atomique ou mécanisme équivalent, expiration explicite et libération idempotente ; éviter la survente selon politique. Ne pas confondre cache de disponibilité et vérité d’allocation.
