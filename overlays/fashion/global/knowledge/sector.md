---
id: overlays.fashion.global.knowledge.sector
version: 0.1.0
owner: overlays-fashion-global
scope: overlays/fashion/global
type: knowledge
title: Modèle économique mode
description: Modèle économique mode
loading: always
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- global.knowledge.company
evaluations: []
overlay:
  target: global.knowledge.company
  strategy: append
---

# Modèle économique mode

Collections et saisons, style-modèle, coloris, tailles, assortiment, fin de série et démarques. Marge après retours et disponibilité des tailles clés importent. Ne pas supposer une activité omnicanale physique.
