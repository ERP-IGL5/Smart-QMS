# Import, demonstration et tests

## Import dans un environnement de test

1. Utiliser un environnement Power Platform de developpement ou d'essai; ne pas importer dans un environnement de production.
2. Ouvrir Power Apps ou le centre d'administration Power Platform et selectionner l'environnement cible.
3. Dans **Solutions**, importer `../dataverse/solution/SmartQMSAutomotive_1_0_0_4_managed_public.zip`, copie publique de la derniere version fournie.
4. Resoudre les dependances signalees par l'assistant d'import. `../dataverse/source/solution.xml` liste des dependances de plateforme d'application; verifier qu'elles sont disponibles dans l'environnement.
5. Publier les personnalisations, ouvrir les deux modules d'application et verifier la navigation vers les huit tables.
6. Attribuer des roles Dataverse a des comptes de test distincts pour reception, controle et approbation. Les noms des deux roles associes aux modules ne sont pas disponibles dans les fichiers.
7. Reconnecter les references Dataverse et Office 365 utilisees par les flux; remplacer les destinataires `.invalid`, puis verifier les options de choix avant activation.
8. Saisir uniquement des donnees fictives et confirmer les operations avec chaque role.

Le fichier `../dataverse/source/customizations.xml` est un element de l'export, pas le paquet d'import a substituer au ZIP managed. Une solution managed est destinee a l'installation; effectuer les modifications dans une solution non geree de developpement puis exporter la version a livrer.

## Scenario de demonstration

1. L'agent reception cree un fournisseur et un composant fictifs, puis enregistre un lot.
2. Le controleur qualite ouvre le lot, cree l'inspection et renseigne plusieurs lignes de controle.
3. Pour un cas non conforme, il cree une NC, documente la cause racine et l'action corrective.
4. Le responsable qualite traite l'approbation et enregistre la decision avec justification.
5. Montrer le statut final du lot, les vues de suivi, les notifications et l'historique disponibles.

Ne presenter comme operationnel que ce qui a ete execute dans l'environnement. La version 1.0.0.4 exporte trois flux de notification, mais l'approbation, la recurrence et la gestion d'erreurs restent a demontrer.

## Tests d'acceptation a consigner

| Test | Resultat attendu |
|---|---|
| Creer et consulter un lot fictif avec fournisseur et composant | Les references et champs obligatoires sont conserves |
| Creer une inspection avec plusieurs lignes de controle | Les lignes sont rattachees a la bonne inspection et au bon lot |
| Declarer une non-conformite de severite 3 sans cause racine | La regle Dataverse exige la cause racine |
| Verifier un courriel de non-conformite critique et non critique | Une seule branche correspond a chaque valeur de severite apres validation des choix |
| Notifier une decision qualite approuvee | Le statut correspond exactement au choix Dataverse, sans espace parasite |
| Approuver et refuser une inspection | Un flux d'approbation affecte le statut et notifie les acteurs |
| Utiliser les comptes des deux roles | Chaque utilisateur ne voit et ne modifie que les donnees autorisees |
| Executer le rappel planifie | Un flux recurrent notifie une seule fois les inspections echues selon l'echeance configuree |
| Simuler un echec de connecteur | L'execution est visible comme en echec et le responsable est averti |
| Utiliser un petit ecran/tablette | Les formulaires et vues restent utilisables |

Conserver pour chaque test : identifiant, date, environnement, role, donnees fictives, resultat attendu, resultat observe, preuve et anomalie. Ne pas declarer un test passe sans execution.

## A completer avant remise

- Validation ecrite de la substitution de Dynamics NAV par Dataverse.
- Correction et test des trois flux exportes; ajout d'un flux d'approbation et d'un flux planifie pour couvrir les exigences manquantes.
- Verification des noms de roles, droits effectifs, vues et formulaires dans l'environnement.
- Guide utilisateur avec captures reelles, rapport PDF, support de presentation et video de 5 a 8 minutes.
- Historique Git regulier et depot organise selon les consignes du cours.
