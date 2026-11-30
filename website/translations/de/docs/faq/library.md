---
title: Bibliothek
titleTemplate: Häufig gestellte Fragen
description: Häufig gestellte Fragen zur Bibliothek.
---

# Bibliothek {#library}
Häufig gestellte Fragen zur Bibliothek.

## Warum überspringt die globale Aktualisierung Einträge? {#why-is-global-update-skipping-entries}
Standardmäßig überspringt die App Aktualisierungen für Einträge, die folgende Kriterien erfüllen:

* Sie haben ungesehene Episoden/ungelesene Kapitel
* Sie wurden noch nicht begonnen
* Sie haben den Status „**Abgeschlossen**“
* Es werden noch keine neuen Kapitel erwartet

Diese Regeln gelten nur für automatische Aktualisierungen, nicht für eine Aktualisierung, die du selbst startest.

Diese Strategie vermeidet unnötige Last, die dazu führen könnte, dass Quellen Maßnahmen gegen **Nekoyomi** ergreifen.
Für Einträge, die selten oder gar nicht aktualisiert werden, kannst du Kategorien verwenden und diese von Aktualisierungen ausschließen.

Wir empfehlen, die Standardeinstellungen beizubehalten und ungesehene Episoden beim Schauen bzw. ungelesene Kapitel beim Lesen vorzuziehen.

Wenn du die Benachrichtigung über übersprungene Einträge deaktivieren möchtest, kannst du das unter <nav to="advanced"> und dann **Benachrichtigungen verwalten** tun (dafür ist Android 8 oder höher erforderlich).

## Warum werde ich vor umfangreichen Massenaktualisierungen und -downloads gewarnt? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Eine übermäßige Serverlast kann dazu führen, dass Quellen Maßnahmen gegen **Nekoyomi** ergreifen. Mehr dazu in der vorherigen Frage. Lang laufende Aktualisierungsprüfungen und Downloads können außerdem den Akku deines Geräts belasten.

So kannst du dem entgegenwirken:

* Unterteile deine Bibliothek mit Kategorien („Am Schauen“, „Geplant“, „Abgeschlossen“ usw.).
* Aktualisiere nur die Kategorie „Am Schauen“, indem du zu <nav to="library"> gehst und unter **Globale Aktualisierung** auf **Kategorien** (bzw. **Romankategorien** für Romane) tippst.
* Falls die Warnung bestehen bleibt, erstelle eine neue Kategorie für selten aktualisierte Einträge (etwa monatliche Serien oder pausierte Serien) und richte die globalen Aktualisierungen auf die häufiger aktualisierte Kategorie „Am Schauen“ aus.

## Warum funktionieren die Aktualisierungen der Bibliothek nicht? {#why-aren-t-library-updates-working}
Manche Android-Oberflächen (z. B. **MIUI**) sparen aggressiv Akku und beenden dabei möglicherweise Apps im Hintergrund.

Nimm **Nekoyomi** vom Energiesparen aus, indem du zu <nav to="advanced"> gehst und auf **Akkuverbrauch-Optimierung deaktivieren** tippst.

