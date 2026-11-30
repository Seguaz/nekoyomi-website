---
title: Backups
titleTemplate: Anleitungen
description: Backups helfen dir, deine Bibliothek nicht zu verlieren, falls etwas passiert.
---

# Backups {#backups}

Backups in **Nekoyomi** sind zwischen verschiedenen Versionen der App kompatibel.

::: tip So erstellst du ein Backup
1. Gehe zu <nav to="data-and-storage">.
1. Wähle **Datensicherung erstellen** und lege einen Speicherort dafür fest.

![Sichern und Wiederherstellen](/docs/guides/backups/backup.light.webp#light =414x194)

![Sichern und Wiederherstellen](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Allgemeines zu Backups {#general-backup-details}

### Was ist in einem Backup enthalten? {#what-s-included-in-a-backup}
- **Titel** (Anime, Manga und Romane)
- **Kategorien**, einschließlich Romankategorien
- **Gesehene Episoden / Gelesene Kapitel** von Titeln in der Bibliothek
- Zähler für **Wie oft geschaut / Wie oft gelesen**
- **Tracking-Einstellungen**
- **Wiedergabe-/Leseverlauf**
- **Serieninformationen**
  - Autor, Zeichner, Datum der Aufnahme in die Bibliothek, gewählter Leser, Lesedauer usw.
- Verwendete **Erweiterungen**
- **Einstellungen**, darunter App-Einstellungen und quellenspezifische Einstellungen

### Was ist NICHT in einem Backup enthalten? {#what-s-not-included-in-a-backup}
- **Wiedergabe-/Leseverlauf** von Titeln, die NICHT in der Bibliothek sind
- **Heruntergeladene** Episoden/Kapitel, einschließlich Episoden/Kapitel der [lokalen Quelle](/docs/faq/browse/local-source.md)
- **Eigene Cover**

## Ein Backup wiederherstellen {#restoring-a-backup}
Ein Backup kannst du über die Einstellungen unter „Daten und Speicher“ wiederherstellen.

Damit die Wiederherstellung reibungslos klappt, denke an Folgendes:

1. Melde dich bei den Tracking-Diensten an, die du zuvor genutzt hast.
1. Lade alle Erweiterungen herunter, die in deinem Backup verwendet werden.

Bevor der Import des ausgewählten Backups beginnt, erinnert dich die App daran.

### Downloads auf eine neue Installation übertragen {#transferring-downloads-to-a-new-installation}
Du kannst heruntergeladene Episoden/Kapitel von einer **Nekoyomi**-Version auf eine andere übertragen,
indem du den Download-Speicherort richtig angibst.

## Empfehlungen für Backups {#suggestions-for-backups}

### Automatische Backups aktivieren {#enabling-automatic-backups}
Es wird dringend empfohlen, automatische Backups zu aktivieren, damit du bei Problemen alles wiederherstellen kannst.

::: tip So aktivierst du automatische Backups
1. Gehe zu <nav to="data-and-storage">.
1. Lege unter **Automatische Sicherungshäufigkeit** fest, wie oft automatische Backups erstellt werden sollen.
So kannst du dich auch von schwerwiegenden Ausfällen erholen.

![Automatische Backups](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Automatische Backups](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Backups mit externen Cloud-Diensten synchronisieren {#syncing-backups-with-external-cloud-services}
Eine geräteübergreifende Synchronisierung gibt es in **Nekoyomi** derzeit nicht, du kannst aber
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
verwenden, um Backup-Dateien mit den folgenden Schritten automatisch mit Drive zu synchronisieren:

1. Installiere die App über den Link oben
2. Aktiviere [automatische Backups](/docs/guides/backups#enabling-automatic-backups) und lege die gewünschte Häufigkeit und den Speicherort fest.
3. Lade das neueste Backup von Google Drive herunter und stelle es auf einem beliebigen Gerät wieder her

Wer sich mit [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
oder [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) auskennt, kann die automatische Synchronisierung der Backups auf ähnliche Weise einrichten.

## Zusätzliche Informationen zu Forks {#additional-information-for-forks}

::: warning
Dieser Abschnitt behandelt einige zusätzliche Details zu Forks (alternativen Versionen der App).
:::

**Nekoyomi**, **Aniyomi**, **Mihon** und die meisten ihrer Forks unterstützen das Format `.tachibk`/`.proto.gz`, um deine Bibliothek zu sichern und wiederherzustellen.

Außerdem haben einige Forks bestimmte Einschränkungen bei der Wiederherstellung von Backups:

- Alle Forks haben fork-spezifische Einstellungen und Änderungen, die in Backups gespeichert sein können.
  Solche Einstellungen werden in **Nekoyomi** nicht wiederhergestellt und gehen beim Erstellen eines neuen Backups verloren.
- Romane und Romankategorien sind eine Funktion von **Nekoyomi**, daher können andere Apps sie nicht als Romane wiederherstellen.

Behalte diese Einschränkungen im Hinterkopf, wenn du mit Backups verschiedener **Aniyomi**- und **Mihon**-Forks arbeitest.
