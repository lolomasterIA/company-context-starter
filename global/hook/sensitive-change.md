---
id: global.hook.sensitive-change
version: 0.1.0
owner: global
scope: global
type: hook
title: Contrôle préalable aux opérations sensibles
description: Contrôle préalable aux opérations sensibles
loading: event
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Contrôle préalable aux opérations sensibles

Intention : avant une opération d’écriture sensible, vérifier classification et autorisation par un contrôle déterministe externe. Refuser si non autorisé ou indéterminé ; journaliser seulement métadonnées non sensibles. Ce document ne constitue pas un hook exécutable. Aucun comportement actif par défaut.
