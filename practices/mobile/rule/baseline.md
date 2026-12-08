---
id: practices.mobile.rule.baseline
version: 0.1.0
owner: practices-mobile
scope: practices/mobile
type: rule
title: Applications mobiles — standards
description: Applications mobiles — standards
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.mobile.knowledge.practice
evaluations:
- practices.mobile.evaluation.review-case
---

# Applications mobiles — standards

Contrats compatibles, permissions minimales, stockage sécurisé, reprise après interruption ; ne pas mettre de secret serveur dans l’app.
