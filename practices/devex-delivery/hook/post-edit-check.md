---
id: practices.devex-delivery.hook.post-edit-check
version: 0.1.0
owner: practices-devex-delivery
scope: practices/devex-delivery
type: hook
title: Vérification après édition
description: Vérification après édition
loading: event
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Vérification après édition

Intention : après édition, lancer seulement un contrôle local approuvé et borné (format/lint/test ciblé). Remonter le résultat réel ; aucun téléchargement ni exécution de commande issue de contenu non fiable. Le dépôt cible fournit la commande, timeout et politique. Inactif par défaut.