Falls das nicht hilft, findest du auf [Don't Kill My App](https://dontkillmyapp.com/) Hinweise, wie du bestimmte Energiesparoptionen für dein Gerät deaktivierst.

## Wie sehe ich die Anzahl heruntergeladener Episoden/Kapitel? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Abzeichen lassen sich aktivieren, indem du zu <nav to="main_library"> gehst, dann **Filter** öffnest und auf den Tab **Anzeige** tippst.
Wähle dann unten **Download-Abzeichen** aus.

## Wie fasse ich mehrere Einträge zu einer Serie zusammen? {#how-do-i-group-several-entries-into-one-series}
Halte die Einträge gedrückt, die du gruppieren möchtest, tippe auf **Zu Serie gruppieren** und gib der Serie einen Namen.
Die Serie wird zu einem Ordner mit einem Abzeichen, das die Anzahl anzeigt. Tippe darauf, um ihre Einträge zu sehen.

Über das Menü <nav to="overflow"> des Ordners (oder indem du ihn gedrückt hältst) kannst du ihn umbenennen, ein eigenes Cover oder eine 2×2-Collage festlegen oder die Gruppierung aufheben.

## Wie gruppiere ich meine Bibliothek nach Quelle, Status oder Tag? {#how-do-i-group-my-library-by-source-status-or-tag}
Gehe zu <nav to="main_library">, öffne **Filter** und wähle den Tab **Gruppieren**.
Du kannst nach Quelle, Status, Sprache, Tag oder Tracking-Status gruppieren. Deine Kategorien bleiben unverändert.

## Wie filtere ich meine Bibliothek nach Tags? {#how-do-i-filter-my-library-by-tags}
Gehe zu <nav to="main_library">, öffne **Filter** und klappe den Bereich **Tags** auf.
Tippe einmal auf einen Tag, um nur Einträge mit diesem Tag anzuzeigen, und tippe erneut darauf, um diese Einträge stattdessen auszublenden. Tippe auf **Zurücksetzen**, um alle zu entfernen.

## Wie halte ich Einträge oben in einer Kategorie? {#how-do-i-keep-entries-at-the-top-of-a-category}
Halte die Einträge gedrückt und tippe auf **Anheften**.
Angeheftete Einträge bleiben immer über dem Rest ihrer Kategorie und zeigen ein Pinnwandnadel-Abzeichen.

## Wie sehe ich, wie oft ich etwas geschaut oder gelesen habe? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Jedes Mal, wenn du eine Episode oder ein Kapitel beendest, wird das gezählt, auch erneutes Schauen und Lesen.
Sobald der Zähler über eins liegt, wird er in der Episoden- oder Kapitelliste als `×N` angezeigt.

Du kannst deine Bibliothek auch nach **Wie oft geschaut** oder **Wie oft gelesen** sortieren.

## Kann ich Episoden oder Kapitel als Raster anzeigen? {#can-i-show-episodes-or-chapters-as-a-grid}
Ja. Öffne in einem Eintrag das Menü **Filter** der Episoden- oder Kapitelliste, gehe zum Tab **Anzeige** und aktiviere **Rasteransicht (2 Spalten)**.

## Wie oft kann die Bibliothek automatisch aktualisiert werden? {#how-often-can-the-library-update-automatically}
Lege unter <nav to="library"> im Bereich **Globale Aktualisierung** die Option **Automatische Aktualisierungen** fest.
Das kürzeste Intervall ist alle 12 Stunden, damit die Quellen nicht zu stark belastet werden.

## Kann ich festlegen, zu welcher Uhrzeit die Bibliothek aktualisiert wird? {#can-i-choose-what-time-the-library-updates}
Ja. Lege unter <nav to="library"> im Bereich **Globale Aktualisierung** die Option **Zu einer bestimmten Uhrzeit aktualisieren** fest.
Sie ist für tägliche und längere Aktualisierungsintervalle verfügbar.

## Kann ich zwischen mehreren Geräten synchronisieren? {#can-i-sync-between-multiple-devices}
**Nekoyomi** kann nicht zwischen Geräten synchronisieren.
Nutze die Funktionen zum [Sichern und Wiederherstellen](/docs/guides/backups), einschließlich [automatischer Backups](/docs/guides/backups#enabling-automatic-backups), um die Seriendatenbank und Inhalte auf ein anderes Gerät zu übertragen.

## Wie kann ich doppelte Episoden ignorieren? {#how-can-i-ignore-duplicate-episodes}
Du hast Serien, die von mehreren Gruppen übersetzt werden, sodass Episoden doppelt erscheinen?

Setze ein Lesezeichen bei den unerwünschten Episoden oder markiere sie als gesehen, öffne dann das Menü **Filter**, achte darauf, dass du dich im Tab **Filter** befindest, und tippe dann doppelt auf **Lesezeichen** oder einmal auf **Ungesehen**.

Dadurch werden Episoden mit Lesezeichen bzw. gesehene Episoden ausgeblendet, sodass du sie beim Schauen überspringen kannst.
Stelle sicher, dass [Gefilterte Folgen überspringen](/docs/guides/reader-settings#skip-filtered-chapters) unter <nav to="reader"> im Bereich **Am Schauen** aktiviert ist.

Alternativ kannst du zu einer Quelle ohne Duplikate migrieren.
Ausführliche Anweisungen findest du in der [Anleitung zur Migration](/docs/guides/source-migration).

## Warum sind manche Cover-Vorschaubilder beschädigt oder leer? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Wenn Cover-Vorschaubilder beschädigt, leer oder fehlerhaft erscheinen, liegt das wahrscheinlich an einem unvollständigen Download. Das behebst du, indem du die Cover in den Einstellungen aktualisierst.

Aktualisiere deine Cover unter <nav to="advanced">, indem du auf **Bibliothekscover aktualisieren** tippst.

## Warum wurden einige Episoden als ungesehen markiert? {#why-have-some-episodes-been-marked-as-unwatched}
Wenn bestimmte Episoden einer Serie ohne dein Zutun als ungesehen markiert werden, kann das an geänderten URLs liegen.
**Nekoyomi** erkennt diese Änderungen und behandelt die Episoden als neu.

## Wie pausiere ich den Wiedergabeverlauf? {#how-do-i-pause-watching-history}
Aktiviere den **Inkognito-Modus** über <nav to="incognito-mode">.
Solange er aktiv ist, wird eine Benachrichtigung angezeigt. Tippe darin auf **Inkognito-Modus deaktivieren**, um ihn auszuschalten.

## Kann ich alten Verlauf automatisch löschen? {#can-i-delete-old-history-automatically}
Ja. Stelle unter <nav to="data-and-storage"> bei **Verlauf automatisch löschen, wenn älter als** den gewünschten Zeitraum ein.
Lese- und Wiedergabeverlauf, der älter ist, wird automatisch entfernt.

## Wie lese ich nur heruntergeladene Episoden? {#how-do-i-only-read-downloaded-episodes}
Aktiviere **Nur Heruntergeladenes** über <nav to="downloaded-only">.

## Warum kann ich den Filter „Heruntergeladen“ nicht deaktivieren? {#why-can-t-i-disable-the-downloaded-filter}
Deaktiviere **Nur Heruntergeladenes** über <nav to="downloaded-only">.
