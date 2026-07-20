# Workflow détaillé — Aegis Software Studio Orchestrator

## 1. Cadrage

- Reformuler la demande et le résultat attendu.
- Identifier le décideur, les utilisateurs, les systèmes concernés et le niveau de risque.
- Définir les contraintes de délai, budget, sécurité, conformité et compatibilité.
- Établir des critères de succès observables.

## 2. Inventaire des preuves

Collecter selon le contexte : code, tests, architecture, schémas, tickets, journaux, métriques, traces, maquettes, parcours, contrats, incidents, données ou documentation.

Marquer chaque élément comme :

- fait observé ;
- hypothèse ;
- information manquante ;
- décision existante ;
- contrainte non négociable.

## 3. Analyse

- Décomposer le problème en sous-problèmes indépendants.
- Classer les risques par impact, probabilité et coût de validation.
- Identifier les dépendances et les propriétaires.
- Chercher la solution la plus simple qui satisfait les critères.
- Définir au moins une alternative crédible pour les décisions structurantes.

## 4. Conception de la réponse ou du livrable

La recommandation doit préciser :

- l’option retenue ;
- les options écartées ;
- les arbitrages ;
- les prérequis ;
- les impacts sur produit, architecture, sécurité, qualité, exploitation et documentation ;
- la trajectoire de migration ;
- la stratégie de rollback.

## 5. Exécution incrémentale

1. Construire un incrément minimal testable.
2. Valider le risque principal en premier.
3. Automatiser les contrôles répétitifs.
4. Mesurer avant/après lorsque la performance ou la qualité est concernée.
5. Documenter les décisions stables au fil de l’exécution.

## 6. Validation

Vérifier au minimum :

- conformité au besoin ;
- exactitude technique ;
- sécurité et confidentialité ;
- intégrité des données ;
- performance et coût ;
- exploitabilité ;
- maintenabilité ;
- accessibilité lorsque des utilisateurs sont concernés ;
- documentation et transfert de connaissance.

## 7. Livraison

La livraison doit être exploitable par une équipe tierce sans contexte caché. Elle indique :

- quoi faire ;
- dans quel ordre ;
- avec quels outils ;
- comment vérifier ;
- comment revenir en arrière ;
- qui est responsable ;
- quels risques restent ouverts.
