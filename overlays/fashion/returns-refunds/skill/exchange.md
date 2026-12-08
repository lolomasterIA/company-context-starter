---
id: overlays.fashion.returns-refunds.skill.exchange
version: 0.1.0
owner: overlays-fashion-returns-refunds
scope: overlays/fashion/returns-refunds
type: skill
title: Concevoir un échange de taille
description: Concevoir un échange de taille
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.returns-refunds.skill.design
evaluations: []
overlay:
  target: domains.returns-refunds.skill.design
  strategy: append
---

# Concevoir un échange de taille

Ajouter : disponibilité taille cible, prix historique ou nouveau selon règle approuvée, expiration réservation, colis, inspection et différence financière. Tester épuisement de taille pendant le retour.
