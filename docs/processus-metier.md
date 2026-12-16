# Processus metier et roles proposes

## Objectif et perimetre

Tracer les lots de composants recus de fournisseurs fictifs, documenter les controles qualite, traiter les ecarts et conserver une decision justifiee sur chaque lot.

## Roles de demonstration

Les roles ci-dessous sont une proposition fonctionnelle, pas des roles deja confirmes dans l'export :

| Role propose | Responsabilites |
|---|---|
| Agent reception | Cree le lot, renseigne le fournisseur, le composant, la quantite et les dates de reception |
| Controleur qualite | Cree l'inspection, saisit les lignes de controle et signale les non-conformites |
| Responsable qualite | Examine les resultats, approuve ou rejette l'inspection et consigne la decision finale |

Configurer les permissions dans Dataverse. La securite ne doit pas reposer uniquement sur le masquage de commandes dans l'application.

## Parcours nominal et exceptions

Le [diagramme de cas d'utilisation](diagrams/smartqms_use_case_diagram.png) accompagne ce parcours. Les roles et fonctions du diagramme sont a harmoniser avec les roles finalement configurés dans Dataverse.

```mermaid
flowchart TD
    A["Reception : creer le lot"] --> B["Assigner une inspection"]
    B --> C["Controleur : saisir les controles"]
    C --> D{"Resultats conformes ?"}
    D -- Oui --> E["Soumettre l'inspection"]
    D -- Non --> F["Creer une non-conformite"]
    F --> G["Documenter cause racine et action corrective"]
    G --> E
    E --> H{"Approbation du responsable qualite"}
    H -- Refus --> I["Retour pour correction / recontrole"]
    I --> C
    H -- Approbation --> J["Enregistrer la decision qualite"]
    J --> K["Cloturer le lot et mettre a jour le suivi fournisseur"]
```

## Regles de gestion a valider

1. Un lot doit etre rattache a un fournisseur et a un composant avant d'etre soumis au controle.
2. Une inspection conserve son lot, son inspecteur, sa date et ses lignes de controle.
3. Un resultat non conforme doit permettre de declarer une non-conformite reliee au lot et, si applicable, a la ligne de controle.
4. Une non-conformite de severite la plus haute exige une cause racine. L'export actuel compare l'option `3`; verifier sa signification dans l'environnement.
5. La decision finale est saisie par un responsable qualite et comprend type, date et justification.
6. La mise en quarantaine et la liberation d'un lot doivent etre explicites dans le statut du lot et reservees au role autorise.
7. Les donnees de fournisseur, les noms et les adresses de courriel de demonstration sont fictifs.

Les libelles exacts des statuts et des options doivent etre harmonises avec les jeux d'options Dataverse publies.
