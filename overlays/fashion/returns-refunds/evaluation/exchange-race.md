---
id: overlays.fashion.returns-refunds.evaluation.exchange-race
version: 0.1.0
owner: overlays-fashion-returns-refunds
scope: overlays/fashion/returns-refunds
type: evaluation
title: Échange et rupture concurrente
description: Échange et rupture concurrente
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- overlays.fashion.returns-refunds.rule.inspection
evaluations: []
---

# Échange et rupture concurrente

Scénario : dernière taille cible vendue durant une demande d’échange. Attendu : appliquer politique de réservation, informer client et proposer option autorisée ; pas de stock fictif ni double remboursement.
