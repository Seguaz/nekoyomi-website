---
title: Light novels
titleTemplate: Guides
description: Comment ajouter des sources de romans, lire des light novels sous forme de texte et organiser votre bibliothèque de romans dans Nekoyomi.
---

# Light novels {#light-novels}

**Nekoyomi** traite les light novels comme un type de contenu à part entière, aux côtés des animés et des mangas.
Les romans ont une bibliothèque séparée, des catégories séparées et leurs propres sections dans Mises à jour et Historique, et ils s'ouvrent dans un lecteur de texte conçu pour les longues sessions de lecture.

## Afficher l'onglet Romans {#show-the-novels-tab}

Que l'installation soit nouvelle ou existante, l'onglet **Romans** n'apparaît pas par défaut dans la barre inférieure.
Tant que vous ne l'avez pas ajouté, vous pouvez ouvrir la bibliothèque de romans depuis l'onglet <nav to="main_more">.

Pour l'ajouter à la barre inférieure :

1. Allez dans <nav to="appearance"> -> **Style de navigation**.
1. Cochez **Romans** et faites-le glisser à la position souhaitée.

Cela ajoute aussi un sous-onglet **Romans** dans Mises à jour et Historique.

## Ajouter des sources de romans {#add-novel-sources}

Les sources de romans proviennent de dépôts d'extensions de romans, tout comme les sources de mangas et d'animés.

1. Allez dans <nav to="browse"> -> **Repos d'extensions de romans**.
    > Vous pouvez aussi ouvrir l'onglet **Extensions de romans** dans <nav to="main_browse"> et appuyer sur le bouton pour ajouter un dépôt.
1. Collez l'URL du dépôt (elle se termine généralement par `index.min.json`).
1. Ouvrez l'onglet **Extensions de romans** dans <nav to="main_browse"> et installez les extensions souhaitées.
1. Les sources installées apparaissent dans l'onglet **Sources de romans**.

::: warning Format des dépôts
Nekoyomi utilise des dépôts de romans au format **tsundoku / NovelSourcery** (`index.min.json` ou `index.pb`).
Les dépôts conçus pour d'autres applications, comme Mangayomi ou LNReader, utilisent un format différent et ne peuvent pas être ajoutés.
:::

::: tip
L'action **Filtre** des onglets de sources et d'extensions de romans ne liste que les langues des romans.
:::

## Lecture {#reading}

Les romans s'ouvrent automatiquement dans le lecteur de texte.
Faites défiler pour lire une section et balayez pour passer d'une section à l'autre. Les illustrations et les couvertures des chapitres s'affichent dans le texte.
Un chapitre est marqué comme lu lorsque vous atteignez la fin de son texte, et non lorsque vous l'ouvrez.

### Paramètres du lecteur {#reader-settings}

Ouvrez les paramètres du lecteur (le bouton ⚙ du menu du lecteur) pour personnaliser le texte.

Dans l'onglet **Mode de lecture**, vous pouvez modifier :

- **Taille du texte**.
- **Police** : serif, sans ou mono.
- **Interligne** et **Marges**.
- **Justifier le texte**.

Dans l'onglet **Général**, vous pouvez choisir la couleur de fond, notamment **Beige**, un fond chaleureux façon papier avec un texte sépia.

### Défilement automatique {#auto-scroll}

1. Appuyez sur le bouton ▶ **Défilement automatique** dans le menu du lecteur.
1. Réglez la vitesse avec **Vitesse de défilement automatique** dans l'onglet **Mode de lecture** des paramètres du lecteur.

Pendant le défilement automatique, l'écran reste allumé.
Appuyez sur l'écran pour le mettre en pause. Un balayage ne le met en pause qu'un instant, puis il reprend.
À la fin d'un chapitre, il continue dans le suivant, et il s'arrête à la fin du dernier chapitre.

## Téléchargements {#downloads}

Les chapitres de romans peuvent être téléchargés comme les chapitres de mangas, et les chapitres téléchargés peuvent être lus hors ligne.
Ils apparaissent dans l'onglet **Manga** de la file de téléchargement.

## Romans locaux {#local-novels}

Pour lire vos propres fichiers `.epub`, utilisez la **Source locale de romans** dans l'onglet **Sources de romans**.
Vous pouvez les importer depuis l'application ou les placer dans le dossier `localnovel`. Le [guide de la source locale de romans](/docs/guides/local-novel-source/) explique comment faire.

## Organiser vos romans {#organizing-your-novels}

- **Catégories :** les catégories de romans sont séparées de celles des mangas. Gérez-les dans <nav to="categories"> -> **Romans**.
- **Paramètres de la bibliothèque :** les filtres, les filtres par tags, le regroupement, l'épinglage, le nombre de colonnes et les [séries personnalisées](/docs/faq/library#how-do-i-group-several-entries-into-one-series) fonctionnent comme dans la bibliothèque de mangas, mais sont enregistrés séparément.
- **Mises à jour et historique :** les romans ont leur propre sous-onglet **Romans** dans Mises à jour et Historique, affiché quand l'onglet **Romans** est dans votre barre de navigation.
- **Mises à jour de la bibliothèque :** actualiser la bibliothèque de romans ne met à jour que les romans. Pour choisir quelles catégories de romans sont incluses dans les mises à jour automatiques ou exclues de celles-ci, allez dans <nav to="library"> et appuyez sur **Catégories de romans** sous **Mises à jour**.
- **Migration :** utilisez l'onglet **Migrer les romans** dans <nav to="main_browse">. Les romans ne sont associés qu'à des sources de romans.
- **Suivi :** les romans utilisent les mêmes trackers que les mangas. Consultez [Suivi](/docs/guides/tracking#light-novels).
- **Sauvegardes :** les romans et leurs catégories sont inclus dans vos sauvegardes.
