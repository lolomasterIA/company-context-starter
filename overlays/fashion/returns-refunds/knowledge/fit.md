---
id: overlays.fashion.returns-refunds.knowledge.fit
version: 0.1.0
owner: overlays-fashion-returns-refunds
scope: overlays/fashion/returns-refunds
type: knowledge
title: Retours liés à la coupe
description: Retours liés à la coupe
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.returns-refunds.knowledge.domain
evaluations: []
overlay:
  target: domains.returns-refunds.knowledge.domain
  strategy: append
---

# Retours liés à la coupe

Motifs taille trop grande/petite, coupe, rendu ou défaut distincts ; retour multi-articles fréquent. Inspection et classification du stock selon état ; motif ne suffit pas à décider de remise en vente.
