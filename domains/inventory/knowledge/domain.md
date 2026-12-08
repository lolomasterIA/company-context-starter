---
id: domains.inventory.knowledge.domain
version: 0.1.0
owner: domains-inventory
scope: domains/inventory
type: knowledge
title: Stock et disponibilité
description: Stock et disponibilité
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Stock et disponibilité

Stock physique, disponible à promettre, réservé, en transit, endommagé et stock de sécurité. Quantité par SKU et emplacement ; les sources sont parfois asynchrones.
