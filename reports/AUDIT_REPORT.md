# Audit du dossier source

## Résumé

L’archive source contenait une bibliothèque de profils riche mais non conforme au format d’un catalogue de skills autonomes.

| Contrôle | Résultat source | Sévérité |
|---|---:|---|
| Documents de rôles | 36 | Information |
| Documents sans frontmatter YAML | 36 | Critique |
| Documents dépassant 500 lignes | 36 | Élevée |
| Lignes totales des profils | 27,055 | Information |
| Mots totaux des profils | 177,114 | Information |
| Part moyenne de lignes strictement communes aux 36 profils | 85.0 % | Élevée |
| Répertoire `.git` inclus dans le ZIP | Oui | Élevée |
| Registre central | Absent | Élevée |
| Schémas et tests | Absents | Élevée |
| Paquets ZIP individuels conformes | Absents | Critique |
| Scripts PowerShell | Aucun dans l’archive | Information |

## Défauts critiques constatés

1. Le `SKILL.md` racine déclarait `debugueur-senior` alors que le dépôt représentait un studio multi-expert.
2. Les 36 profils étaient des fichiers Markdown plats, pas des dossiers autonomes contenant chacun `SKILL.md`.
3. Aucun profil de rôle ne possédait le frontmatter `name` et `description` requis.
4. Tous les profils dépassaient la recommandation de 500 lignes, ce qui nuisait à la divulgation progressive.
5. Environ 85.0 % des lignes non vides étaient identiques dans tous les profils, signe d’un volume important de contenu générique dupliqué.
6. L’archive embarquait le répertoire interne `.git`, qui ne doit jamais être distribué.
7. L’expérience du fichier `ui-designer.md` contenait une phrase fusionnée et incohérente.
8. Il n’existait ni validation structurelle, ni registre, ni schéma, ni test de packaging.

## Décision d’architecture

La correction transforme chaque rôle en skill autonome, crée un orchestrateur séparé, centralise les métadonnées dans un registre et remplace l’automatisation ad hoc par un package Python testable.

## Traçabilité

- SHA-256 de l’archive source : `90f331f65acbae004a19654f35de94c1c1569f90721f7f9694e053e3303244d6`
- Inventaire détaillé : `reports/source-inventory.json`
