---
title: Stockage
titleTemplate: Foire aux questions
description: Comprendre les autorisations de stockage.
---

# Emplacement de stockage {#storage-location}

Nekoyomi gère plusieurs éléments dans l'emplacement de stockage sélectionné, notamment les sauvegardes automatiques, les téléchargements de chapitres et la source locale.

Voici la structure des dossiers :

:::info Exemple
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
    <span class="folder root">[l'emplacement de stockage que vous avez sélectionné]</span>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Fichier" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Fichier" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder dynamic">Nom de la source (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
                <span class="folder dynamic">Titre de l'animé</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
                <span class="folder dynamic">Titre de la série</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder dynamic">Titre de l'animé</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder dynamic">Titre d'un autre animé</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Vidéo" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder dynamic">Titre de la série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder dynamic">Titre d'une autre série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Fichier compressé" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder dynamic">Titre du roman</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Fichier" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Fichier" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Fichier de police" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Fichier de police" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Fichier de script" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Dossier" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Fichier de configuration de script" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Les préfixes des noms de fichiers de sauvegarde sont propres à l'application, afin d'éviter d'éventuels conflits entre forks.

## Migrer depuis la v0.14.x ou une version antérieure {#migrating-from-v0-14-x-or-earlier}

Si vous utilisiez auparavant les emplacements par défaut, sélectionnez simplement le dossier `Nekoyomi` existant.

::: warning
Si vous avez déjà un dossier `downloads`, vous devez sélectionner son dossier parent (le cas échéant ; évitez de choisir la racine de votre stockage) ou déplacer vos téléchargements vers un nouvel emplacement.

Remarquez, dans l'exemple illustré ci-dessus, que `downloads` est un dossier situé _dans_ l'emplacement défini, et que les dossiers de chaque source se trouvent _dans_ ce dossier `downloads`.
:::

Si vous devez changer d'emplacement de stockage ou si vous avez déplacé des fichiers en dehors de l'application, vous devrez peut-être forcer l'application à vérifier de nouveau les fichiers en allant dans <nav to="data-and-storage"> (ou <nav to="advanced">) et en appuyant sur **Réindexe les téléchargements**.

# Stockage délimité {#scoped-storage}

Depuis Android 11, la plupart des applications sont tenues d'utiliser le [stockage délimité](https://developer.android.com/about/versions/11/privacy/storage), qui renforce la sécurité des utilisateurs en empêchant les applications de lire tout le contenu de l'appareil.

L'arrivée du **stockage délimité** affecte diverses fonctions de **Nekoyomi** liées au stockage.
Ces fonctions peuvent devenir plus lentes en raison de la latence inhérente au **stockage délimité**, comme expliqué en détail [ici](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Cela peut affecter des tâches comme la suppression de chapitres, le temps de chargement de la bibliothèque, l'accès aux fichiers locaux comme les téléchargements ou la source locale, et plus encore. Comme toujours, si la latence vous préoccupe, il est recommandé d'utiliser le stockage interne plutôt qu'une carte SD.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
