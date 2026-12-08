---
id: domains.customer-service.rule.invariants
version: 0.1.0
owner: domains-customer-service
scope: domains/customer-service
type: rule
title: Service client et opérations — invariants
description: Service client et opérations — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.customer-service.knowledge.domain
evaluations:
- domains.customer-service.evaluation.edge-case
---

# Service client et opérations — invariants

Contrôler rôles et plafonds pour gestes, annulations et remboursements ; journaliser accès et mutations ; masquer les données non nécessaires.
