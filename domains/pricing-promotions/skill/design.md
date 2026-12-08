---
id: domains.pricing-promotions.skill.design
version: 0.1.0
owner: domains-pricing-promotions
scope: domains/pricing-promotions
type: skill
title: Prix, promotions et fiscalité — concevoir une évolution
description: Prix, promotions et fiscalité — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.pricing-promotions.knowledge.domain
- domains.pricing-promotions.rule.invariants
evaluations:
- domains.pricing-promotions.evaluation.edge-case
---

# Prix, promotions et fiscalité — concevoir une évolution

Spécifier une promotion : éligibilité, priorité, cumul, plafonds, fuseau, taxes, remboursement partiel, audit et matrice de cas.
