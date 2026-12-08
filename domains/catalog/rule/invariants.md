---
id: domains.catalog.rule.invariants
version: 0.1.0
owner: domains-catalog
scope: domains/catalog
type: rule
title: Catalogue et contenu produit — invariants
description: Catalogue et contenu produit — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.catalog.knowledge.domain
evaluations:
- domains.catalog.evaluation.edge-case
---

# Catalogue et contenu produit — invariants

Un SKU a une identité stable ; publication par marché/canal et complétude définie. Les mises à jour partielles ne doivent pas effacer des attributs non fournis.
