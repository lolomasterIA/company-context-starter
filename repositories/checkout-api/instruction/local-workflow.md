---
id: repositories.checkout-api.instruction.local-workflow
version: 0.1.0
owner: repositories-checkout-api
scope: repositories/checkout-api
type: instruction
title: Workflow local checkout
description: Workflow local checkout
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.cart-checkout.rule.invariants
evaluations: []
---

# Workflow local checkout

Avant changement, retrouver contrat de soumission et clé d’idempotence. Exécuter uniquement les commandes documentées et autorisées par le dépôt ; à défaut signaler leur absence. Inclure tests de concurrence, timeout et reprise selon impact.
