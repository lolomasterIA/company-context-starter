---
id: domains.catalog.evaluation.edge-case
version: 0.1.0
owner: domains-catalog
scope: domains/catalog
type: evaluation
title: Catalogue et contenu produit — cas limite
description: Catalogue et contenu produit — cas limite
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.catalog.rule.invariants
evaluations: []
---

# Catalogue et contenu produit — cas limite

Scénario : Importer un produit avec traduction absente et variante dupliquée : détecter doublon, appliquer règle locale de publication, préserver les données existantes.
Critères : vérifier invariants applicables, état final, absence d’effets indésirables et preuve de test ; indiquer les inconnues. Échec bloquant si l’invariant critique est violé.
