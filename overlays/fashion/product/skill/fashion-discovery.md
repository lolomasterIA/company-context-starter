---
id: overlays.fashion.product.skill.fashion-discovery
version: 0.1.0
owner: overlays-fashion-product
scope: overlays/fashion/product
type: skill
title: Discovery mode
description: Discovery mode
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.product.skill.apply
evaluations: []
overlay:
  target: practices.product.skill.apply
  strategy: append
---

# Discovery mode

Ajouter parcours choix de taille, confiance dans guide, disponibilité, retours, besoins de localisation et mesure de marge après retours ; tester avec utilisateurs et données autorisées.
