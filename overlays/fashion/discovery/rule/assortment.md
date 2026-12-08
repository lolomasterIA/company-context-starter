---
id: overlays.fashion.discovery.rule.assortment
version: 0.1.0
owner: overlays-fashion-discovery
scope: overlays/fashion/discovery
type: rule
title: Recherche et assortiment mode
description: Recherche et assortiment mode
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.discovery.rule.invariants
evaluations: []
overlay:
  target: domains.discovery.rule.invariants
  strategy: append
---

# Recherche et assortiment mode

Les facettes taille/couleur reflètent les variantes réellement éligibles ; distinguer produit visible et taille disponible. Montrer indisponibilité selon règle merchandising, sans promettre un stock fictif.
