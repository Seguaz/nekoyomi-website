---
title: Lokale Quelle
titleTemplate: Anleitungen
description: Für Nutzer, die ihre eigenen Medien herunterladen und organisieren möchten.
---

# Lokale Quelle {#local-source}

Wenn du deine Medien gerne selbst herunterlädst und organisierst, erfährst du hier, wie du deine eigenen Serien in Nekoyomi verwaltest.

::: warning
Diese Seite behandelt einige fortgeschrittene Funktionen.
:::

## Import aus der App {#importing-from-the-app}

Am einfachsten fügst du Serien hinzu, indem du sie direkt in **Nekoyomi** importierst, ganz ohne Dateimanager.

1. Öffne <nav to="sources"> und tippe auf **Lokale Quelle**.
1. Tippe in der Symbolleiste auf die Schaltfläche **Importieren**.
1. Gib einen Titel für die Serie ein.
1. Tippe auf **Dateien hinzufügen** oder **Ordner hinzufügen** und wähle aus, was du importieren möchtest. Kapitel-Unterordner bleiben als Kapitel erhalten.
1. Bestätige, und die Serie erscheint in der lokalen Quelle.

**Nekoyomi** kopiert die Dateien in seinen Ordner `local`, deine Originaldateien bleiben also unangetastet.

::: tip Lokale Serien löschen
Halte eine Serie in der lokalen Quelle gedrückt und wähle **Aus lokaler Quelle löschen**, um sie samt den kopierten Dateien zu entfernen.
Wenn du denselben Titel später erneut importierst, beginnt er von vorn.
:::

::: tip Light Novels
Für Textromane im Format `.epub` verwendest du stattdessen die **Lokale Romanquelle**. Siehe die [Anleitung zu Light Novels](/docs/guides/novels#local-novels).
:::

## Lokale Serien erstellen {#creating-local-series}

1. An dem Ort, den du als Speicherort festgelegt hast (z. B. `/Nekoyomi/`), sollte sich ein Ordner `local` befinden. Lege korrekt strukturierte Serien darin ab (z. B. `/Nekoyomi/local/`).

    > Wenn du Serien in Ordnern hinzufügst, empfiehlt es sich, im lokalen Ordner eine Datei namens `.nomedia` anzulegen, damit Bilder nicht in der Galerie erscheinen.

1. Jetzt solltest du unter <nav to="sources"> in der **Lokalen Quelle** auf die Serien zugreifen können.

Wenn du weitere Kapitel hinzufügst, musst du die Kapitelliste manuell aktualisieren (indem du die Liste nach unten ziehst).

Unterstützte Kapitelformate sind Ordner mit Bildern darin (etwa `.jpg`, `.png` usw.) oder Archivdateien (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` und `EPUB`).
Um Light Novels im Format `.epub` als Text zu lesen, verwende stattdessen die [Lokale Romanquelle](/docs/guides/local-novel-source/).
Die beste Leistung erzielst du jedoch mit Verzeichnissen und `ZIP`/`CBZ`.

Beachte, dass ein einzelner Ordner bzw. eine einzelne Archivdatei als ein einziges Kapitel behandelt wird. Nekoyomi teilt zum Beispiel eine `EPUB`-Datei mit mehreren Kapiteln in der App nicht automatisch in einzelne Kapitel auf.

### Ordnerstruktur {#folder-structure}

Nekoyomi benötigt eine bestimmte Ordnerstruktur, damit lokale Serien korrekt verarbeitet werden.
Lokale Serien werden aus dem Ordner `local` gelesen.
Jede Serie braucht einen `Series`-Ordner und einen `Chapter`-Ordner.
Die Bilder kommen dann in den Kapitelordner.
Weitere Informationen zu Archivdateien findest du unten.
Du kannst dich an folgendem Beispiel orientieren:

:::info Beispiel
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
    <span class="folder root">[dein Speicherort]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">[der Titel der Serie]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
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

Nekoyomi erkennt hier drei Kapitel in einer einzigen Serie.
Der Pfad zum Ordner mit den Bildern muss sowohl den Serientitel als auch den Kapitelnamen enthalten (wie oben gezeigt).

### Archivdateien {#archive-files}

Archivdateien wie `ZIP`/`CBZ` werden unterstützt, eine Ordnerstruktur darin jedoch nicht.
Alle Ordner innerhalb der Archivdatei werden ignoriert.
Du musst das Archiv in den `Series`-Ordner legen; sein Name wird dann zum `Chapter`-Titel.
Alle Bilder im Archiv werden unabhängig von der Ordnerstruktur zu Seiten dieses Kapitels.

#### Beispiel {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
    <span class="folder root">[dein Speicherort]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">[der Titel der Serie]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Komprimierte Datei" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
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
