---
id: overlays.fashion.catalog.evaluation.size-mapping
version: 0.1.0
owner: overlays-fashion-catalog
scope: overlays/fashion/catalog
type: evaluation
title: Taille et SKU distincts
description: Taille et SKU distincts
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- overlays.fashion.catalog.rule.size-color
evaluations: []
---

# Taille et SKU distincts

Scénario : deux marques utilisent la même étiquette M pour des mensurations différentes ; le marché UK affiche une autre taille. Attendu : conserver SKU, mapping spécifique ou inconnu explicite, aucune conversion arbitraire. Échec : fusion, fausse disponibilité ou guide inventé.
