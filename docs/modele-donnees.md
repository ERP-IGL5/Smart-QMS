# Modele de donnees Dataverse

Les noms logiques ci-dessous sont releves de `dataverse/source/customizations.xml`. Les noms affiches sont ceux de l'export de solution. Le diagramme Mermaid ci-dessous est la reference pour le modele Dataverse.

Les anciens diagrammes ERD qui incluent des tables standards NAV sont conserves dans `../archive/conception-nav-anterieure/` uniquement pour historique; ils ne representent pas le schema Dataverse courant.

| Table Dataverse | Nom logique | Donnees principales |
|---|---|---|
| SQMS Supplier | `sqms_sqmssupplier` | Code, nom, adresse, pays, email, telephone, statut et notation qualite |
| SQMS Component | `sqms_sqmscomponent` | Code, description, categorie, criticite, specification, unite et statut |
| SQMS Quality Lot | `sqms_sqmsqualitylot` | Numero, fournisseur, composant, reference de lot, quantite, dates de reception/fabrication/peremption et statut |
| SQMS Inspection Header | `sqms_sqmsinspectionheader` | Numero, lot, date, type, inspecteur, statut et commentaires |
| SQMS Inspection Line | `sqms_sqmsinspectionline` | Controle, inspection, valeurs attendue/reelle, tolerances, resultat et commentaires |
| SQMS Nonconformity | `sqms_sqmsnonconformity` | Numero, lot, ligne d'inspection, description, severite, cause racine, action corrective et statut |
| SQMS Quality Decision | `sqms_sqmsqualitydecision` | Numero, lot, type, statut, date, decideur, justification et conditions |
| SQMS Supplier Quality | `sqms_sqmssupplierquality` | Fournisseur, periode, nombre de lots, rejets, taux de defaut et score qualite |

## Relations relevees

Les colonnes de type lookup exportees etablissent les liens suivants :

```mermaid
erDiagram
    SQMS_SUPPLIER ||--o{ SQMS_QUALITY_LOT : fournit
    SQMS_COMPONENT ||--o{ SQMS_QUALITY_LOT : concerne
    SQMS_QUALITY_LOT ||--o{ SQMS_INSPECTION_HEADER : controle
    SQMS_INSPECTION_HEADER ||--o{ SQMS_INSPECTION_LINE : detaille
    SQMS_INSPECTION_LINE ||--o{ SQMS_NONCONFORMITY : detecte
    SQMS_QUALITY_LOT ||--o{ SQMS_NONCONFORMITY : concerne
    SQMS_QUALITY_LOT ||--o{ SQMS_QUALITY_DECISION : recoit
    SQMS_SUPPLIER ||--o{ SQMS_SUPPLIER_QUALITY : evalue
```

Le diagramme represente les references de lookup relevees dans les tables, pas les contraintes de suppression ni les comportements de relation Dataverse. Les cardinalites et regles de cascade doivent etre confirmees dans l'environnement.

## Regles et points de controle

- La regle classique exportee rend `sqms_rootcause` obligatoire lorsque la severite `sqms_severity` de la non-conformite vaut 3. Verifier le libelle de l'option correspondante dans Dataverse avant de presenter ce seuil comme « critique ».
- Un BPF est associe a la table des lots. L'export XAML n'expose qu'une etape avec le numero du lot; le cycle complet d'inspection et de decision reste a demontrer par les formulaires et relations.
- Les colonnes `sqms_nouvellecolonne` ne doivent pas etre utilisees dans les ecrans de demonstration avant clarification.
- Le champ de date d'inspection n'est pas un champ d'echeance. Une echeance explicite ou une regle metier documentee est necessaire pour le suivi des retards.
