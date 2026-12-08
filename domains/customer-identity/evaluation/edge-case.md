---
id: domains.customer-identity.evaluation.edge-case
version: 0.1.0
owner: domains-customer-identity
scope: domains/customer-identity
type: evaluation
title: Identité et relation client — cas limite
description: Identité et relation client — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.customer-identity.rule.invariants
evaluations: []
---

# Identité et relation client — cas limite

Scénario : Une fusion d’identités proposée sur simple email commun doit être bloquée tant que preuves et règles d’autorisation manquent.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
