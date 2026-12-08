---
id: domains.payments.tool.psp-sandbox
version: 0.1.0
owner: domains-payments
scope: domains/payments
type: tool
title: Accès PSP sandbox
description: Accès PSP sandbox
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies: []
evaluations: []
---

# Accès PSP sandbox

Lecture seule par défaut : consulter documentation, statuts et événements synthétiques. Aucun secret ni accès production. Toute mutation sandbox nécessite une autorisation explicite distincte. Capacités, identité, environnement et journalisation à configurer localement.
