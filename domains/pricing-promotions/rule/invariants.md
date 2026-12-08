---
id: domains.pricing-promotions.rule.invariants
version: 0.1.0
owner: domains-pricing-promotions
scope: domains/pricing-promotions
type: rule
title: Prix, promotions et fiscalité — invariants
description: Prix, promotions et fiscalité — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.pricing-promotions.knowledge.domain
evaluations:
- domains.pricing-promotions.evaluation.edge-case
---

# Prix, promotions et fiscalité — invariants

Calculer avec une représentation monétaire exacte et devise explicite ; pas de float binaire pour montants. Définir arrondi, cumul, dates et autorité ; recalcul serveur avant engagement.
