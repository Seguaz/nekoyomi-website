---
title: Erweiterte Bearbeitung
titleTemplate: Lokale Quelle - Anleitungen
description: Erweiterte Bearbeitung der Metadaten lokaler Serien für eine bessere Organisation der Bibliothek.
---

# Erweiterte Bearbeitung {#advanced-editing}
Erweiterte Bearbeitung der Metadaten lokaler Serien für eine bessere Organisation der Bibliothek.

## Details lokaler Serien bearbeiten {#editing-local-series-details}

Du kannst lokalen Serien Details hinzufügen.
Wie bei Serien aus anderen Quellen fügst du Informationen zur Serie hinzu, etwa `author`, `artist`, `description` und `genre`-Tags.

Um Details zusammen mit deinen lokalen Serien zu importieren, musst du eine JSON-Datei mit dem Namen `details.json` erstellen.
Sie muss im **Series**-Ordner liegen.
Diese Datei enthält die erweiterten Details zur Serie im `JSON`-Format.
Im Beispiel unten siehst du, wie die Datei aufgebaut wird.
Sobald die Datei vorhanden ist, sollte die App die Daten beim ersten Öffnen der Serie laden, oder du ziehst nach unten, um die Details zu aktualisieren.

Du kannst das folgende Beispiel kopieren und die Details nach Bedarf anpassen:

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
Wenn du die Datei `details.json` nicht von Hand erstellen möchtest, kannst du die Android-App [Koguma](https://github.com/ghostbear/koguma/releases/latest) oder [diese Website](https://aniyomi-local.netlify.app/manga) verwenden
:::

## Kapiteldetails bearbeiten {#editing-chapter-details}

Ebenso lassen sich die Details jedes Kapitels mit einer JSON-Datei anpassen.

Erstelle dazu eine JSON-Datei mit dem Namen `chapters.json`.
Sie muss im **Series**-Ordner liegen.
Diese JSON-Datei besteht aus einer Liste von JSON-Objekten.
Jedes JSON-Objekt muss einen Schlüssel `chapter_number` und optional einen Schlüssel `name`, `date_upload` oder `scanlator` enthalten.

Ein Beispiel:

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
::: warning Zur Information
Da Nekoyomi die Kapitel anhand des Schlüssels `chapter_number` zuordnet, spielt die Reihenfolge der JSON-Objekte in der Liste keine Rolle.
:::

## Ein eigenes Coverbild verwenden {#using-a-custom-cover-image}

Du kannst für jede lokale Serie auch ein eigenes Bild als Cover verwenden.

Dazu musst du nur die Bilddatei, die `cover.jpg` heißen muss, im Stammverzeichnis des Serienordners ablegen.
Die App verwendet dann dein eigenes Bild in der Liste der lokalen Quelle.

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
