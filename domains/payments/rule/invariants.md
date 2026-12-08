---
id: domains.payments.rule.invariants
version: 0.1.0
owner: domains-payments
scope: domains/payments
type: rule
title: Paiement, fraude et rapprochement — invariants
description: Paiement, fraude et rapprochement — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.payments.knowledge.domain
evaluations:
- domains.payments.evaluation.edge-case
---

# Paiement, fraude et rapprochement — invariants

Idempotence par opération logique, transitions validées, webhooks authentifiés et dédupliqués. Ne pas relancer vers un autre PSP avant résolution du statut incertain. Aucun PAN/CVV dans prompts, traces ou fixtures ; privilégier tokens PSP.
