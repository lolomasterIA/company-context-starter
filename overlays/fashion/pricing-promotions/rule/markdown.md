---
id: overlays.fashion.pricing-promotions.rule.markdown
version: 0.1.0
owner: overlays-fashion-pricing-promotions
scope: overlays/fashion/pricing-promotions
type: rule
title: Démarques et collections
description: Démarques et collections
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.pricing-promotions.rule.invariants
evaluations: []
overlay:
  target: domains.pricing-promotions.rule.invariants
  strategy: append
---

# Démarques et collections

Gérer démarques par SKU, coloris, saison et marché ; expliciter cumul, temporalité et prix de référence soumis à validation locale. Conserver l’historique utile au retour et audit.
