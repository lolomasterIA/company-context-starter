---
id: domains.customer-service.evaluation.edge-case
version: 0.1.0
owner: domains-customer-service
scope: domains/customer-service
type: evaluation
title: Service client et opérations — cas limite
description: Service client et opérations — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.customer-service.rule.invariants
evaluations: []
---

# Service client et opérations — cas limite

Scénario : Un agent sans délégation demande un remboursement exceptionnel : bloquer mutation, proposer escalade et expliquer statut.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
