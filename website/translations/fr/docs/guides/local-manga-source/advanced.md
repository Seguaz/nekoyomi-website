---
title: Édition avancée
titleTemplate: Source locale - Guides
description: Édition avancée des métadonnées des séries locales pour mieux organiser votre bibliothèque.
---

# Édition avancée {#advanced-editing}
Édition avancée des métadonnées des séries locales pour mieux organiser votre bibliothèque.

## Modifier les détails d'une série locale {#editing-local-series-details}

Il est possible d'ajouter des détails aux séries locales.
Comme pour les séries d'autres sources, vous pouvez ajouter des informations sur la série, comme les tags `author`, `artist`, `description` et `genre`.

Pour importer des détails avec votre série locale, vous devez créer un fichier JSON nommé `details.json`.
Il doit être placé dans le dossier de la **série**.
Ce fichier contiendra les détails complets de la série au format `JSON`.
Vous pouvez voir ci-dessous un exemple de construction du fichier.
Une fois le fichier en place, l'application devrait charger les données à la première ouverture de la série, ou vous pouvez tirer vers le bas pour actualiser les détails.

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
Si vous ne voulez pas créer le fichier `details.json` manuellement, vous pouvez utiliser l'application Android [Koguma](https://github.com/ghostbear/koguma/releases/latest) ou [ce site web](https://aniyomi-local.netlify.app/manga)
:::

## Modifier les détails des chapitres {#editing-chapter-details}

De la même manière, les détails de chaque chapitre peuvent être personnalisés avec un fichier JSON.

Pour personnaliser les détails, créez un fichier JSON nommé `chapters.json`.
Il doit être placé dans le dossier de la **série**.
Ce fichier JSON sera structuré comme une liste d'objets JSON.
Chaque objet JSON doit contenir une clé `chapter_number` et, facultativement, une clé `name`, `date_upload` ou `scanlator`.

Voici un exemple :

```json
[
  {
    "chapter_number": 1,
    "name": "Ch 1 - His Name Is...",
    "date_upload": "2022-03-22T00:00:00"
  },
  {
    "chapter_number": 1.5,
    "name": "Ch 1.5 - Genius",
    "scanlator": "TranslatingTeam"
  }
]
```
::: warning Pour information
Comme Nekoyomi utilise la clé `chapter_number` pour faire correspondre les chapitres, l'ordre des objets JSON dans la liste n'a pas d'importance.
:::

## Utiliser une image de couverture personnalisée {#using-a-custom-cover-image}

Il est également possible d'utiliser une image personnalisée comme couverture pour chaque série locale.

Pour cela, il vous suffit de placer le fichier image, qui doit s'appeler `cover.jpg`, à la racine du dossier de la série.
L'application utilisera alors votre image personnalisée dans la liste de la source locale.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
