---
id: domains.customer-identity.rule.invariants
version: 0.1.0
owner: domains-customer-identity
scope: domains/customer-identity
type: rule
title: Identité et relation client — invariants
description: Identité et relation client — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.customer-identity.knowledge.domain
evaluations:
- domains.customer-identity.evaluation.edge-case
---

# Identité et relation client — invariants

Autoriser l’accès par propriétaire et contexte de session ; ne pas utiliser l’email comme identifiant stable. Consentements par finalité ; éviter les fuites via recherche, cache ou logs.
