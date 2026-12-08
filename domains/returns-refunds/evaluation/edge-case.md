---
id: domains.returns-refunds.evaluation.edge-case
version: 0.1.0
owner: domains-returns-refunds
scope: domains/returns-refunds
type: evaluation
title: Retours et remboursements — cas limite
description: Retours et remboursements — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.returns-refunds.rule.invariants
evaluations: []
---

# Retours et remboursements — cas limite

Scénario : Deux demandes concurrentes de remboursement d’une même ligne promotionnelle : aucun dépassement capturé, état et rapprochement cohérents.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
