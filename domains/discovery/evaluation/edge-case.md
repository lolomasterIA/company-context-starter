---
id: domains.discovery.evaluation.edge-case
version: 0.1.0
owner: domains-discovery
scope: domains/discovery
type: evaluation
title: Recherche, navigation et merchandising — cas limite
description: Recherche, navigation et merchandising — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.discovery.rule.invariants
evaluations: []
---

# Recherche, navigation et merchandising — cas limite

Scénario : Un SKU non publiable sur un marché ne doit pas ressortir via autocomplete, recommandation ou filtre.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
