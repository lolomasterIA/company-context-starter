# Composition attendue (spécification, non implémentée)

1. Sélectionner une release immuable et un profil ; vérifier qualification, canal et population indépendamment.
2. Sélectionner global + domaines métier + pratiques + repository explicitement listés. Un profil n’implique pas que tous les contextes soient chargés à chaque session.
3. Ajouter les contextes d’un overlay activé explicitement seulement s’ils correspondent à global ou à un domaine/pratique sélectionné. Charger les extensions additives avec leur cible et au même moment. Inclure les nouvelles politiques/instructions de portée active. Les nouveaux skills/agents/outils restent à la demande/explicites.
4. Résoudre les dépendances par ID et dédupliquer ; une dépendance ne doit pas introduire silencieusement un périmètre non autorisé. Les liens evaluation ne sont pas injectés dans le contexte nominal. Rejeter dépendance manquante, cycle, incompatibilité ou conflit normatif.
5. Politique globale > autres règles ; aucune surcharge personnelle, temporaire, modèle, secteur ou repo ne peut affaiblir une politique. Les règles métier et pratiques sont complémentaires ; conflit non résoluble = blocage et arbitrage humain. Ne pas appliquer un last-write-wins générique. Ce starter n'autorise que `append` pour les overlays ; toute future substitution devra être explicitement contractualisée et validée.
6. Charger always au démarrage, scoped quand pertinent au profil/tâche/chemin, on_demand selon besoin, event uniquement si hook implémenté et approuvé, explicit sur activation. Les hooks/outils ne sont jamais activés par leur présence. Les dépendances requises doivent être accessibles à l’agent, sans élever les permissions. Les contextes personnels et temporaires restent hors dépôt commun, avec expiration et sans secrets.
7. Évaluer sur le profil et le modèle exact avant pilote puis généralisation. Tracer version et contextes effectifs. Toute modification d'une release taguée crée une nouvelle release.

Cette page décrit les attentes du futur manager. Aucun resolver ni runtime n'est fourni.
