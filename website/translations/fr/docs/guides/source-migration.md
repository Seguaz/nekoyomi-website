---
title: Migration de source
titleTemplate: Guides
description: La migration consiste à déplacer des séries d'une source à une autre sans perdre votre progression.
---

# Migration de source {#source-migration}
La migration consiste à déplacer des séries d'une source à une autre sans perdre votre progression. Elle sert le plus souvent lorsqu'une source n'est plus accessible ou qu'une autre source est plus à jour.

::: warning
Assurez-vous de toujours avoir une sauvegarde en cas d'imprévu.
:::

::: danger
Les épisodes/chapitres téléchargés ne sont pas transférés lors des migrations.

Les migrations de séries contenant des épisodes/chapitres téléchargés peuvent laisser ces téléchargements derrière elles.
Vous devrez les supprimer manuellement avec un gestionnaire de fichiers.
:::

## Guide de migration {#migration-guide}

::::tabs
==Nekoyomi
### Migrer depuis une série {#migrating-from-series}

1. Appuyez sur une **série** de votre bibliothèque.
1. Appuyez sur **Plus d'options** -> **Migrer**.
    > **Nekoyomi** lancera une recherche globale dans toutes les sources que vous avez installées et activées.
1. Sélectionnez les **sources** dans lesquelles vous souhaitez chercher et vers lesquelles vous souhaitez migrer, puis appuyez sur la flèche en bas à droite.
1. Attendez que la série soit trouvée, sélectionnez _terminé_ en haut à droite, et c'est fini.

    > Si une série n'est pas trouvée ou si ce n'est pas la bonne, vous pouvez la rechercher manuellement en appuyant sur Plus d'options -> **Rechercher manuellement**

### Migrer depuis une source {#migrating-from-source}

1. Appuyez sur Explorer dans la barre de navigation inférieure.
1. Ouvrez l'onglet **Migrer les animés**, **Migrer les mangas** ou **Migrer les romans** en haut.
1. Sélectionnez la **source** _depuis_ laquelle vous souhaitez migrer.
1. Appuyez sur la **série** que vous souhaitez migrer _depuis_ cette **source**.

    > **Nekoyomi** lancera une recherche globale dans toutes les sources que vous avez installées et activées.
1. Sélectionnez la **source** _vers_ laquelle vous souhaitez migrer en appuyant sur la miniature de la **série**.
1. Choisissez les données que vous voulez transférer, et c'est fini.

### Migrer plusieurs séries à la fois {#migrating-several-series-at-once}

1. Appuyez sur Explorer dans la barre de navigation inférieure et ouvrez l'onglet **Migrer les animés**, **Migrer les mangas** ou **Migrer les romans**.
1. Sélectionnez la **source** _depuis_ laquelle vous souhaitez migrer.
1. Appuyez longuement sur une **série** pour commencer la sélection, puis appuyez sur les autres séries que vous voulez migrer (ou utilisez **Tout sélectionner**).
1. Appuyez sur la flèche **Migrer** dans la barre d'outils. **Nekoyomi** recherche chaque série dans vos sources et affiche la meilleure correspondance trouvée.
1. Vérifiez les résultats. Appuyez sur le menu <nav to="overflow"> de n'importe quelle carte pour choisir manuellement une autre correspondance ou pour ignorer cette série.
1. Appuyez sur **Tout migrer**.
1. Dans **Sélectionner les données à inclure**, choisissez ce que vous voulez transférer (comme **Chapitres** ou **Épisodes**, **Catégories** et **Couverture personnalisée**) et s'il faut **Supprimer le(s) téléchargement(s)** de l'ancienne série.
1. Appuyez sur **Migrer** pour remplacer l'ancienne série, ou sur **Copier** pour conserver les deux.

::::

## Priorité des sources {#source-priority}

Vous pouvez choisir l'ordre dans lequel les sources sont recherchées lors d'une migration.

1. Sur un écran de migration, ouvrez **Priorité des sources**.
1. Faites glisser vos sources préférées vers le haut. Les correspondances y sont recherchées en premier, puis dans les autres.
1. Décochez une source pour l'ignorer, et utilisez les puces de langue pour n'afficher que les sources d'une langue donnée.

Le même ordre est utilisé par le [changement automatique de source](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) du lecteur vidéo.

::: tip
La migration respecte les types de contenu : les romans ne sont associés qu'à des sources de romans, et les mangas qu'à des sources de mangas.
:::
