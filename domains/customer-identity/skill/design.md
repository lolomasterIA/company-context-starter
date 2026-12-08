---
id: domains.customer-identity.skill.design
version: 0.1.0
owner: domains-customer-identity
scope: domains/customer-identity
type: skill
title: Identité et relation client — concevoir une évolution
description: Identité et relation client — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.customer-identity.knowledge.domain
- domains.customer-identity.rule.invariants
evaluations:
- domains.customer-identity.evaluation.edge-case
---

# Identité et relation client — concevoir une évolution

Concevoir un parcours de compte : inventorier modes invité/authentifié, récupération, fusion, droits et consentements ; produire parcours, menaces et tests.
