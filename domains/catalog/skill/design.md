---
id: domains.catalog.skill.design
version: 0.1.0
owner: domains-catalog
scope: domains/catalog
type: skill
title: Catalogue et contenu produit — concevoir une évolution
description: Catalogue et contenu produit — concevoir une évolution
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.catalog.knowledge.domain
- domains.catalog.rule.invariants
evaluations:
- domains.catalog.evaluation.edge-case
---

# Catalogue et contenu produit — concevoir une évolution

Modéliser une évolution catalogue : entités, identifiants, cardinalités, source, traductions, import, validation, publication et réindexation ; fournir exemples et migration.
