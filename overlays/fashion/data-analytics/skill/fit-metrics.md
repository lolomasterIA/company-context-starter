---
id: overlays.fashion.data-analytics.skill.fit-metrics
version: 0.1.0
owner: overlays-fashion-data-analytics
scope: overlays/fashion/data-analytics
type: skill
title: Analyser retours et disponibilité mode
description: Analyser retours et disponibilité mode
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.data-analytics.skill.apply
evaluations: []
overlay:
  target: practices.data-analytics.skill.apply
  strategy: append
---

# Analyser retours et disponibilité mode

Ajouter cohortes par style/coloris/taille, fenêtre de retour, motifs, taux par unités vendues éligibles, marge après retour et disponibilité tailles clés ; distinguer causalité et corrélation.
