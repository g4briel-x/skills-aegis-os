# Contribution

1. Créer ou modifier un skill sous `skills/<catégorie>/<skill-name>/`.
2. Conserver le même identifiant dans le dossier, le frontmatter, le manifeste et le registre.
3. Garder `SKILL.md` sous 500 lignes.
4. Ajouter ou mettre à jour les évaluations.
5. Exécuter :

```bash
python -m aegis_skills validate --root . --strict
python -m pytest
python -m aegis_skills build --root . --clean
python -m aegis_skills validate --root . --strict --check-dist
```

6. Documenter le changement dans `CHANGELOG.md`.

Aucun script PowerShell ne doit être ajouté. L’automatisation du dépôt est écrite en Python.
