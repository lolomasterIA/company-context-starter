# Company Context Starter — E-commerce

Starter de contextes IA pour directions Produit & Technologie : e-commerce international à fort trafic, multi-paiement, multi-livraison et SI tiers complexe. **167 contextes, 14 domaines, 14 pratiques, 6 profils et une spécialisation mode additive.** Contenu français, identifiants anglais, licence MIT proposée. Aucune entreprise réelle, stack, cible de trafic, SLA, intégration, credential ou commande supposés.

## Démarrer
1. Lire `company.yaml`, `docs/composition.md` et `CATALOG.md`.
2. Choisir un profil dans `profiles/`, renseigner les propriétaires et réalités locales dans le contexte repository ; ne pas charger tous les contextes.
3. Activer `fashion` uniquement pour un métier mode. Les extensions complètent le socle, sans affaiblir les politiques.
4. Pour Claude Code, lire `adapters/claude/README.md` et l'exemple natif. La projection réelle et son installation relèvent du manager ou d'une configuration manuelle contrôlée.
5. Sélectionner des évaluations dans `evaluations/suites/`, valider modèle, contexte, permissions et résultats avant un pilote. Les hooks et outils sont des déclarations inactives.

## Organisation
- `global/` : entreprise, politiques, comportement, règles communes.
- `domains/` : capacités métier indépendantes de l'organisation réelle.
- `practices/` : guildes et compétences transverses.
- `overlays/fashion/` : extensions additives et contextes spécifiques mode.
- `repositories/` : exemples locaux fictifs.
- `profiles/` : sélections matricielles équipe/repository ; un profil n’est pas un prompt géant.
- `adapters/`, `models/` : contrat de projection et compatibilité déclarée.
- `evaluations/`, `releases/`, `schemas/` : suites, lifecycle et contrat source.

## Types
Knowledge, instruction, rule, skill (prompt procédural), agent, hook, tool, policy, evaluation. Chaque contexte Markdown contient frontmatter YAML avec ID, version, rôle propriétaire, scope, type, chargement, compatibilité, dépendances et liens d'évaluation. Les exemples sont à adapter. Les règles textuelles ne sont pas des mécanismes de sécurité effectifs.

## État
0.1.0 integrated/candidate, qualification statique uniquement. Les scénarios IA, la projection réelle et les intégrations ne sont pas exécutés. Aucun canal stable ou canary actif. Aucun runtime, application manager, générateur de prompts ou déploiement inclus. MIT proposée pour réutilisation y compris commerciale ; vérifier l'identité du titulaire et le droit de publier vos propres adaptations avant diffusion.
