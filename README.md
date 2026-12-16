# SmartQMS Automotive

Solution individuelle de gestion de la qualite industrielle et de tracabilite des lots fournisseurs.

> **Important - ecart au sujet de cours :** l'enonce rend Dynamics NAV obligatoire et presente Dataverse comme un bonus. Le cahier des charges SmartQMS v2.0 remplace NAV par Dataverse et utilise une application model-driven. Cette adaptation doit etre validee par l'enseignant; elle ne satisfait pas automatiquement l'exigence NAV.

## Objectif

Suivre un lot de composants depuis sa reception jusqu'a la decision qualite : inspection, enregistrement des resultats, declaration de non-conformite, approbation et suivi de la qualite fournisseur.

## Architecture cible

```mermaid
flowchart LR
    U["Reception / Controle qualite / Responsable qualite"] --> APP["Dynamics 365 model-driven app"]
    APP <--> DV["Microsoft Dataverse"]
    DV --> F1["Approbation d'inspection"]
    DV --> F2["Notification de non-conformite"]
    T["Planification quotidienne"] --> F3["Suivi des inspections en retard"]
    F1 --> DV
    F2 --> M["Courriel ou Teams"]
    F3 --> M
```

La version 1.0.0.4 contient une solution Dataverse managed, des tables personnalisees, deux modules d'application, des workflows classiques et trois definitions JSON de flux cloud Power Automate. La copie preparee pour publication remplace les destinataires personnels par des adresses reservees `.invalid`; configure des destinataires de test apres import et avant activation.

## Etat de l'existant

- 8 tables metier personnalisees : fournisseur, composant, lot qualite, inspection, ligne d'inspection, non-conformite, decision qualite et evaluation fournisseur.
- 2 modules d'application model-driven : `SmartQMS Automotive` et `SmartQMS 2`.
- L'export inclut 28 formulaires systeme et 98 vues/requetes enregistrees (comptage global du XML).
- 2 workflows classiques : une regle sur les non-conformites et un processus metier (BPF) de lot.
- Le BPF de lot exporte ne montre qu'une etape avec le numero du lot.
- La version 1.0.0.4 inclut 3 flux de notification : non-conformite, alerte de non-conformite critique et notification de decision qualite.
- Le flux d'approbation, le flux planifie, la gestion explicite des erreurs et les tests des flux restent a realiser ou a verifier.
- Aucun jeu de donnees de demonstration, rapport, video ou presentation n'a ete trouve.

Le detail verifiable, les ecarts et les limites sont dans [l'etat de l'existant](docs/etat-existant.md).

## Structure du depot fournie

```text
README.md
docs/
  source/                 # Enonce et cahier des charges d'origine
  diagrams/               # Diagramme de cas d'utilisation
  guide-utilisateur.md
  etat-existant.md
  modele-donnees.md
  processus-metier.md
  flux-power-automate.md
  installation-et-tests.md
dataverse/
  solution/                # ZIP managed 1.0.0.4 a importer
  source/                  # Export Dataverse extrait
powerapps/                 # Documentation de l'application model-driven
powerautomate/
  flows/                   # Les 3 definitions JSON exportees
rapport/                   # Source LaTeX du rapport; PDF a generer
presentation/              # A completer avec le support de soutenance
archive/
  SmartQMSAutomotive_1_0_0_3/
  conception-nav-anterieure/
```

La version 1.0.3 et son export extrait sont conserves dans `archive/`; ils ne sont pas la version a importer.

## Documentation

- [Etat de l'existant et matrice des exigences](docs/etat-existant.md)
- [Modele de donnees Dataverse](docs/modele-donnees.md)
- [Processus metier et roles proposes](docs/processus-metier.md)
- [Guide utilisateur (brouillon)](docs/guide-utilisateur.md)
- [Specifications des trois flux Power Automate](docs/flux-power-automate.md)
- [Import, demonstration et tests](docs/installation-et-tests.md)
- [Diagramme de cas d'utilisation](docs/diagrams/smartqms_use_case_diagram.png)

## Import de la solution

Le paquet public a importer est [SmartQMSAutomotive_1_0_0_4_managed_public.zip](dataverse/solution/SmartQMSAutomotive_1_0_0_4_managed_public.zip). L'archive originale 1.0.0.4, qui contenait des adresses personnelles, est conservee uniquement en local et exclue par `.gitignore`. Les trois flux exportes sont aussi copies dans [powerautomate/flows](powerautomate/flows). Voir [les instructions d'import et de verification](docs/installation-et-tests.md). Ne pas utiliser de donnees reelles ou confidentielles.

## Comptes et roles de demonstration

Aucun compte de demonstration ni nom de role exploitable n'est fourni dans l'export. Creer les comptes dans l'environnement de test, leur attribuer des roles Dataverse adaptes et utiliser exclusivement des donnees fictives. Ne jamais versionner de mot de passe, jeton ou identifiant secret.

## References externes

- [Tabler Icons](https://tabler.io/icons), utilise par l'ancien diagramme ER HTML archive (charge via jsDelivr).
