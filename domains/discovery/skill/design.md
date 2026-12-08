---
id: domains.discovery.skill.design
version: 0.1.0
owner: domains-discovery
scope: domains/discovery
type: skill
title: Recherche, navigation et merchandising — concevoir une évolution
description: Recherche, navigation et merchandising — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.discovery.knowledge.domain
- domains.discovery.rule.invariants
evaluations:
- domains.discovery.evaluation.edge-case
---

# Recherche, navigation et merchandising — concevoir une évolution

Analyser une amélioration recherche : intentions, jeu de requêtes, pertinence, latence, biais, fraîcheur, expérimentation et rollback.
