---
id: domains.cart-checkout.skill.design
version: 0.1.0
owner: domains-cart-checkout
scope: domains/cart-checkout
type: skill
title: Panier et checkout — concevoir une évolution
description: Panier et checkout — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.cart-checkout.knowledge.domain
- domains.cart-checkout.rule.invariants
evaluations:
- domains.cart-checkout.evaluation.edge-case
---

# Panier et checkout — concevoir une évolution

Concevoir un checkout : parcours nominal et reprise, expiration, changement de prix, échec partiel, état pending et confirmation ; produire séquence et tests.
