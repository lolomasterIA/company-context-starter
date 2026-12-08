---
id: domains.growth-loyalty.evaluation.edge-case
version: 0.1.0
owner: domains-growth-loyalty
scope: domains/growth-loyalty
type: evaluation
title: Acquisition, fidélité et CRM — cas limite
description: Acquisition, fidélité et CRM — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.growth-loyalty.rule.invariants
evaluations: []
---

# Acquisition, fidélité et CRM — cas limite

Scénario : Client retirant son consentement avant envoi : ne pas envoyer le message marketing ; distinguer notification transactionnelle autorisée.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
