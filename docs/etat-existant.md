# Etat de l'existant et ecarts

## Sources examinees

- `source/cahier_charges_Microsoft365 (1).pdf`, cahier des charges SmartQMS Automotive, version 2.0, adaptee a Dataverse.
- `source/enoncé.txt`, enonce du projet ERP.
- `../dataverse/source/solution.xml`, `../dataverse/source/customizations.xml`, l'export 1.0.0.4 dans `../dataverse/source/` et le paquet public nettoye `../dataverse/solution/SmartQMSAutomotive_1_0_0_4_managed_public.zip`; la version 1.0.0.3 sert de comparaison dans `../archive/`.

L'analyse porte sur les fichiers presents dans le depot; elle ne prouve pas l'etat actuel d'un environnement Power Platform distant.

## Ce qui existe dans l'export

| Element | Constat |
|---|---|
| Solution | `SmartQMSAutomotive`, version `1.0.0.4`, publisher `SmartQMSPublisher`, prefixe `sqms`; paquet managed |
| Tables metier | 8 tables personnalisees decrites dans [le modele de donnees](modele-donnees.md) |
| Application | Modules `sqms_SmartQMSAutomotive` (SmartQMS Automotive) et `sqms_SmartQMSe` (SmartQMS 2); le second reference les 8 tables metier |
| Formulaires / vues | 28 formulaires systeme et 98 saved queries dans l'export complet; ce comptage ne signifie pas 28 formulaires ou 98 vues specifiquement concus pour la demonstration |
| Regle Dataverse | Workflow classique `Nouvelle règle métier`; le XAML rend le champ cause racine obligatoire lorsque la severite de la non-conformite vaut 3 |
| BPF | `SQMS - Quality Lot Management Process2`, associe a la table des lots; le XAML fourni montre une etape avec le champ Lot Number |
| Contenu supplementaire | Une formule de duree de BPF et huit configurations de recherche de table |
| Power Automate | 3 definitions JSON dans `../powerautomate/flows/` : notifications de non-conformite, d'alerte critique et de decision qualite |
| Diagrammes | Diagramme de cas d'utilisation PNG dans `docs/diagrams/`; le BPMN et les ERD d'origine mentionnant NAV sont archives sous `../archive/conception-nav-anterieure/` et ne decrivent pas l'architecture actuelle |

## Elements non prouves / absents

- La version 1.0.0.4 exporte bien trois flux cloud, mais ils envoient tous des notifications declenchees par un evenement. Aucun flux d'approbation ni flux planifie n'est defini dans les trois JSON.
- Les trois JSON comportent des conditions a verifier contre les choix Dataverse reels. En particulier, la condition de decision compare le statut a `Approved ` avec un espace final; les flux de severite comparent une colonne de choix a la chaine `Critical`.
- L'archive d'origine avait des destinataires personnels statiques. Ils ont ete remplaces dans les copies publiques par des adresses reservees `.invalid`; definir les destinataires fictifs/de test dans l'environnement avant execution.
- L'export ne prouve pas que les flux sont actifs ni qu'ils ont ete executes avec succes; verifier leur activation, leurs connexions et leur historique dans l'environnement.
- Les noms correspondant aux identifiants de roles presents dans les modules d'application ne sont pas fournis. Les droits effectifs et le filtrage par utilisateur restent a verifier dans l'environnement.
- L'export ne prouve pas qu'une application est publiee et operationnelle, ni que sa navigation a ete testee. `SmartQMS Automotive` et `SmartQMS 2` sont deux modules distincts; valider lequel constitue l'application de demonstration.
- Aucun jeu de donnees fictif, rapport final PDF, capture d'ecran, support de presentation ou video de demonstration n'a ete trouve. Le guide utilisateur present dans `docs/` est un brouillon; les instructions d'installation et de tests sont documentees, mais l'import n'a pas ete execute ici.
- Des champs nommes `sqms_nouvellecolonne` sont presents dans plusieurs tables. Leur utilite et leur libelle doivent etre clarifies avant une demonstration finale.
- Le schema des inspections contient une date d'inspection, mais aucun champ de date d'echeance explicite; le flux de retard doit donc definir une regle d'echeance ou ajouter/configurer ce champ.

## Matrice de conformite a l'enonce du cours

| Exigence de l'enonce | Preuve actuelle | Statut |
|---|---|---|
| Dynamics NAV obligatoire | Remplace par Dataverse dans le cahier v2.0 | **Derogation a faire valider** |
| Processus metier complet, plusieurs roles et validation | Cahier des charges; le BPF et les roles effectifs doivent etre valides dans l'environnement | Partiel |
| Application Power Apps Canvas ou model-driven, au moins 4 ecrans | Deux modules model-driven exportes; nombre d'ecrans fonctionnels non verifie | A tester |
| CRUD, roles et ergonomie | Tables, formulaires et vues exportes; droits et parcours non verifies | A tester |
| Au moins 3 flux Power Automate dont une approbation, une notification et un flux planifie/evenementiel | 3 flux exportes, tous evenementiels et de notification; pas d'approbation ni de recurrence | **Partiel** |
| Gestion d'erreurs des flux | Pas de scopes Catch/Finally ni de politique `run after` visibles dans les definitions exportees | **A completer et tester** |
| Depot documente et structure attendue | Dossiers `docs/`, `dataverse/`, `powerapps/`, `powerautomate/`, `rapport/` et `presentation/` crees; source et guide brouillon inclus | Structure adaptee; rapport PDF, captures et support restent a fournir |
| Rapport, presentation et video de 5 a 8 minutes | Aucun fichier correspondant | Non fourni |

Dataverse est mentionne comme bonus dans l'enonce, mais son remplacement de NAV change une exigence obligatoire. Demander une validation explicite a l'enseignant et presenter clairement la justification dans le rapport et la soutenance.

## Recommandations prioritaires

1. Obtenir l'accord de l'enseignant sur la substitution de NAV par Dataverse.
2. Confirmer l'application a presenter et verifier ses formulaires, vues, navigation et operations CRUD dans l'environnement.
3. Corriger/verifier les conditions et destinataires des flux exportes; ajouter un circuit d'approbation et un flux planifie comme decrit dans [flux-power-automate.md](flux-power-automate.md).
4. Verifier les roles et droits Dataverse avec au moins deux utilisateurs de test.
5. Clarifier les colonnes `sqms_nouvellecolonne`, definir l'echeance d'inspection et preparer des donnees fictives.
