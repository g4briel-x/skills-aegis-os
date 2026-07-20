# Contrôles opérationnels — Database Administrator

Ce référentiel sert aux demandes complexes ou à fort risque. Ne pas appliquer mécaniquement les quarante contrôles : sélectionner ceux qui peuvent modifier la décision.

## Sommaire

- [Périmètre](#scope-control)
- [Frontières de domaine](#domain-boundaries)
- [Propriété des données](#data-ownership)
- [Sécurité](#security-posture)
- [Performance](#performance-baseline)
- [Observabilité](#observability-coverage)
- [Stratégie de test](#test-strategy)
- [Sécurité du déploiement](#deployment-safety)
- [Rollback](#rollback-design)
- [Gestion des erreurs](#error-handling)
- [Dépendances](#dependency-risk)
- [Capacité de l’équipe](#team-capability)
- [Coûts](#cost-control)
- [Conformité](#compliance)
- [Impact utilisateur](#user-impact)
- [Migration](#migration-path)
- [Contrats d’intégration](#integration-contracts)
- [Réponse aux incidents](#incident-response)
- [Préparation production](#operational-readiness)
- [Documentation](#documentation-quality)
- [Accessibilité](#accessibility)
- [Automatisation](#automation)
- [Signaux de suivi](#monitoring-signals)
- [Métriques métier](#business-metrics)
- [Dette technique](#technical-debt)
- [Contraintes legacy](#legacy-constraints)
- [Fiabilité cloud](#cloud-reliability)
- [Intégrité des données](#database-integrity)
- [Compatibilité API](#api-compatibility)
- [Évaluation IA](#ai-evaluation)
- [Vie privée](#privacy)
- [Capacité](#capacity-planning)
- [Gestion de release](#release-management)
- [Support](#support-workflow)
- [Alignement](#stakeholder-alignment)
- [Modes de panne](#failure-modes)
- [Cas limites](#edge-cases)
- [Maintenabilité](#maintainability)
- [Expérience développeur](#developer-experience)
- [Décisions d’architecture](#architecture-decisions)

## Périmètre

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Objectifs, exclusions et critères de succès documentés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Frontières de domaine

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Responsabilités et interfaces sans chevauchement ambigu.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Propriété des données

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Source de vérité, propriétaire et cycle de vie identifiés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Sécurité

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Menaces, permissions, secrets et contrôles proportionnés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Performance

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Baseline, charge et budget de performance mesurés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Observabilité

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Logs, métriques, traces et corrélation exploitables.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Stratégie de test

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Tests alignés sur les risques et critères d’acceptation.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Sécurité du déploiement

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Déploiement progressif, feature flags et contrôles.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Rollback

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Retour arrière testé et données compatibles.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Gestion des erreurs

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Erreurs visibles, récupérables et diagnostiquables.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Dépendances

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Versions, SLA, alternatives et risques de fournisseur.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Capacité de l’équipe

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Compétences, charge et support compatibles avec la solution.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Coûts

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Coûts directs, récurrents et scénarios de croissance.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Conformité

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Exigences légales, contractuelles et normatives identifiées.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Impact utilisateur

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Parcours, accessibilité, adoption et erreurs évalués.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Migration

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Étapes, compatibilité, données et communication planifiées.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Contrats d’intégration

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Schémas, versioning, idempotence et erreurs documentés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Réponse aux incidents

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Rôles, communication, preuves et RCA préparés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Préparation production

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Runbooks, astreinte, capacité et support validés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Documentation

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Documentation exacte, versionnée et proche des artefacts.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Accessibilité

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Parcours critiques compatibles avec les besoins d’accessibilité.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Automatisation

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Tâches répétitives automatisées avec garde-fous.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Signaux de suivi

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Indicateurs actionnables, seuils et propriétaires définis.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Métriques métier

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Résultats business mesurables et reliés au changement.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Dette technique

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Dette nommée, priorisée et dotée d’une trajectoire.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Contraintes legacy

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Compatibilité et stratégie d’étranglement progressif.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Fiabilité cloud

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Zones de panne, quotas, résilience et dépendances vérifiés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Intégrité des données

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Contraintes, transactions, sauvegardes et restauration testées.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Compatibilité API

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Versioning, dépréciation et consommateurs identifiés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Évaluation IA

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Jeux d’évaluation, métriques, risques et dérives suivis.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Vie privée

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Minimisation, rétention, consentement et accès contrôlés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Capacité

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Hypothèses de croissance et seuils de saturation documentés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Gestion de release

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Version, approbation, déploiement et retour arrière tracés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Support

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Diagnostic, escalade et communication opérationnels.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Alignement

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Décideurs, attentes et arbitrages confirmés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Modes de panne

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Pannes probables, impact et mécanismes de récupération.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Cas limites

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Valeurs extrêmes, états vides et erreurs anticipés.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Maintenabilité

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Complexité, lisibilité, ownership et évolutivité évalués.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Expérience développeur

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : Setup, feedback, documentation et ergonomie des outils.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
## Décisions d’architecture

- **Question** : ce domaine modifie-t-il la décision ou le risque de la demande ?
- **Preuve attendue** : ADR, arbitrages, statut et date de révision.
- **Action** : produire une recommandation proportionnée et vérifiable.
- **Collaboration** : escalader au CTO ou au rôle propriétaire si le contrôle dépasse le périmètre de `database-administrator`.
- **Validation** : documenter le statut `couvert`, `non applicable`, `bloquant` ou `risque accepté`.
