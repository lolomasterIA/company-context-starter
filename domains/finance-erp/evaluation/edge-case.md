---
id: domains.finance-erp.evaluation.edge-case
version: 0.1.0
owner: domains-finance-erp
scope: domains/finance-erp
type: evaluation
title: Finance, ERP et comptabilité — cas limite
description: Finance, ERP et comptabilité — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.finance-erp.rule.invariants
evaluations: []
---

# Finance, ERP et comptabilité — cas limite

Scénario : Export ERP interrompu après écriture distante : reprendre sans doublon et rapprocher les montants par devise.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
