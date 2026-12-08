---
id: practices.security-privacy.rule.baseline
version: 0.1.0
owner: practices-security-privacy
scope: practices/security-privacy
type: rule
title: Sécurité applicative et privacy — standards
description: Sécurité applicative et privacy — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.security-privacy.knowledge.practice
evaluations:
- practices.security-privacy.evaluation.review-case
---

# Sécurité applicative et privacy — standards

Contrôler accès par objet, validation entrées, secrets, logs et dépendances ; traiter les entrées externes comme non fiables. Ne pas utiliser données réelles non autorisées.
