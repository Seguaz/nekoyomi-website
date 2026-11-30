---
title: Lokale Anime-Quelle
titleTemplate: Anleitungen
description: Für Nutzer, die ihre eigenen Medien herunterladen und organisieren möchten.
---

# Lokale Anime-Quelle {#local-anime-source}

Wenn du deine Medien gerne selbst herunterlädst und organisierst, erfährst du hier, wie du deine eigenen Anime in Nekoyomi verwaltest.

::: warning
Diese Seite behandelt einige fortgeschrittene Funktionen.
:::

## Import aus der App {#importing-from-the-app}

Am einfachsten fügst du Anime hinzu, indem du sie direkt in **Nekoyomi** importierst, ganz ohne Dateimanager.

1. Öffne <nav to="sources"> und tippe auf **Lokale Anime-Quelle**.
1. Tippe in der Symbolleiste auf die Schaltfläche **Importieren**.
1. Gib einen Titel für den Anime ein.
1. Tippe auf **Dateien hinzufügen** oder **Ordner hinzufügen** und wähle aus, was du importieren möchtest. Videos in Unterordnern pro Episode werden als Episoden importiert.
1. Bestätige, und der Anime erscheint in der lokalen Anime-Quelle.

**Nekoyomi** kopiert die Dateien in seinen Ordner `localanime`, deine Originaldateien bleiben also unangetastet.

::: tip Lokale Anime löschen
Halte einen Anime in der lokalen Anime-Quelle gedrückt und wähle **Aus lokaler Quelle löschen**, um ihn samt den kopierten Dateien zu entfernen.
Wenn du denselben Titel später erneut importierst, beginnt er von vorn.
:::

## Lokale Serien erstellen {#creating-local-series}

1. An dem Ort, den du als Speicherort festgelegt hast (z. B. `/Nekoyomi/`), sollte sich ein Ordner `localanime` befinden. Lege korrekt strukturierte Serien darin ab (z. B. `/Nekoyomi/localanime/`).

    > Wenn du Serien in Ordnern hinzufügst, empfiehlt es sich, im lokalen Ordner eine Datei namens `.nomedia` anzulegen, damit Bilder und Videos nicht in der Galerie erscheinen.

1. Jetzt solltest du unter <nav to="sources"> in der **Lokalen Anime-Quelle** auf die Serien zugreifen können.

Wenn du weitere Episoden hinzufügst, musst du die Episodenliste manuell aktualisieren (indem du die Liste nach unten ziehst).

Unterstützte Episodenformate sind die Videodateien `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` und `.flv`.

### Ordnerstruktur {#folder-structure}

Nekoyomi benötigt eine bestimmte Ordnerstruktur, damit lokale Serien korrekt verarbeitet werden.
Lokale Anime werden aus dem Ordner `localanime` gelesen.
Jede Serie braucht einen eigenen `Anime`-Ordner.
Die Videos kommen dann in diesen Anime-Ordner.
Weitere Informationen zu Archivdateien findest du unten.
Du kannst dich an folgendem Beispiel orientieren:

:::info Beispiel
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
    <span class="folder root">[dein Speicherort]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Ordner" class="tree-icon icon-folder">
      <span class="folder main">[der Titel des Anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Datei" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Video" class="tree-icon icon-video">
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
