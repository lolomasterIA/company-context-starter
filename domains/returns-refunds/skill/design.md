---
id: domains.returns-refunds.skill.design
version: 0.1.0
owner: domains-returns-refunds
scope: domains/returns-refunds
type: skill
title: Retours et remboursements — concevoir une évolution
description: Retours et remboursements — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.returns-refunds.knowledge.domain
- domains.returns-refunds.rule.invariants
evaluations:
- domains.returns-refunds.evaluation.edge-case
---

# Retours et remboursements — concevoir une évolution

Concevoir retour partiel : éligibilité, remises réparties, taxes, frais, inspection, stock, paiement, service client et cas multi-colis.
