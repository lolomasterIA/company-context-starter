---
id: domains.finance-erp.rule.invariants
version: 0.1.0
owner: domains-finance-erp
scope: domains/finance-erp
type: rule
title: Finance, ERP et comptabilité — invariants
description: Finance, ERP et comptabilité — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.finance-erp.knowledge.domain
evaluations:
- domains.finance-erp.evaluation.edge-case
---

# Finance, ERP et comptabilité — invariants

Écritures auditables, corrections traçables, rapprochements par devise et référence ; ne pas modifier silencieusement l’historique financier. Exceptions envoyées à une file de traitement.
