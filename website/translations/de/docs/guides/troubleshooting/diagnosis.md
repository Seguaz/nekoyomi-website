---
title: Diagnose
titleTemplate: Fehlerbehebung - Anleitungen
description: Probleme mit einer Quelle oder der App? Folge diesen Schritten, um Fehler einzugrenzen und Lösungen zu finden.
---

# Diagnose {#diagnosis}

Probleme mit einer Quelle oder der App?
Folge diesen Schritten, um Fehler einzugrenzen und Lösungen zu finden.

## Erste Diagnose {#primary-diagnosis}

1. **Erweiterungen aktualisieren**: Prüfe <nav to="extensions"> auf Updates; es sollten keine ausstehenden Updates vorhanden sein.
1. **App aktualisieren**: Gehe zu <nav to="about"> und tippe auf **Nach Updates suchen**.
1. **Serie manuell aktualisieren**: Ziehe nach unten, um problematische Serien manuell zu aktualisieren.
1. **Andere Serien testen**: Probiere andere Serien aus derselben Quelle aus.
1. **WebView aktualisieren**: Stelle sicher, dass dein WebView auf dem neuesten Stand ist.
1. **Öffentliches WebView**: Versuche, die Serie im öffentlichen WebView zu öffnen. Warte bei Bedarf auf das CAPTCHA oder den Cloudflare-Schutz.
1. **Verbindung wechseln**: Wechsle das Netzwerk (WLAN, mobile Daten, VPN) und prüfe, ob sich deine IP geändert hat.
1. **Gemeinsame Prüfung**: Lass andere versuchen, den Fehler nachzustellen.
1. **Status der Quelle**: Überprüfe den Status der Quelle in einem Browser.
1. **Schaltfläche „Erneut versuchen“**: Suche auf der Seite der Serie nach einer Schaltfläche zum erneuten Versuchen.
1. **Erweiterte Einstellungen**: Probiere unter <nav to="advanced"> diese Optionen aus:
   - Kapitel- und Folgen-Zwischenspeicher leeren
   - Cookies löschen
   - Datenbank leeren
   - DNS over HTTPS
1. **Download-Probleme**: Lösche die Warteschlange und starte die Downloads erneut.
1. **Nekoyomi neu starten**: Beende die App erzwungen und öffne sie erneut.

Wenn eine dieser Lösungen hilft, gehe zu [Individuelles Problem](#personalized-issue).
Wenn nicht nur du betroffen bist, gehe zu [Weit verbreitetes Problem](#widespread-issue).

Wenn keine dieser Lösungen hilft, frag auf unserem [Discord-Server](https://discord.gg/ZAUadQD5EM) nach.

Sieh zuerst in den Discord-Kanälen nach, ob dein Problem bereits bekannt ist.
Gib deine App-Version sowie die Quelle, den Anime und die Folge mit dem Problem an, falls es noch nicht aufgeführt ist.

::: tip Ein Erweiterungs-Update kann dein Problem beheben
Warte auf ein Erweiterungs-Update oder suche danach, falls du das noch nicht getan hast.
Für Updates gibt es keine Zeitangaben.
:::

## Individuelles Problem {#personalized-issue}
Wenn nur du ein Problem hast, stößt du möglicherweise auf [Cloudflare](/docs/guides/troubleshooting/#cloudflare)-Schutz, eine IP-Sperre oder andere Gegenmaßnahmen, die Website-Betreiber gegen Programme wie **Nekoyomi** einsetzen.

**So vermeidest du künftige Probleme:**
- Verzichte bei dieser Quelle auf Downloads.
- Verringere die Anzahl der Serien aus dieser Quelle in deiner Bibliothek.

::: warning
Dies sind allgemeine Richtlinien, da jede Website ihre eigenen, nicht offengelegten Grenzen und Auslöser hat.
:::

## Weit verbreitetes Problem {#widespread-issue}
Wenn alle ein Problem haben, kann es an der Erweiterung oder der App liegen:

1. Sieh dir die [offenen Issues](https://github.com/Seguaz/Nekoyomi/issues) an.
2. Sieh dir die [geschlossenen Issues](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed) an, falls das Problem bereits behoben, aber noch nicht veröffentlicht wurde.
3. Wenn du nichts findest, erstelle ein neues Issue.

::: warning
Wenn die Website selbst Probleme hat, hilft nur Geduld, bis sie wieder funktioniert.
:::
