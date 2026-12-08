---
id: domains.cart-checkout.evaluation.edge-case
version: 0.1.0
owner: domains-cart-checkout
scope: domains/cart-checkout
type: evaluation
title: Panier et checkout — cas limite
description: Panier et checkout — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.cart-checkout.rule.invariants
evaluations: []
---

# Panier et checkout — cas limite

Scénario : Double clic, timeout après soumission et rafraîchissement : au plus une commande logique ; reprise sans débiter deux fois.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
