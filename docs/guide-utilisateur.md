# Guide utilisateur (brouillon)

Ce guide decrit le parcours cible de SmartQMS Automotive. Les libelles et captures d'ecran doivent etre remplaces/confirmes apres verification dans l'application model-driven de l'environnement.

## Agent reception - enregistrer un lot

1. Ouvrir le module SmartQMS confirme comme application de demonstration.
2. Ouvrir la liste des lots qualite et creer un enregistrement.
3. Renseigner un fournisseur et un composant fictifs, le numero de lot, la quantite et les dates disponibles.
4. Enregistrer et verifier que le lot apparait dans la vue attendue.

## Controleur qualite - realiser l'inspection

1. Ouvrir le lot a inspecter et creer une inspection associee.
2. Renseigner le numero, le type, la date et l'inspecteur.
3. Ajouter une ligne par controle et saisir les valeurs attendue, reelle et les tolerances.
4. Enregistrer les resultats et soumettre l'inspection selon le processus configure.
5. Si un resultat echoue, creer une non-conformite reliee au lot et a la ligne; documenter la cause racine et l'action corrective requises.

## Responsable qualite - statuer sur le lot

1. Examiner l'inspection et les non-conformites associees.
2. Approuver ou retourner le dossier pour correction selon le flux effectivement publie.
3. Creer ou completer la decision qualite avec le type, le decideur, la date et la justification.
4. Verifier le statut final du lot et l'evaluation fournisseur.

## Important

- Les roles et permissions proposes dans le [processus metier](processus-metier.md) restent a configurer et tester.
- Les trois flux exportes sont des notifications; ils ne constituent pas encore le circuit d'approbation complet.
- Utiliser exclusivement des enregistrements fictifs.
- Ajouter des captures des ecrans reels une fois le parcours teste; ne pas presenter ce brouillon comme preuve de fonctionnalite.
