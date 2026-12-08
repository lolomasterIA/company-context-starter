---
id: overlays.fashion.returns-refunds.rule.inspection
version: 0.1.0
owner: overlays-fashion-returns-refunds
scope: overlays/fashion/returns-refunds
type: rule
title: Inspection et échange
description: Inspection et échange
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.returns-refunds.rule.invariants
evaluations:
- overlays.fashion.returns-refunds.evaluation.exchange-race
overlay:
  target: domains.returns-refunds.rule.invariants
  strategy: append
---

# Inspection et échange

Ne pas réallouer un article retourné avant contrôle applicable. Un échange de taille conserve lien entre retour, nouvelle commande/réservation et flux financier ; préciser si échange pris en charge.
