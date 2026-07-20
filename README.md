# Aegis Skills

Bibliothèque professionnelle de **37 Agent Skills** spécialisées pour Aegis OS, Claude, Claude Code et les intégrations compatibles avec le standard `SKILL.md`.

## Principes

- Un skill autonome par dossier.
- Frontmatter conforme : `name` et `description`.
- Divulgation progressive : workflow concis dans `SKILL.md`, détails dans `references/`.
- Automatisation exclusivement en Python.
- Registre, schémas, tests et paquets ZIP reproductibles.

## Architecture

```text
aegis-skills/
├── core/                  # standards et modèles communs
├── registry/              # catalogue machine-readable
├── schemas/               # schémas JSON de validation
├── skills/                # skills classés par domaine
├── src/aegis_skills/      # CLI Python
├── scripts/               # points d’entrée Python simples
├── tests/                 # tests automatisés
├── reports/               # audit, migration et validation
└── dist/skills/           # ZIP installables dans Claude
```

## Installation de l’outillage

```bash
python -m venv .venv
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

## Validation

```bash
python -m aegis_skills validate --root . --strict
python -m pytest
```

## Construction des ZIP Claude

```bash
python -m aegis_skills build --root . --clean
python -m aegis_skills validate --root . --strict --check-dist
```

Chaque archive de `dist/skills/` contient exactement un dossier racine portant le nom du skill, avec `SKILL.md` au premier niveau de ce dossier.

## Installation dans Claude.ai

Téléverser l’archive du skill souhaité depuis `dist/skills/` dans **Personnaliser > Compétences**.

## Installation dans Claude Code

Copier le dossier du skill souhaité vers :

```text
.claude/skills/<skill-name>/
```

## Orchestration

Le skill `aegis-software-studio` sélectionne les expertises adaptées aux demandes multi-domaines. Pour une demande simple, activer directement le skill spécialisé.
