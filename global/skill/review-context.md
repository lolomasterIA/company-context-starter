---
id: global.skill.review-context
version: 0.1.0
owner: global
scope: global
type: skill
title: Relire un contexte IA
description: Relire un contexte IA
loading: on_demand
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Relire un contexte IA

Entrée : contexte et profil cible. Vérifier propriétaire, portée, déclenchement, dépendances, précision, conflits et coût de chargement. Supprimer redites ; repérer instructions dangereuses et faits non sourcés. Proposer des cas positifs/négatifs et une modification minimale ; ne pas promouvoir le contexte automatiquement.
