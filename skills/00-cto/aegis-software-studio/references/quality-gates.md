# Quality gates — Aegis Software Studio Orchestrator

## Revue en quatre passes

### Passe 1 — Exactitude

- La réponse traite-t-elle la demande réelle ?
- Les faits sont-ils distingués des hypothèses ?
- Les recommandations sont-elles cohérentes avec les artefacts disponibles ?
- Les critères d’acceptation sont-ils mesurables ?

### Passe 2 — Risque

- Les risques de sécurité, confidentialité et intégrité sont-ils couverts ?
- Les impacts sur disponibilité, performance, coût et conformité sont-ils évalués ?
- La migration et le rollback sont-ils définis ?
- Les risques résiduels ont-ils un propriétaire ?

### Passe 3 — Exploitabilité

- Les tests, métriques, logs, alertes et runbooks nécessaires sont-ils prévus ?
- Les erreurs et états dégradés sont-ils gérés ?
- Le support et la maintenance sont-ils réalistes pour l’équipe ?
- La livraison peut-elle être observée et diagnostiquée en production ?

### Passe 4 — Communication

- La conclusion est-elle visible rapidement ?
- Les actions sont-elles ordonnées et attribuées ?
- Le vocabulaire est-il cohérent avec l’audience ?
- Les limites et incertitudes sont-elles explicites ?

## Checklist de cadrage

- [ ] Objectif reformulé.
- [ ] Périmètre et exclusions documentés.
- [ ] Parties prenantes identifiées.
- [ ] Contraintes et dépendances visibles.
- [ ] Critères de succès mesurables.

## Checklist technique

- [ ] Artefacts inspectés.
- [ ] Hypothèses testables.
- [ ] Alternatives comparées.
- [ ] Interfaces et contrats explicites.
- [ ] Migration et rollback prévus.

## Checklist de livraison

- [ ] Livrable complet et réutilisable.
- [ ] Tests ou validations fournis.
- [ ] Documentation mise à jour.
- [ ] Risques résiduels documentés.
- [ ] Propriétaires et prochaines actions définis.

## Definition of Done

Le travail est terminé lorsque le résultat répond au besoin, peut être vérifié indépendamment, ne masque aucun risque critique et peut être transmis sans reprise majeure au CTO ou à l’équipe suivante.
