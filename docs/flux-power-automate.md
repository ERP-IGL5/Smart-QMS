# Flux Power Automate

La solution 1.0.0.4 contient trois definitions de flux JSON dans le ZIP managed (`dataverse/source/Workflows/`); elles sont copiees pour consultation dans `powerautomate/flows/`. La version preparee pour publication remplace les destinataires personnels par des placeholders `.invalid`. Ce sont des flux declenches par Dataverse qui envoient des courriels. L'export ne suffit pas a prouver qu'ils sont actifs ou fonctionnels dans un environnement.

## Flux presents dans la version 1.0.0.4

| Fichier / nom | Declencheur et condition exportes | Action exportee | Points a verifier |
|---|---|---|---|
| `SQMS_Flow_01_New_Nonconformity_Notification` | Webhook Dataverse sur `sqms_sqmsnonconformity` (`message=1`); condition severite differente de `Critical` | Courriel haute importance avec ID, severite, description et date de creation | Confirmer l'evenement associe au code `1`; comparer la valeur de choix numerique/formatee plutot qu'une chaine si necessaire; remplacer les destinataires statiques |
| `PA_02_Critical_NC_Alert` | Webhook Dataverse sur `sqms_sqmsnonconformity` (`message=4`); condition severite egale a `Critical` | Courriel haute importance d'alerte critique | Confirmer l'evenement associe au code `4` et la valeur exacte du choix; remplacer le destinataire statique |
| `PA_03_Quality_Decision_Notification` | Webhook Dataverse sur `sqms_sqmsqualitydecision` (`message=4`); condition statut egal a `Approved ` | Courriel de test au contenu statique | Verifier l'evenement et le choix; supprimer l'espace final apres `Approved`; remplacer le contenu et le destinataire de test |

Les trois definitions referencent les connecteurs Dataverse et Office 365 Outlook. Les conditions emploient des libelles textuels (`Critical`, `Approved `) sur des colonnes de choix; valider dans l'environnement la representation renvoyee par le declencheur avant de conclure que les conditions passent. Le numero `message` est conserve ici tel qu'exporte et doit etre confirme dans la configuration du declencheur.

## Ecarts aux exigences du cours

- **Approbation :** aucun des trois flux n'utilise une action d'approbation ou un circuit « start and wait for an approval ».
- **Flux planifie :** les trois declencheurs exportes sont des webhooks Dataverse; aucun declencheur de recurrence n'est present.
- **Erreurs :** les JSON ne montrent pas de scopes Catch/Finally, de traitement `run after` personnalise ni de notification d'echec.
- **Variables et boucles :** aucune variable ni boucle n'apparait dans les actions exportees.
- **Tests :** les fichiers ne fournissent pas d'historique d'execution; les flux, conditions, connexions et destinataires doivent etre testes.
- **Destinataires :** les destinataires de la copie publique sont des placeholders; les remplacer par des comptes fictifs/de test et une configuration maintenable apres import.

## Mise en conformite recommandee

1. **Quality Inspection Approval** — declencher lorsqu'une inspection est soumise; envoyer une approbation au responsable qualite; ecrire la decision et le commentaire dans Dataverse; notifier le controleur apres acceptation ou refus.
2. **Supplier Non-Conformity Notification** — conserver les notifications de NC, en corrigeant la condition de severite et en utilisant un destinataire configurable de test. Les deux flux NC existants peuvent etre fusionnes ou gardes separes, mais documenter les deux cas.
3. **Overdue Inspection Monitoring** — recurrence quotidienne; lister les inspections ouvertes echues et notifier le responsable. Le schema exporte ne contient pas de date d'echeance explicite : ajouter/configurer ce champ ou faire approuver une regle de delai avant de l'activer.

La liste ci-dessus est une cible de mise en conformite, pas la description de flux deja inclus. Le nombre minimum est trois; il est acceptable de garder les deux alertes NC separees et d'ajouter un flux d'approbation et un flux planifie.

## Controle de livraison

Pour chaque flux, verifier le declencheur, les colonnes surveillees, les valeurs de choix, l'idempotence, les connexions et le statut actif dans l'environnement. Ajouter une gestion d'erreur avec `run after` et notifier explicitement le proprietaire en cas d'echec. Executer et consigner les cas d'approbation/refus, severite critique/non critique, statut approuve, absence de destinataire, erreur de connecteur et inspection echue. Ne pas versionner de secrets ou de connexions personnelles.
