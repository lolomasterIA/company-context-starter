# Contrat de projection Claude Code (pas de moteur)

| Type source | Projection attendue |
|---|---|
| instruction, policy, rule always | CLAUDE.md (résumé compact) |
| rule scoped | .claude/rules/<id>.md ; `paths` natifs uniquement si chemins réels fournis, sinon sélection au profil |
| knowledge | références Markdown ciblées, lues à la demande ; global always inclus dans CLAUDE.md |
| skill | .claude/skills/<nom-unique>/SKILL.md ; frontmatter natif name/description, contenu et références aux dépendances |
| agent | .claude/agents/<nom-unique>.md ; frontmatter name/description et outils explicitement autorisés ; donner les dépendances nécessaires |
| hook | proposition de configuration .claude/settings.json ; aucune activation sans implémentation déterministe, validation et permissions |
| tool | proposition de capacité MCP / .mcp.json ; aucun serveur, jeton ou permission implicite |
| evaluation | harnais externe, non injecté dans la session nominale |

Le frontmatter source est le contrat de ce starter, pas celui de Claude. Ne pas copier tous les fichiers en bloc. Traduire la composition et les dépendances avant projection, vérifier le chargement effectif des règles et la visibilité des agents. Une règle de prompt n’est pas un contrôle d’accès ; les permissions et protections côté systèmes restent indispensables. Aucune logique de compilation ou d'installation ici. Le dossier `example-native/` illustre une projection manuelle non exhaustive, non active à la racine du starter.

Docs : https://code.claude.com/docs/en/overview ; https://code.claude.com/docs/en/settings ; https://code.claude.com/docs/en/skills ; https://code.claude.com/docs/en/sub-agents ; https://code.claude.com/docs/en/hooks ; https://code.claude.com/docs/en/mcp
