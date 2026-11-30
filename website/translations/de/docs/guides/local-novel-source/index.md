---
title: Lokale Romanquelle
titleTemplate: Anleitungen
description: Lies deine eigenen Light Novels im EPUB-Format in Nekoyomi mit der lokalen Romanquelle.
---

# Lokale Romanquelle {#local-novel-source}

Wenn du Light Novels als `.epub`-Dateien hast, kannst du sie in **Nekoyomi** mit der **Lokalen Romanquelle** lesen.
Sie landen in deiner Romanbibliothek, in „Neues“ und im Verlauf und werden im [Textleser](/docs/guides/novels#reading) geöffnet.

## Import aus der App {#importing-from-the-app}

Am einfachsten fügst du Romane hinzu, indem du sie direkt in **Nekoyomi** importierst, ganz ohne Dateimanager.

1. Öffne den Tab **Romanquellen** unter <nav to="main_browse"> und tippe auf **Lokale Romanquelle**.
1. Tippe in der Symbolleiste auf die Schaltfläche **Importieren**.
1. Gib einen Titel für den Roman ein.
1. Tippe auf **Dateien hinzufügen** oder **Ordner hinzufügen** und wähle deine `.epub`-Dateien aus. Andere Dateitypen werden übersprungen.
1. Tippe auf **Importieren**, und der Roman erscheint in der lokalen Romanquelle.

**Nekoyomi** kopiert die Dateien in seinen Ordner `localnovel`, deine Originaldateien bleiben also unangetastet.
Um später weitere Bände hinzuzufügen, importiere sie unter demselben Titel.

::: tip Lokale Romane löschen
Halte einen Roman in der lokalen Romanquelle gedrückt und wähle **Aus lokaler Quelle löschen**, um ihn samt den kopierten Dateien zu entfernen.
:::

## Lokale Romane erstellen {#creating-local-novels}

1. An deinem Speicherort (z. B. `/Nekoyomi/`) sollte sich ein Ordner `localnovel` befinden. Lege deine Romane darin ab (z. B. `/Nekoyomi/localnovel/`).
1. Jetzt solltest du im Tab **Romanquellen** unter <nav to="main_browse"> in der **Lokalen Romanquelle** auf die Romane zugreifen können.

Wenn du später weitere Dateien hinzufügst, ziehe die Kapitelliste nach unten, um sie zu aktualisieren.

Das unterstützte Format ist `.epub`.

### Ordnerstruktur {#folder-structure}

Jeder Roman braucht einen eigenen Ordner innerhalb von `localnovel`. Der Ordnername ist der Titel des Romans.
Jede `.epub`-Datei darin ist ein Kapitel, du kannst also eine Datei pro Band haben.
Die Kapitel werden anhand ihrer Dateinamen nummeriert.

:::info Beispiel
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
    <span class="folder root">[dein Speicherort]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">[der Titel des Romans]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Datei" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Datei" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Cover und Details {#covers-and-details}

- **Cover:** Ein Bild namens `cover` (z. B. `cover.jpg`) im Ordner des Romans wird als Cover verwendet. Ohne ein solches Bild verwendet **Nekoyomi** das erste Bild der ersten `.epub`-Datei und speichert es als `cover.jpg`.
- **Autor und Beschreibung:** Sie werden aus den `.epub`-Dateien gelesen.
- **Kapitelnamen:** Jedes Kapitel übernimmt den Titel, der in seiner `.epub`-Datei gespeichert ist.

Um die Details selbst festzulegen, füge dem Ordner des Romans eine Datei `details.json` hinzu (und eine Datei `chapters.json` für die Kapitelnamen), wie in der [Anleitung zur erweiterten Bearbeitung](/docs/guides/local-manga-source/advanced) erklärt. Für Romane funktioniert das genauso.

::: tip
Eine `.epub`-Datei, die hauptsächlich aus Bildern besteht (etwa ein Manga-Band), wird im Manga-Leser statt im Textleser geöffnet.
Lokale Romane können nicht heruntergeladen werden, da sie sich bereits auf deinem Gerät befinden.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
