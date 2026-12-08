---
id: overlays.fashion.catalog.rule.size-color
version: 0.1.0
owner: overlays-fashion-catalog
scope: overlays/fashion/catalog
type: rule
title: Identité des variantes mode
description: Identité des variantes mode
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.catalog.rule.invariants
evaluations:
- overlays.fashion.catalog.evaluation.size-mapping
overlay:
  target: domains.catalog.rule.invariants
  strategy: append
---

# Identité des variantes mode

Ne pas fusionner tailles ou coloris distincts ; mapping de tailles par marque, gamme et marché ; ne pas déduire une conversion universelle. Maintenir médias et attributs cohérents avec variante.
