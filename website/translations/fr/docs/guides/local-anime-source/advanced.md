---
title: Édition avancée
titleTemplate: Source locale d'animés - Guides
description: Édition avancée des métadonnées des animés locaux pour mieux organiser votre bibliothèque.
---

# Édition avancée {#advanced-editing}
Édition avancée des métadonnées des animés locaux pour mieux organiser votre bibliothèque.

## Modifier les détails d'un animé local {#editing-local-anime-details}

Il est possible d'ajouter des détails aux animés locaux.
Comme pour les animés d'autres sources, vous pouvez ajouter des informations sur la série, comme les tags `author`, `artist`, `description` et `genre`.

Pour importer des détails avec votre animé local, vous devez créer un fichier JSON nommé `details.json`.
Il doit être placé dans le dossier de l'**animé**.
Ce fichier contiendra les détails complets de la série au format `JSON`.
Vous pouvez voir ci-dessous un exemple de construction du fichier.
Une fois le fichier en place, l'application devrait charger les données à la première ouverture de l'animé, ou vous pouvez tirer vers le bas pour actualiser les détails.

Vous pouvez copier l'exemple suivant et modifier les détails selon vos besoins :

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
Si vous ne voulez pas créer le fichier `details.json` manuellement, vous pouvez utiliser [ce site web](https://aniyomi-local.netlify.app)
:::

## Modifier les détails des épisodes {#editing-episode-details}

De la même manière, les détails de chaque épisode peuvent être personnalisés avec un fichier JSON.

Pour personnaliser les détails, créez un fichier JSON nommé `episodes.json`.
Il doit être placé dans le dossier de l'**animé**.
Ce fichier JSON sera structuré comme une liste d'objets JSON.
Chaque objet JSON doit contenir une clé `episode_number` et, facultativement, une clé `name`, `date_upload` ou `scanlator`.

Voici un exemple :

```json
[
  {
    "episode_number": 1,
    "name": "Ep 1 - Good vs. Evil",
    "date_upload": "2023-01-26T00:00:00"
  },
  {
    "episode_number": 1.5,
    "name": "Ep 1.5 - Inori",
    "scanlator": "Ending"
  }
]
```
::: warning Pour information
Comme Nekoyomi utilise la clé `episode_number` pour faire correspondre les épisodes, l'ordre des objets JSON dans la liste n'a pas d'importance.
:::

## Utiliser une image de couverture personnalisée {#using-a-custom-cover-image}

Il est également possible d'utiliser une image personnalisée comme couverture pour chaque série locale.

Pour cela, il vous suffit de placer le fichier image, qui doit s'appeler `cover.jpg`, à la racine du dossier de l'animé.
L'application utilisera alors votre image personnalisée dans la liste de la source locale d'animés.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
