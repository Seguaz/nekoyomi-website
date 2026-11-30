---
title: Fehlerbehebung
titleTemplate: Anleitungen
description: Probleme mit Quellen oder der App? So gehst du bei der Fehlerbehebung vor.
---

# Fehlerbehebung {#troubleshooting}

Probleme mit Quellen oder der App? So gehst du bei der Fehlerbehebung vor.

Sieh dir auch die [Häufig gestellten Fragen](/docs/faq/general) an, um zu erfahren, wie du häufige Probleme löst.

## WebView {#webview}

### Websites über WebView aufrufen {#accessing-websites-via-webview}
Sobald du eine Quelle oder Serie geöffnet hast, gehe zu <nav to="webview"> oder drücke direkt in einer Serie einfach auf das Symbol <nav to="webview-single">.

::: tabs
== Über Stöbern
1. Öffne **Stöbern** in der unteren Navigationsleiste.
2. Tippe auf die gewünschte Quelle.
3. Tippe in der oberen Symbolleiste auf das **WebView**-Symbol.
4. Löse ein **CAPTCHA**, falls eines angezeigt wird.
5. Schließe die Ansicht, indem du oben links auf `X` tippst.
== Über eine Serie
1. Öffne eine Serie.
2. Tippe auf die **WebView**-Symbolschaltfläche.
3. Löse ein **CAPTCHA**, falls eines angezeigt wird.
4. Schließe die Ansicht, indem du oben links auf `X` tippst.
:::

### Cookies und WebView-Daten löschen {#clearing-cookies-and-webview-data}
Damit wird dein **WebView** in einen sauberen Zustand zurückgesetzt, einschließlich aller Anmeldungen.

1. Gehe zu <nav to="advanced">.
1. Tippe auf **Cookies löschen**.
1. Tippe auf **WebView-Daten löschen**.

### WebView aktualisieren {#webview-update}
Um **WebView** zu aktualisieren, musst du herausfinden, welche **WebView**-Implementierung auf deinem Gerät verwendet wird.

Die übliche Standardimplementierung hängt wie folgt von der Android-Version ab:

::: tabs
== Android 10 und höher
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 und niedriger
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** und höher
Wer eine neuere Android-Version nutzt, kann WebView in den [Entwickleroptionen](https://developer.android.com/studio/debug/dev-options) überprüfen und ändern.
:::

::: warning Vorsicht bei nicht standardmäßigem WebView
Die Verwendung eines nicht standardmäßigen **WebView** (wie **Firefox**) kann dazu führen, dass **Nekoyomi** fehlerhaft funktioniert oder abstürzt.

Am besten verwendest du das standardmäßige [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) oder [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare**, ein Anti-Bot-Mechanismus, wird von einigen Quellen verwendet.
Manche Quellen setzen absichtlich einen höheren **Cloudflare**-Schutz ein, um Apps wie **Nekoyomi** abzuschrecken.

### Umgang mit Cloudflare-Schleifen {#dealing-with-cloudflare-looping}
Bestimmte Quellen setzen möglicherweise einen fortgeschritteneren **Cloudflare**-Schutz ein, sodass **WebView** beim Umgehen mit der obigen Lösung ständig neu lädt.
Wenn das passiert, versuche, [die Website über WebView aufzurufen](#accessing-websites-via-webview).

### User-Agent ändern {#changing-your-user-agent}
Ein User-Agent-String übermittelt Websites Informationen über den Anfragenden, was die Bot-Erkennung von **Cloudflare** beeinflussen kann.
Während manche Quellen eigene User-Agent-Strings haben, verlassen sich die meisten auf den Standard der App.

::: info User-Agent ändern
1. Gehe zu <nav to="advanced">.
1. Ersetze den **Standard-User-Agent-Text** durch einen anderen User-Agent-String.
   >    [Hier ist eine Referenzseite](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Du kannst beliebige User-Agent-Strings von der Referenzseite oder aus einer Online-Suche verwenden.
   * Möglicherweise musst du verschiedene User-Agents von unterschiedlichen Geräten, Browsern und/oder Betriebssystemen ausprobieren.
1. Denk nach dem Ändern des User-Agent-Strings daran, die App neu zu starten und in WebView zu prüfen, ob die Verifizierung klappt.
:::

::: tip Haben diese Methoden nicht funktioniert?
Warte, bis die Quelle ihren Schutz lockert, oder wechsle zu anderen Quellen.
:::

## Allgemein {#general}

### Absturz- und Fehlerprotokolle abrufen {#obtaining-crash-error-logs}
Um Abstürze zu untersuchen, gehe zu <nav to="advanced"> und tippe auf **Absturzprotokolle teilen**.

![Absturzprotokolle teilen](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Weitere Protokolle abrufen {#obtaining-more-logs}
Um ungewöhnliches Verhalten der App zu untersuchen, zeichne Geräteprotokolle mit einem [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) auf.

### Probleme bei der Installation der App oder von Erweiterungen {#app-or-extension-installation-issues}
Du hast Probleme beim Installieren von `.apk`-Dateien der App oder von Erweiterungen?
Folge diesen Schritten:

1. Installiere [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) aus dem Google Play Store.
1. Versuche, deine `.apk` über Split APK Installer zu installieren.

::: warning
Split APK Installer wird unter Android 13+ nicht unterstützt
:::

**Split APK Installer** zeigt aussagekräftigere Fehlermeldungen an oder installiert deine `.apk` vielleicht sogar problemlos.
Häufige Fehler sind:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Erscheint dieser Fehler, während du die `.apk` über einen bestehenden Build aus einer anderen Quelle installierst (zum Beispiel einen inoffiziellen Build), stimmen die Signaturen nicht überein.
Du musst deine Daten sichern, die App deinstallieren und sie neu installieren.
:::

::: details `DISPLAY_NAME column is null`
Dieser Fehler weist auf eine beschädigte `.apk` hin.
Lade die `.apk` erneut herunter.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Dieser Fehler deutet darauf hin, dass die `.apk` nicht mit deiner CPU-Architektur kompatibel ist.
Besorge dir die passende Version oder eine universelle `.apk` (d. h. die Option mit der größten Dateigröße auf GitHub).
:::
