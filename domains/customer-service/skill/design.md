---
id: domains.customer-service.skill.design
version: 0.1.0
owner: domains-customer-service
scope: domains/customer-service
type: skill
title: Service client et opérations — concevoir une évolution
description: Service client et opérations — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.customer-service.knowledge.domain
- domains.customer-service.rule.invariants
evaluations:
- domains.customer-service.evaluation.edge-case
---

# Service client et opérations — concevoir une évolution

Concevoir un parcours support : rôle, recherche, état fiable, actions autorisées, approbations, audit et escalade ; fournir scénarios.
