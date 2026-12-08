---
id: domains.inventory.evaluation.edge-case
version: 0.1.0
owner: domains-inventory
scope: domains/inventory
type: evaluation
title: Stock et disponibilité — cas limite
description: Stock et disponibilité — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.inventory.rule.invariants
evaluations: []
---

# Stock et disponibilité — cas limite

Scénario : Deux commandes concurrentes pour la dernière unité : respecter politique de survente, aucun stock négatif involontaire, libération après échec.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
