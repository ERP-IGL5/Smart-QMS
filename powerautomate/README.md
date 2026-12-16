# Power Automate

Les trois fichiers de `flows/` sont des copies des definitions JSON incluses dans l'export Dataverse 1.0.0.4, sous `dataverse/source/Workflows/`. Les destinataires personnels ont ete remplaces par des placeholders `.invalid` pour la publication; renseigner des destinataires de test dans l'environnement avant activation. Le paquet managed public reste la source d'import; eviter de modifier une seule copie sans regenerer l'export.

Les trois definitions envoient des notifications declenchees par Dataverse. Le circuit d'approbation, le flux planifie et la gestion d'erreurs restent a implementer et a tester. Les exports d'origine contenaient des destinataires de courriel statiques : ils ont ete remplaces dans les copies publiques par des adresses fictives `.invalid`.

Voir [l'analyse et les ecarts des flux](../docs/flux-power-automate.md).
