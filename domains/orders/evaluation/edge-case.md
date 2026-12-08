---
id: domains.orders.evaluation.edge-case
version: 0.1.0
owner: domains-orders
scope: domains/orders
type: evaluation
title: Commandes et orchestration — cas limite
description: Commandes et orchestration — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.orders.rule.invariants
evaluations: []
---

# Commandes et orchestration — cas limite

Scénario : Annulation pendant expédition : identifier état réel et règle métier, éviter double remboursement et stock fictif.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
