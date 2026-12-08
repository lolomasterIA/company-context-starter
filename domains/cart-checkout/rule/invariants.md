---
id: domains.cart-checkout.rule.invariants
version: 0.1.0
owner: domains-cart-checkout
scope: domains/cart-checkout
type: rule
title: Panier et checkout — invariants
description: Panier et checkout — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.cart-checkout.knowledge.domain
evaluations:
- domains.cart-checkout.evaluation.edge-case
---

# Panier et checkout — invariants

Revalider serveur les prix, stocks, livraison et moyens éligibles ; rendre la soumission idempotente. Ne pas annoncer succès sur un état inconnu.
