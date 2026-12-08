---
id: domains.payments.evaluation.edge-case
version: 0.1.0
owner: domains-payments
scope: domains/payments
type: evaluation
title: Paiement, fraude et rapprochement — cas limite
description: Paiement, fraude et rapprochement — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.payments.rule.invariants
evaluations: []
---

# Paiement, fraude et rapprochement — cas limite

Scénario : Le PSP A expire après autorisation possible : aucune tentative automatique sur PSP B sans preuve de non-débit ou mécanisme sûr ; statut pending et rapprochement.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
