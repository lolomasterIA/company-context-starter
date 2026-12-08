---
id: global.rule.naming-contracts
version: 0.1.0
owner: global
scope: global
type: rule
title: Nomenclature et contrats
description: Nomenclature et contrats
loading: always
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Nomenclature et contrats

Utiliser les conventions du dépôt et le vocabulaire métier ; définir tout terme nouveau. Identifiants opaques et stables ; unités explicites ; horodatages avec fuseau/UTC et dates locales distinctes. Les contrats exposés ont un propriétaire, une stratégie de compatibilité et des exemples. Éviter les changements cassants sans migration concertée.
