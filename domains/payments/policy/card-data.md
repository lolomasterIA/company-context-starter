---
id: domains.payments.policy.card-data
version: 0.1.0
owner: domains-payments
scope: domains/payments
type: policy
title: Périmètre des données de carte
description: Périmètre des données de carte
loading: scoped
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- global.policy.security
evaluations: []
---

# Périmètre des données de carte

Ne jamais conserver les données d’authentification sensibles (dont CVV) après autorisation. Le starter interdit leur présence dans prompts, logs et jeux de tests ; minimiser l’exposition PAN via tokenisation et parcours PSP approuvés. Faire valider le périmètre PCI DSS par l’équipe compétente : ce contexte ne vaut pas certification.
