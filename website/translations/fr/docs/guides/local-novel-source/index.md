---
title: Source locale de romans
titleTemplate: Guides
description: Lisez vos propres light novels au format EPUB dans Nekoyomi avec la source locale de romans.
---

# Source locale de romans {#local-novel-source}

Si vous avez des light novels sous forme de fichiers `.epub`, vous pouvez les lire dans **Nekoyomi** avec la **Source locale de romans**.
Ils vont dans votre bibliothèque, vos mises à jour et votre historique de romans, et ils s'ouvrent dans le [lecteur de texte](/docs/guides/novels#reading).

## Importer depuis l'application {#importing-from-the-app}

Le moyen le plus simple d'ajouter des romans est de les importer depuis **Nekoyomi** lui-même, sans gestionnaire de fichiers.

1. Ouvrez l'onglet **Sources de romans** dans <nav to="main_browse"> et appuyez sur **Source locale de romans**.
1. Appuyez sur le bouton **Importer** dans la barre d'outils.
1. Saisissez un titre pour le roman.
1. Appuyez sur **Ajouter des fichiers** ou **Ajouter un dossier** et choisissez vos fichiers `.epub`. Les autres types de fichiers sont ignorés.
1. Appuyez sur **Importer**, et le roman apparaît dans la source locale de romans.

**Nekoyomi** copie les fichiers dans son dossier `localnovel`, vos fichiers d'origine ne sont donc pas modifiés.
Pour ajouter d'autres volumes plus tard, importez-les avec le même titre.

::: tip Supprimer des romans locaux
Appuyez longuement sur un roman dans la source locale de romans et choisissez **Supprimer de la source locale** pour le retirer avec ses fichiers copiés.
:::

## Créer des romans locaux {#creating-local-novels}

1. Dans votre emplacement de stockage (par exemple `/Nekoyomi/`), il devrait y avoir un dossier `localnovel`. Placez-y vos romans (par exemple `/Nekoyomi/localnovel/`).
1. Vous devriez maintenant pouvoir accéder aux romans dans l'onglet **Sources de romans** de <nav to="main_browse">, sous **Source locale de romans**.

Si vous ajoutez d'autres fichiers plus tard, tirez la liste des chapitres vers le bas pour l'actualiser.

Le format pris en charge est `.epub`.

### Structure des dossiers {#folder-structure}

Chaque roman a besoin de son propre dossier dans `localnovel`. Le nom du dossier est le titre du roman.
Chaque fichier `.epub` qu'il contient correspond à un chapitre, vous pouvez donc avoir un fichier par volume.
Les chapitres sont numérotés d'après le nom de leurs fichiers.

:::info Exemple
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
    <span class="folder root">[votre emplacement de stockage]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">[le titre du roman]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Fichier" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Fichier" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Couvertures et détails {#covers-and-details}

- **Couverture :** une image nommée `cover` (par exemple `cover.jpg`) dans le dossier du roman est utilisée comme couverture. S'il n'y en a pas, **Nekoyomi** utilise la première image du premier `.epub` et l'enregistre sous le nom `cover.jpg`.
- **Auteur et description :** ils sont lus à partir des fichiers `.epub`.
- **Noms des chapitres :** chaque chapitre prend le titre enregistré dans son `.epub`.

Pour définir vous-même les détails, ajoutez un fichier `details.json` dans le dossier du roman (et un fichier `chapters.json` pour les noms des chapitres), comme expliqué dans le [guide d'édition avancée](/docs/guides/local-manga-source/advanced). Cela fonctionne de la même façon pour les romans.

::: tip
Un `.epub` composé principalement d'images (comme un volume de manga) s'ouvre dans le lecteur de mangas au lieu du lecteur de texte.
Les romans locaux ne peuvent pas être téléchargés, puisqu'ils sont déjà sur votre appareil.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
