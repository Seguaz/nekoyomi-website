---
title: Source locale
titleTemplate: Guides
description: Pour les utilisateurs qui souhaitent télécharger et organiser leurs propres médias.
---

# Source locale {#local-source}

Si vous aimez télécharger et organiser vos médias, vous voudrez savoir comment gérer vos propres séries dans Nekoyomi.

::: warning
Cette page aborde certaines fonctionnalités avancées.
:::

## Importer depuis l'application {#importing-from-the-app}

Le moyen le plus simple d'ajouter des séries est de les importer depuis **Nekoyomi** lui-même, sans gestionnaire de fichiers.

1. Ouvrez <nav to="sources"> et appuyez sur **Source locale**.
1. Appuyez sur le bouton **Importer** dans la barre d'outils.
1. Saisissez un titre pour la série.
1. Appuyez sur **Ajouter des fichiers** ou **Ajouter un dossier** et choisissez ce que vous voulez importer. Les sous-dossiers de chapitres sont conservés comme chapitres.
1. Confirmez, et la série apparaît dans la source locale.

**Nekoyomi** copie les fichiers dans son dossier `local`, vos fichiers d'origine ne sont donc pas modifiés.

::: tip Supprimer des séries locales
Appuyez longuement sur une série dans la source locale et choisissez **Supprimer de la source locale** pour la retirer avec ses fichiers copiés.
Si vous importez à nouveau le même titre plus tard, il repart de zéro.
:::

::: tip Light novels
Pour les romans en texte au format `.epub`, utilisez plutôt la **Source locale de romans**. Consultez le [guide des light novels](/docs/guides/novels#local-novels).
:::

## Créer des séries locales {#creating-local-series}

1. Dans l'emplacement que vous avez défini comme emplacement de stockage (par exemple `/Nekoyomi/`), il devrait y avoir un dossier `local`. Placez-y des séries correctement structurées (par exemple `/Nekoyomi/local/`).

    > Si vous ajoutez des séries dans des dossiers, il est recommandé d'ajouter un fichier nommé `.nomedia` dans le dossier local pour que les images n'apparaissent pas dans la galerie.

1. Vous devriez maintenant pouvoir accéder aux séries dans <nav to="sources">, sous **Source locale**.

Si vous ajoutez d'autres chapitres, vous devrez actualiser manuellement la liste des chapitres (en tirant la liste vers le bas).

Les formats de chapitre pris en charge sont les dossiers contenant des images (comme `.jpg`, `.png`, etc.) ou les fichiers d'archive (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` et `EPUB`).
Pour lire des light novels au format `.epub` sous forme de texte, utilisez plutôt la [Source locale de romans](/docs/guides/local-novel-source/).
Attendez-vous toutefois à de meilleures performances avec les dossiers et les fichiers `ZIP`/`CBZ`.

Notez qu'un dossier ou un fichier d'archive unique est traité comme un seul chapitre. Par exemple, Nekoyomi ne divisera pas automatiquement un fichier `EPUB` contenant plusieurs chapitres en chapitres distincts dans l'application.

### Structure des dossiers {#folder-structure}

Nekoyomi exige une structure de dossiers précise pour que les séries locales soient correctement traitées.
Les séries locales sont lues depuis le dossier `local`.
Chaque série doit avoir un dossier `Series` et un dossier `Chapter`.
Les images vont ensuite dans le dossier du chapitre.
Voir ci-dessous pour plus d'informations sur les fichiers d'archive.
Vous pouvez vous référer à l'exemple suivant :

:::info Exemple
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
    <span class="folder root">[votre emplacement de stockage]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">[le titre de la série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Nekoyomi verra trois chapitres dans une même série.
Le chemin du dossier contenant les images doit inclure à la fois le titre de la série et le nom du chapitre (comme ci-dessus).

### Fichiers d'archive {#archive-files}

Les fichiers d'archive comme `ZIP`/`CBZ` sont pris en charge, mais pas la structure de dossiers à l'intérieur.
Tous les dossiers contenus dans le fichier d'archive sont ignorés.
Vous devez placer l'archive dans le dossier `Series`, et son nom deviendra le titre du `Chapter`.
Toutes les images de l'archive, quelle que soit la structure des dossiers, deviendront les pages de ce chapitre.

#### Exemple {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
    <span class="folder root">[votre emplacement de stockage]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">[le titre de la série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Fichier" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
