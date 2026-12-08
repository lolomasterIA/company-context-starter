---
id: overlays.fashion.catalog.hook.variant-import-check
version: 0.1.0
owner: overlays-fashion-catalog
scope: overlays/fashion/catalog
type: hook
title: Contrôle import des variantes
description: Contrôle import des variantes
loading: event
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- overlays.fashion.catalog.rule.size-color
evaluations: []
---

# Contrôle import des variantes

Intention : avant import catalogue, vérifier doublons SKU, mapping taille/coloris, champs obligatoires locaux et médias autorisés ; produire rejet explicite ou rapport. Aucun import réel ni commande active par défaut.
