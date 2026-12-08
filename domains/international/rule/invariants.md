---
id: domains.international.rule.invariants
version: 0.1.0
owner: domains-international
scope: domains/international
type: rule
title: Marchés et internationalisation — invariants
description: Marchés et internationalisation — invariants
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- domains.international.knowledge.domain
evaluations:
- domains.international.evaluation.edge-case
---

# Marchés et internationalisation — invariants

Pas de déduction du pays ou devise depuis la langue seule ; marché et devise explicites dans contrats et clés de cache. Les règles légales et fiscales réelles sont à valider localement.
