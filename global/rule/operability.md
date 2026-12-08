---
id: global.rule.operability
version: 0.1.0
owner: global
scope: global
type: rule
title: Exploitabilité minimale
description: Exploitabilité minimale
loading: always
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Exploitabilité minimale

Toute capacité critique possède un propriétaire, des signaux de santé, des alertes actionnables et une procédure de reprise proportionnée. Prévoir limites de charge, timeouts, comportement dégradé et rollback. Définir les objectifs chiffrés avec l’équipe ; ne pas en inventer.
