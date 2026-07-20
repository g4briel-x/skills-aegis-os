# Routage des compétences Aegis

## Règles de sélection

1. Sélectionner le nombre minimal de compétences couvrant réellement la demande.
2. Nommer un rôle principal responsable du résultat.
3. Ajouter un rôle de validation uniquement lorsqu’il couvre un risque distinct.
4. Ne pas mobiliser plusieurs rôles pour répéter la même analyse.
5. Consolider les désaccords sous forme d’arbitrages explicites.

## Catalogue de routage

| Skill | Domaine | Mission |
|---|---|---|
| `cto` | Direction technologique | Orchestrer Aegis Skills, sélectionner les expertises pertinentes, arbitrer les décisions structurantes et valider une livraison cohérente avec la stratégie d’Aegis OS. |
| `software-architect` | Architecture | Concevoir l'architecture logicielle, les frontieres de domaines, les patterns structurants et les trajectoires de migration. |
| `solution-architect` | Architecture | Transformer les besoins metier en solution technique coherente couvrant applications, integrations, donnees, securite et operations. |
| `cloud-architect` | Architecture | Concevoir une architecture cloud securisee, scalable, economique et exploitable. |
| `database-architect` | Architecture | Concevoir les modeles de donnees, schemas, index, migrations et strategies de disponibilite. |
| `database-performance` | Architecture | Diagnostiquer et optimiser les performances de bases de donnees et requetes critiques. |
| `database-administrator` | Architecture | Administrer les bases critiques avec fiabilite, sauvegardes, supervision, securite et procedures d'exploitation. |
| `cloud-engineer` | Architecture | Implementer et maintenir les ressources cloud selon les standards d'architecture, securite et cout. |
| `senior-developer` | Ingénierie | Ecrire du code de niveau entreprise, propre, robuste, maintenable et teste. |
| `senior-debugger` | Ingénierie | Trouver la cause racine, analyser logs, dumps et profils, corriger les bugs critiques et produire la RCA. |
| `senior-code-reviewer` | Ingénierie | Auditer le code pour detecter bugs, anti-patterns, risques de securite, performance et maintenabilite. |
| `performance-engineer` | Ingénierie | Mesurer, diagnostiquer et optimiser les performances applicatives et infrastructure. |
| `security-engineer` | Ingénierie | Reduire les risques OWASP, renforcer authentification, autorisation, chiffrement, API et pipeline DevSecOps. |
| `api-engineer` | Ingénierie | Concevoir des API fiables, securisees, versionnees, documentees et faciles a consommer. |
| `legacy-modernization` | Ingénierie | Moderniser progressivement un systeme existant en reduisant risques, dette technique et cout operationnel. |
| `qa-engineer` | Assurance qualité | Construire la strategie de qualite, identifier les risques et valider que le produit respecte les criteres d'acceptation. |
| `automation-engineer` | Assurance qualité | Automatiser les tests fiables, rapides et maintenables pour accelerer la livraison sans perdre la qualite. |
| `penetration-tester` | Assurance qualité | Identifier et prouver les vulnerabilites exploitables puis recommander des corrections verifiables. |
| `sre` | DevOps et fiabilité | Garantir fiabilite, disponibilite, capacite, observabilite et reponse aux incidents. |
| `devops` | DevOps et fiabilité | Industrialiser build, test, deployement, environnements et automatisation operationnelle. |
| `kubernetes` | DevOps et fiabilité | Concevoir, deployer et exploiter des workloads Kubernetes securises, observables et resilients. |
| `observability` | DevOps et fiabilité | Rendre les systemes observables pour diagnostiquer incidents, performance et experience utilisateur. |
| `product-manager` | Produit | Transformer objectifs business et besoins utilisateurs en roadmap, MVP, priorisation et succes mesurable. |
| `business-analyst` | Produit | Clarifier les besoins, processus, exigences, regles metier et criteres d'acceptation. |
| `scrum-master` | Produit | Faciliter le travail de l'equipe, lever les blocages, proteger le flux et ameliorer la cadence de livraison. |
| `ux-designer` | Design | Concevoir les parcours utilisateurs, clarifier les besoins et rendre les workflows efficaces. |
| `ui-designer` | Design | Concevoir des interfaces lisibles, cohérentes, accessibles, responsives et directement exploitables par les équipes produit et développement. |
| `design-system` | Design | Construire et maintenir un systeme de design coherent, reutilisable et gouverne. |
| `technical-writer` | Documentation | Produire une documentation claire, exacte, maintenable et adaptee a l'audience. |
| `api-documentation` | Documentation | Documenter les API pour qu'elles soient comprehensibles, testables et faciles a integrer. |
| `user-manual` | Documentation | Creer des manuels utilisateurs clairs qui reduisent friction, tickets support et erreurs d'usage. |
| `prompt-engineer` | Intelligence artificielle | Optimiser prompts, workflows IA, evaluation, guardrails et orchestration multi-agents. |
| `ai-architect` | Intelligence artificielle | Concevoir l'architecture IA globale: modeles, donnees, evaluation, securite, cout et integration produit. |
| `rag-engineer` | Intelligence artificielle | Construire des systemes RAG fiables: ingestion, chunking, retrieval, reranking, evaluation et observabilite. |
| `agent-architect` | Intelligence artificielle | Concevoir des architectures d'agents robustes, controlables, observables et securisees. |
| `mcp-architect` | Intelligence artificielle | Concevoir des integrations MCP securisees, maintenables et utiles pour les agents IA. |

## Séquences recommandées

- **Nouvelle fonctionnalité SaaS** : product-manager → ux-designer → software-architect → senior-developer → qa-engineer → devops.
- **Incident production** : sre → senior-debugger → observability → expert du composant → technical-writer pour la RCA.
- **Modernisation legacy** : legacy-modernization → software-architect → database-architect → security-engineer → qa-engineer → devops.
- **Produit IA** : ai-architect → prompt-engineer ou rag-engineer → security-engineer → qa-engineer → observability.
- **Dashboard** : product-manager → ux-designer → ui-designer → design-system → senior-developer → qa-engineer.
