# Standard de création des Aegis Skills

## Exigences obligatoires

Chaque skill possède un dossier dont le nom correspond exactement au champ `name` du frontmatter de `SKILL.md`.

`SKILL.md` doit :

- commencer par un frontmatter YAML ;
- définir `name` et `description` ;
- utiliser un nom en minuscules, chiffres et traits d’union, de 64 caractères maximum ;
- avoir une description de 1 à 1024 caractères expliquant quoi faire et quand déclencher le skill ;
- rester sous 500 lignes ;
- référencer explicitement les ressources complémentaires.

## Structure minimale Aegis

```text
skill-name/
├── SKILL.md
├── manifest.json
├── LICENSE.txt
├── references/
├── templates/
├── examples/
└── evals/
```

## Divulgation progressive

1. Le frontmatter sert à la découverte.
2. Le corps de `SKILL.md` contient le workflow principal.
3. Les références, modèles et exemples sont lus uniquement lorsqu’ils sont nécessaires.

## Qualité

- Instructions impératives et vérifiables.
- Aucune prétention d’expérience réelle non vérifiable.
- Aucune donnée secrète ou personnelle.
- Aucun script destructif ou surprenant.
- Tests de déclenchement et de qualité dans `evals/evals.json`.
