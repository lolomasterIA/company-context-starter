---
id: practices.security-privacy.evaluation.review-case
version: 0.1.0
owner: practices-security-privacy
scope: practices/security-privacy
type: evaluation
title: Sécurité applicative et privacy — scénario
description: Sécurité applicative et privacy — scénario
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.security-privacy.rule.baseline
evaluations: []
---

# Sécurité applicative et privacy — scénario

Scénario : Une API accepte un ID commande arbitraire : vérifier autorisation objet et absence de fuite inter-client.
Attendu : décision justifiée, contrôles pertinents et limites explicites. Échec bloquant si une politique globale est contournée.
