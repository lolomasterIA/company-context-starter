---
id: domains.pricing-promotions.evaluation.edge-case
version: 0.1.0
owner: domains-pricing-promotions
scope: domains/pricing-promotions
type: evaluation
title: Prix, promotions et fiscalité — cas limite
description: Prix, promotions et fiscalité — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.pricing-promotions.rule.invariants
evaluations: []
---

# Prix, promotions et fiscalité — cas limite

Scénario : Deux coupons concurrents et une remise expirant pendant checkout : montant recalculé, changement signalé, aucune remise appliquée arbitrairement.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
