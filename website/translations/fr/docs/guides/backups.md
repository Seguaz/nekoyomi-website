---
title: Sauvegardes
titleTemplate: Guides
description: Les sauvegardes vous évitent de perdre votre bibliothèque en cas de problème.
---

# Sauvegardes {#backups}

Les sauvegardes de **Nekoyomi** sont compatibles entre les différentes versions de l'application.

::: tip Comment créer une sauvegarde
1. Allez dans <nav to="data-and-storage">.
1. Sélectionnez **Créer une sauvegarde** et choisissez un emplacement où l'enregistrer.

![Sauvegarde et restauration](/docs/guides/backups/backup.light.webp#light =414x194)

![Sauvegarde et restauration](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Informations générales sur les sauvegardes {#general-backup-details}

### Que contient une sauvegarde ? {#what-s-included-in-a-backup}
- **Titres** (animés, mangas et romans)
- **Catégories**, y compris les catégories de romans
- **Épisodes vus / chapitres lus** des titres de la bibliothèque
- Compteurs **Nombre de visionnages / Nombre de lectures**
- **Paramètres de suivi**
- **Historique de visionnage/lecture**
- **Informations sur les séries**
  - Auteur, artiste, date d'ajout à la bibliothèque, lecteur sélectionné, durée de lecture, etc.
- **Extensions** utilisées
- **Paramètres**, y compris ceux de l'application et ceux propres à chaque source

### Que ne contient PAS une sauvegarde ? {#what-s-not-included-in-a-backup}
- **Historique de visionnage/lecture** des titres qui ne sont PAS dans la bibliothèque
- Épisodes/chapitres **téléchargés**, y compris ceux de la [source locale](/docs/faq/browse/local-source.md)
- **Couvertures personnalisées**

## Restaurer une sauvegarde {#restoring-a-backup}
Vous pouvez restaurer une sauvegarde depuis les paramètres « Données et stockage ».

Pour que la restauration se passe sans problème, pensez à :

1. Vous connecter aux services de suivi que vous utilisiez auparavant.
1. Télécharger toutes les extensions utilisées dans votre sauvegarde.

Avant de commencer l'importation de la sauvegarde sélectionnée, l'application vous rappellera ces points.

### Transférer les téléchargements vers une nouvelle installation {#transferring-downloads-to-a-new-installation}
Vous pouvez transférer les épisodes/chapitres de séries téléchargés d'une version de **Nekoyomi** à une autre
en indiquant correctement l'emplacement de téléchargement.

## Conseils pour les sauvegardes {#suggestions-for-backups}

### Activer les sauvegardes automatiques {#enabling-automatic-backups}
Il est vivement recommandé d'activer les sauvegardes automatiques pour pouvoir tout récupérer en cas de problème.

::: tip Comment activer les sauvegardes automatiques
1. Allez dans <nav to="data-and-storage">.
1. Définissez une **Fréquence de sauvegarde** pour programmer des sauvegardes automatiques.
Ainsi, vous pourrez vous remettre de défaillances graves.

![Sauvegardes automatiques](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Sauvegardes automatiques](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Synchroniser les sauvegardes avec des services cloud externes {#syncing-backups-with-external-cloud-services}
La synchronisation entre appareils n'est pas disponible pour le moment dans **Nekoyomi**, mais vous pouvez utiliser
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
pour synchroniser automatiquement vos fichiers de sauvegarde avec Drive en suivant ces étapes :

1. Installez l'application depuis le lien ci-dessus
2. Activez les [sauvegardes automatiques](/docs/guides/backups#enabling-automatic-backups) et réglez la fréquence et l'emplacement de stockage souhaités.
3. Téléchargez la dernière sauvegarde depuis Google Drive et restaurez-la sur n'importe lequel de vos appareils

Si vous connaissez [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
ou [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm), vous pouvez configurer de la même manière la synchronisation automatique de vos sauvegardes.

## Informations supplémentaires sur les forks {#additional-information-for-forks}

::: warning
Cette section aborde quelques détails supplémentaires concernant les forks (versions alternatives de l'application).
:::

**Nekoyomi**, **Aniyomi**, **Mihon** et la plupart de leurs forks prennent en charge le format `.tachibk`/`.proto.gz` pour sauvegarder/restaurer votre bibliothèque.

Par ailleurs, certains forks présentent des limitations particulières concernant la restauration des sauvegardes :

- Tous les forks ont des paramètres et des modifications qui leur sont propres et qui peuvent être enregistrés dans les sauvegardes.
  Ces paramètres ne sont pas restaurés dans **Nekoyomi** et seront perdus lors de la création d'une nouvelle sauvegarde.
- Les romans et les catégories de romans sont une fonctionnalité de **Nekoyomi** : les autres applications ne peuvent donc pas les restaurer en tant que romans.

Tenez compte de ces limitations lorsque vous manipulez des sauvegardes entre différents forks d'**Aniyomi** et de **Mihon**.
