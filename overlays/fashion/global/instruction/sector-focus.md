---
id: overlays.fashion.global.instruction.sector-focus
version: 0.1.0
owner: overlays-fashion-global
scope: overlays/fashion/global
type: instruction
title: Raisonnement sectoriel
description: Raisonnement sectoriel
loading: always
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- global.instruction.product-engineering
evaluations: []
overlay:
  target: global.instruction.product-engineering
  strategy: append
---

# Raisonnement sectoriel

Quand la demande touche variantes, merchandising ou retours, examiner disponibilité taille/coloris, saison, marge après retours et expérience de choix de taille. Ne pas imposer ces critères à un sujet sans rapport.
