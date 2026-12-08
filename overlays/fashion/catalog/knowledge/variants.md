---
id: overlays.fashion.catalog.knowledge.variants
version: 0.1.0
owner: overlays-fashion-catalog
scope: overlays/fashion/catalog
type: knowledge
title: Variantes de mode
description: Variantes de mode
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.catalog.knowledge.domain
evaluations: []
overlay:
  target: domains.catalog.knowledge.domain
  strategy: append
---

# Variantes de mode

Style → coloris → taille vendable (SKU), éventuellement coupe/longueur. Taille affichée et système de taille par marché distincts ; guide de tailles, composition, entretien, photos par coloris. Les modèles réels peuvent différer.
