---
id: overlays.fashion.international.rule.local-sizes
version: 0.1.0
owner: overlays-fashion-international
scope: overlays/fashion/international
type: rule
title: Localisation des tailles
description: Localisation des tailles
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.international.rule.invariants
evaluations: []
overlay:
  target: domains.international.rule.invariants
  strategy: append
---

# Localisation des tailles

Système et libellé de taille par marché sans modifier SKU ; guide et unités de mesure localisés. Si mapping inconnu, expliciter plutôt qu’inventer.
