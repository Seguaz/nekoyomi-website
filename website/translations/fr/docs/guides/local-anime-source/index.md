---
title: Source locale d'animés
titleTemplate: Guides
description: Pour les utilisateurs qui souhaitent télécharger et organiser leurs propres médias.
---

# Source locale d'animés {#local-anime-source}

Si vous aimez télécharger et organiser vos médias, vous voudrez savoir comment gérer vos propres animés dans Nekoyomi.

::: warning
Cette page aborde certaines fonctionnalités avancées.
:::

## Importer depuis l'application {#importing-from-the-app}

Le moyen le plus simple d'ajouter des animés est de les importer depuis **Nekoyomi** lui-même, sans gestionnaire de fichiers.

1. Ouvrez <nav to="sources"> et appuyez sur **Source locale d'animés**.
1. Appuyez sur le bouton **Importer** dans la barre d'outils.
1. Saisissez un titre pour l'animé.
1. Appuyez sur **Ajouter des fichiers** ou **Ajouter un dossier** et choisissez ce que vous voulez importer. Les vidéos placées dans des sous-dossiers par épisode sont importées comme des épisodes.
1. Confirmez, et l'animé apparaît dans la source locale d'animés.

**Nekoyomi** copie les fichiers dans son dossier `localanime`, vos fichiers d'origine ne sont donc pas modifiés.

::: tip Supprimer des animés locaux
Appuyez longuement sur un animé dans la source locale d'animés et choisissez **Supprimer de la source locale** pour le retirer avec ses fichiers copiés.
Si vous importez à nouveau le même titre plus tard, il repart de zéro.
:::

## Créer des séries locales {#creating-local-series}

1. Dans l'emplacement que vous avez défini comme emplacement de stockage (par exemple `/Nekoyomi/`), il devrait y avoir un dossier `localanime`. Placez-y des séries correctement structurées (par exemple `/Nekoyomi/localanime/`).

    > Si vous ajoutez des séries dans des dossiers, il est recommandé d'ajouter un fichier nommé `.nomedia` dans le dossier local pour que les images et les vidéos n'apparaissent pas dans la galerie.

1. Vous devriez maintenant pouvoir accéder aux séries dans <nav to="sources">, sous **Source locale d'animés**.

Si vous ajoutez d'autres épisodes, vous devrez actualiser manuellement la liste des épisodes (en tirant la liste vers le bas).

Les formats d'épisode pris en charge sont les fichiers vidéo `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` et `.flv`.

### Structure des dossiers {#folder-structure}

Nekoyomi exige une structure de dossiers précise pour que les séries locales soient correctement traitées.
Les animés locaux sont lus depuis le dossier `localanime`.
Chaque série doit avoir un dossier `Anime`.
Les vidéos vont ensuite dans ce dossier de l'animé.
Voir ci-dessous pour plus d'informations sur les fichiers d'archive.
Vous pouvez vous référer à l'exemple suivant :

:::info Exemple
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
    <span class="folder root">[votre emplacement de stockage]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">[le titre de l'animé]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
