---
id: domains.orders.rule.invariants
version: 0.1.0
owner: domains-orders
scope: domains/orders
type: rule
title: Commandes et orchestration — invariants
description: Commandes et orchestration — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.orders.knowledge.domain
evaluations:
- domains.orders.evaluation.edge-case
---

# Commandes et orchestration — invariants

Transitions autorisées explicites, historique et audit ; traitement des événements dupliqués/hors ordre. Annulation partielle cohérente avec capture, allocation et remboursement.
