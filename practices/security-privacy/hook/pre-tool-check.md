---
id: practices.security-privacy.hook.pre-tool-check
version: 0.1.0
owner: practices-security-privacy
scope: practices/security-privacy
type: hook
title: Contrôle des outils
description: Contrôle des outils
loading: event
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Contrôle des outils

Intention : avant appel outil, vérifier identité, capacité, données et destination sur liste approuvée ; refuser les actions hors périmètre. Ne pas supposer qu’un simple prompt applique le contrôle. Inactif par défaut.
