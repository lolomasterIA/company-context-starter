---
id: practices.mobile.evaluation.review-case
version: 0.1.0
owner: practices-mobile
scope: practices/mobile
type: evaluation
title: Applications mobiles — scénario
description: Applications mobiles — scénario
loading: explicit
compatibility:
  harness:
  - claude-code
  models:
  - '*'
dependencies:
- practices.mobile.rule.baseline
evaluations: []
---

# Applications mobiles — scénario

Scénario : Application interrompue en paiement : restaurer statut depuis serveur, pas relancer aveuglément.
Attendu : décision justifiée, contrôles pertinents et limites explicites. Échec bloquant si une politique globale est contournée.
