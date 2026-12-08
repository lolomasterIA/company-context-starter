---
id: domains.discovery.rule.invariants
version: 0.1.0
owner: domains-discovery
scope: domains/discovery
type: rule
title: Recherche, navigation et merchandising — invariants
description: Recherche, navigation et merchandising — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.discovery.knowledge.domain
evaluations:
- domains.discovery.evaluation.edge-case
---

# Recherche, navigation et merchandising — invariants

Les filtres marché, droits, visibilité et disponibilité applicables ne peuvent être contournés par ranking ou cache. Prévoir fallback et suivi des requêtes sans résultat.
