---
title: Politique de confidentialite
---


*Dernière mise à jour : 28 juillet 2026*

HanReader est un lecteur d'EPUB pour apprendre le chinois. Cette page dit exactement ce que
l'application lit, ce qu'elle envoie, et à qui.

Le principe tient en une phrase : **il n'y a pas de serveur HanReader.** L'application ne possède
aucune infrastructure, ne collecte rien, et n'a aucun moyen de voir vos données. Tout ce qui sort de
votre téléphone part vers un service que *vous* avez choisi et sur lequel *vous* avez un compte.

## Ce qui reste sur votre appareil

Par défaut, tout. L'application fonctionne entièrement hors ligne :

- vos livres et articles importés, et leurs couvertures ;
- votre position de lecture dans chaque livre, vos marque-pages, vos étagères ;
- les mots que vous avez touchés ou enregistrés, leur contexte, votre historique de révision ;
- vos réglages de lecture, vos questions personnalisées, votre progression dans une méthode ;
- les dictionnaires embarqués (CFDICT, CC-CEDICT), qui ne demandent jamais le réseau.

Aucune de ces données ne quitte l'appareil tant que vous n'activez pas l'une des deux
fonctionnalités ci-dessous.

## Si vous activez l'assistance par IA

Vous fournissez votre propre clé d'API, chez DeepSeek ou chez Google (Gemini). Quand vous touchez un
mot et demandez une explication, l'application envoie **au fournisseur que vous avez choisi** :

- le mot ou le passage touché ;
- la phrase ou le paragraphe autour, dont vous réglez la longueur dans les Réglages ;
- le texte de la question posée.

Cet envoi va directement de votre téléphone au fournisseur, avec votre clé. L'usage qui en est fait
ensuite relève de la politique de confidentialité de ce fournisseur, pas de celle-ci. Les réponses
sont conservées sur votre appareil pour ne pas être redemandées.

Un interrupteur dans les Réglages coupe tout envoi sans qu'il faille retirer votre clé.

**Votre clé d'API n'est jamais transmise à quiconque d'autre que le fournisseur auquel elle
appartient.** En particulier, elle ne fait jamais partie de la synchronisation décrite ci-dessous —
c'est vérifié par un test automatisé, pas seulement par une intention.

## Si vous activez la synchronisation Google Drive

Vous connectez votre compte Google. L'application crée un dossier nommé **HanReader** dans votre
Drive, visible et ouvrable comme n'importe quel autre, et y dépose :

| Fichier | Contenu |
| --- | --- |
| `state.json` | livres (titres, auteurs, positions), mots, marque-pages, étagères, révisions, questions personnalisées, réglages de lecture |
| `cache.json` | les réponses de l'IA déjà obtenues, plafonnées aux 2 000 plus récentes |
| `books/` | les fichiers EPUB eux-mêmes et leurs couvertures |

Ces fichiers sont dans **votre** Drive, comptés dans **votre** quota, et vous pouvez les ouvrir, les
copier ou les supprimer à tout moment.

### Ce que l'application peut voir de votre Drive

Une seule autorisation est demandée : `drive.file`. Elle donne accès **uniquement aux fichiers que
l'application a elle-même créés**. HanReader ne peut pas lister vos autres dossiers, ni ouvrir vos
documents, ni voir quoi que ce soit qu'il n'a pas déposé lui-même — y compris un fichier que vous
déposeriez vous-même dans le dossier HanReader depuis un ordinateur.

C'est aussi pour cela que déposer un EPUB dans ce dossier depuis un ordinateur ne le fera pas
apparaître dans votre bibliothèque : l'application n'a pas le droit de le voir.

### Ce qui n'est jamais envoyé

- **Vos clés d'API.** Elles sont exclues par une liste blanche : seuls les réglages nommément
  autorisés voyagent, et un réglage ajouté plus tard ne s'y ajoute pas tout seul.
- **Les chemins de fichiers de votre appareil.**
- **Toute autre donnée de votre téléphone** : contacts, position, identifiants publicitaires,
  liste d'applications installées. L'application ne demande aucune de ces permissions.

## Ce que l'application ne fait pas

- Aucune analyse d'audience, aucune télémétrie, aucun rapport de plantage automatique.
- Aucune publicité, aucun traceur, aucun identifiant publicitaire.
- Aucun compte HanReader à créer : il n'existe pas de base d'utilisateurs.
- Aucune vente ni partage de données à des tiers — il n'y a aucune donnée à vendre.

## Reprendre la main

- **Couper la synchronisation** : dans les Réglages, « Déconnecter le compte ». Les données déjà sur
  Drive y restent tant que vous ne les supprimez pas.
- **Retirer l'accès** : sur [myaccount.google.com/permissions](https://myaccount.google.com/permissions),
  révoquez l'accès de HanReader. L'application ne pourra plus rien lire ni écrire.
- **Effacer les données synchronisées** : supprimez le dossier **HanReader** dans votre Drive.
- **Effacer les données locales** : désinstallez l'application, ou videz son stockage dans les
  réglages Android.
- **Effacer les données envoyées à l'IA** : cela dépend de votre fournisseur ; référez-vous à son
  tableau de bord et à sa politique.

## Enfants

L'application ne s'adresse pas aux enfants de moins de 13 ans et ne collecte sciemment aucune donnée
les concernant. Comme elle ne collecte aucune donnée du tout, ce point est sans objet en pratique.

## Modifications

Toute modification de cette page sera datée en haut. L'historique complet est consultable dans le
[dépôt qui l'héberge](https://github.com/thepikbox/hanreader-privacy/commits/main).

## Contact

Pour toute question sur cette politique,
[ouvrez une issue](https://github.com/thepikbox/hanreader-privacy/issues).
