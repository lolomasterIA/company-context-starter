---
id: domains.finance-erp.skill.design
version: 0.1.0
owner: domains-finance-erp
scope: domains/finance-erp
type: skill
title: Finance, ERP et comptabilité — concevoir une évolution
description: Finance, ERP et comptabilité — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.finance-erp.knowledge.domain
- domains.finance-erp.rule.invariants
evaluations:
- domains.finance-erp.evaluation.edge-case
---

# Finance, ERP et comptabilité — concevoir une évolution

Concevoir flux ERP : mapping, clés, période, idempotence, rejets, replay, réconciliation des totaux et responsabilités.
