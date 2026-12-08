---
id: domains.international.evaluation.edge-case
version: 0.1.0
owner: domains-international
scope: domains/international
type: evaluation
title: Marchés et internationalisation — cas limite
description: Marchés et internationalisation — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.international.rule.invariants
evaluations: []
---

# Marchés et internationalisation — cas limite

Scénario : Client francophone achetant en devise étrangère : ne pas imposer EUR ou France ; vérifier configuration du marché, taxes, frais et affichage.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
