---
title: Downloads
titleTemplate: Häufig gestellte Fragen
description: Häufig gestellte Fragen zu Downloads.
---

# Downloads {#downloads}
Häufig gestellte Fragen zu Downloads.

## Wie lade ich mehrere Kapitel/Episoden oder Serien gleichzeitig herunter? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
Die App unterstützt keine parallelen Downloads aus einer einzelnen Quelle, um mögliche IP-Sperren durch zu viele Anfragen zu vermeiden.
Das kann zwar die Geschwindigkeit beeinträchtigen, ist aber besser, als eine Quelle unzugänglich zu machen.

Beachte, dass Nekoyomi aus bis zu fünf verschiedenen Quellen parallel herunterlädt.

## Warum sind meine Downloads mittendrin stehen geblieben? {#why-did-my-downloads-stop-midway}
Downloads, die mittendrin stoppen, können mit Problemen bei der Netzwerkverbindung oder mit der Quelle zusammenhängen.
**Nekoyomi** benachrichtigt dich über Fehler, die bei Downloadversuchen auftreten.

Wenn die Verbindung abbricht, werden Downloads pausiert und von selbst fortgesetzt, sobald die Verbindung wieder da ist.

## Wie sehe ich, wie viel Speicherplatz meine Downloads belegen? {#how-can-i-see-how-much-space-my-downloads-use}
Aktiviere **Downloadgröße anzeigen** unter <nav to="appearance">, um in der Liste die Größe jedes heruntergeladenen Kapitels bzw. jeder heruntergeladenen Episode auf dem Speicher zu sehen.

## Warum sehe ich meine Downloads nicht? {#why-can-t-i-see-my-downloads}
Dass Downloads nicht erkannt werden, kann mehrere Gründe haben:

* Der Download-Speicherort ist nicht zugänglich.
  > Stelle sicher, dass die SD-Karte richtig erkannt wird, falls du eine verwendest.
* Der Name der Quelle hat sich geändert.
  > Benenne den Ordner der Quelle so um, dass er dem neuen Namen entspricht.
* Der Serientitel wurde von der Quelle geändert.
  > Passe den Ordnernamen an den neuen Titel an.
* Die App hat Dateien, die du selbst verschoben hast, nicht bemerkt.
  > Gehe zu <nav to="data-and-storage"> und tippe auf **Downloads neu indizieren**.

## Kann ich Romane herunterladen? {#can-i-download-novels}
Ja. Romankapitel aus Erweiterungen lassen sich herunterladen und offline im Textleser lesen.
Sie erscheinen im Tab **Manga** der Download-Warteschlange. Sie werden als Text gespeichert, daher gilt **Als CBZ-Archiv speichern** für sie nicht.

## Wie verwalte ich laufende Downloads? {#how-do-i-manage-what-s-downloading}
Gehe zu <nav to="download-queue">, um die Downloads in der Warteschlange zu verwalten.

Brich alle Elemente ab, indem du auf die **Überlauf**-Schaltfläche neben einem Kapitel einer Serie oder oben rechts tippst.

Um die Warteschlange neu zu ordnen, halte das `=`-Symbol neben einem Element gedrückt und ziehe es.

## Kann ich sowohl den internen Speicher als auch eine externe SD-Karte verwenden? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Nein, du musst dich für einen einzigen Speicherort entscheiden. Der interne Speicher ist schneller als externe SD-Karten.

## Warum enthält die Fotogalerie meines Geräts Vorschaubilder und Episoden von Serien? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
**Nekoyomi** verhindert in der Regel standardmäßig mit einer `.nomedia`-Datei, dass Bilder/Videos von Serien in deinen Downloads in der Fotogalerie deines Geräts erscheinen.
In manchen Fällen funktioniert das jedoch nicht wie vorgesehen.

Eine schnelle Lösung ist, die `.nomedia`-Datei selbst zu erstellen, sie genau so zu benennen und in deinen Download-Ordner zu legen. Betrifft das Problem die lokale Quelle, lege die `.nomedia`-Datei in den jeweiligen lokalen Ordner.
