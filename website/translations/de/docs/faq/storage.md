---
title: Speicher
titleTemplate: Häufig gestellte Fragen
description: Speicherberechtigungen verstehen.
---

# Speicherort {#storage-location}

Nekoyomi verwaltet mehrere Dinge an einem ausgewählten Speicherort, darunter automatische Backups, Kapitel-Downloads und die lokale Quelle.

So sieht die Ordnerstruktur aus:

:::info Beispiel
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
    <span class="folder root">[dein gewählter Speicherort]</span>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Datei" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Datei" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder dynamic">Quellenname (LANG)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
                <span class="folder dynamic">Animetitel</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Video" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
                <span class="folder dynamic">Serientitel</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder dynamic">Animetitel</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder dynamic">Anderer Animetitel</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder dynamic">Serientitel</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder dynamic">Anderer Serientitel</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder dynamic">Romantitel</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Datei" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Datei" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Schriftdatei" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Schriftdatei" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Skriptdatei" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Skript-Konfigurationsdatei" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Die Präfixe der Backup-Dateinamen sind für die App eindeutig, um mögliche Konflikte zwischen Forks zu vermeiden.

## Migration von v0.14.x oder älter {#migrating-from-v0-14-x-or-earlier}

Wenn du bisher die Standardspeicherorte verwendet hast, wähle einfach den vorhandenen Ordner `Nekoyomi` aus.

::: warning
Wenn du bereits einen Ordner `downloads` hast, solltest du dessen übergeordneten Ordner auswählen (falls zutreffend; wähle nicht das Stammverzeichnis deines Speichers) oder deine Downloads an einen neuen Ort verschieben.

Beachte im obigen Beispiel, dass `downloads` ein Ordner _innerhalb_ des festgelegten Speicherorts ist und die einzelnen Quellenordner sich _innerhalb_ dieses `downloads`-Ordners befinden.
:::

Wenn du deinen Speicherort ändern musst oder Dateien außerhalb der App verschoben hast, musst du die App eventuell zwingen, die Dateien erneut zu prüfen. Gehe dazu zu <nav to="data-and-storage"> (oder <nav to="advanced">) und tippe auf **Downloads neu indizieren**.

# Scoped Storage {#scoped-storage}

Seit Android 11 müssen die meisten Apps [Scoped Storage](https://developer.android.com/about/versions/11/privacy/storage) verwenden, was die Sicherheit für Nutzer verbessert, da Apps nicht mehr alles auf dem Gerät lesen können.

Die Einführung von **Scoped Storage** wirkt sich auf verschiedene speicherbezogene Funktionen in **Nekoyomi** aus.
Diese Funktionen können durch die systembedingte Latenz von **Scoped Storage** langsamer werden, wie [hier](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/) ausführlich erläutert wird.

Das kann Vorgänge wie das Löschen von Kapiteln, die Ladezeiten der Bibliothek, den Zugriff auf lokale Dateien wie Downloads oder die lokale Quelle und mehr betreffen. Wie immer gilt: Wenn dir die Latenz wichtig ist, ist der interne Speicher einer SD-Karte vorzuziehen.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
