---
id: domains.payments.skill.design
version: 0.1.0
owner: domains-payments
scope: domains/payments
type: skill
title: Paiement, fraude et rapprochement — concevoir une évolution
description: Paiement, fraude et rapprochement — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.payments.knowledge.domain
- domains.payments.rule.invariants
evaluations:
- domains.payments.evaluation.edge-case
---

# Paiement, fraude et rapprochement — concevoir une évolution

Intégrer un PSP : mapper états/capacités, idempotence, authentification, timeouts, webhooks, réconciliation, fraude, remboursements et tests sandbox ; préciser bascule et rollback.
