---
id: domains.fulfillment-delivery.evaluation.edge-case
version: 0.1.0
owner: domains-fulfillment-delivery
scope: domains/fulfillment-delivery
type: evaluation
title: Préparation et livraison — cas limite
description: Préparation et livraison — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.fulfillment-delivery.rule.invariants
evaluations: []
---

# Préparation et livraison — cas limite

Scénario : Timeout après création d’étiquette : retrouver ou réconcilier la demande avant recréation ; pas de double étiquette facturable.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
