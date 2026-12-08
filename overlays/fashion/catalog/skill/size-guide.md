---
id: overlays.fashion.catalog.skill.size-guide
version: 0.1.0
owner: overlays-fashion-catalog
scope: overlays/fashion/catalog
type: skill
title: Concevoir une évolution tailles
description: Concevoir une évolution tailles
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.catalog.skill.design
evaluations: []
overlay:
  target: domains.catalog.skill.design
  strategy: append
---

# Concevoir une évolution tailles

Ajouter au livrable : système de taille source, conversion localisée, données manquantes, mensurations et guide, cas unisexes, taille indisponible et tests de variantes.
