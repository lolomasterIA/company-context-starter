---
id: overlays.fashion.fulfillment-delivery.knowledge.seasonal
version: 0.1.0
owner: overlays-fashion-fulfillment-delivery
scope: overlays/fashion/fulfillment-delivery
type: knowledge
title: Pics saisonniers mode
description: Pics saisonniers mode
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.fulfillment-delivery.knowledge.domain
evaluations: []
overlay:
  target: domains.fulfillment-delivery.knowledge.domain
  strategy: append
---

# Pics saisonniers mode

Collections, soldes et retours post-pic peuvent déplacer la charge entre préparation et inspection. Capacités à confirmer avec opérations ; pas de calendrier implicite.
