---
id: overlays.fashion.inventory.rule.size-stock
version: 0.1.0
owner: overlays-fashion-inventory
scope: overlays/fashion/inventory
type: rule
title: Disponibilité par taille
description: Disponibilité par taille
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.inventory.rule.invariants
evaluations: []
overlay:
  target: domains.inventory.rule.invariants
  strategy: append
---

# Disponibilité par taille

Réserver au niveau SKU taille/coloris, jamais au seul style. Mesurer rupture des tailles clés selon définition métier ; éviter d’agréger un stock qui ne répond pas à la demande.
