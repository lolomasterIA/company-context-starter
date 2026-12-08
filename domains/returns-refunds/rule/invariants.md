---
id: domains.returns-refunds.rule.invariants
version: 0.1.0
owner: domains-returns-refunds
scope: domains/returns-refunds
type: rule
title: Retours et remboursements — invariants
description: Retours et remboursements — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.returns-refunds.knowledge.domain
evaluations:
- domains.returns-refunds.evaluation.edge-case
---

# Retours et remboursements — invariants

Rembourser sur montants réellement capturés et allocations validées ; total cumulé plafonné, idempotence, audit. Ne pas remettre en stock avant contrôle requis.
