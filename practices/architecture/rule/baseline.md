---
id: practices.architecture.rule.baseline
version: 0.1.0
owner: practices-architecture
scope: practices/architecture
type: rule
title: Architecture et conception — standards
description: Architecture et conception — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.architecture.knowledge.practice
evaluations:
- practices.architecture.evaluation.review-case
---

# Architecture et conception — standards

Décisions structurantes via ADR : contexte, alternatives, compromis, conséquences et réversibilité. Éviter dépendances synchrones inutiles ; identifier propriétaires.
