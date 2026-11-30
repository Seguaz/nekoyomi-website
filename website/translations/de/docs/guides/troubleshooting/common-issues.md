---
title: Häufige Probleme
titleTemplate: Fehlerbehebung - Anleitungen
description: Probleme mit einer Quelle oder der App? So gehst du häufige Herausforderungen an.
---

# Häufige Probleme {#common-issues}

Probleme mit einer Quelle oder der App?
So gehst du häufige Herausforderungen an.

## Grundlegende Probleme {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Verlege den Download-Speicherort vorübergehend weg von der SD-Karte, stelle ihn danach wieder zurück und starte die App neu.
* Lange Dateinamen lösen das aus. Der Android-Dateimanager unterstützt keine Namen mit **>255** Zeichen.
  * Falls bekannt, kürze den Datei- oder Ordnernamen am Computer, während die SD-Karte angeschlossen ist.
* Andernfalls lösche den **Nekoyomi**-Downloadordner auf der SD-Karte.

### Speicherprobleme mit Android 11+ {#storage-issues-with-android-11}
In [diesem](/docs/faq/storage) Abschnitt der FAQ erfährst du, wie sich Scoped Storage unter **Android 11+** auf **Nekoyomi** auswirkt und wie du das Problem behebst.

### Langsames Laden {#slow-loading}
Langsame Quellen können an einer langsamen Website, an deiner Internetverbindung oder an Ratenbegrenzungen bzw. IP-Sperren der Quelle liegen.

### Lesen ruckelt {#reading-is-laggy}
* Wird durch übergroße Bilder in Kapiteln verursacht.
* Gib Arbeitsspeicher (RAM) frei.
* Nutze Quellen mit kleineren Bildern.

### App nicht installiert {#app-not-installed}
Siehe den Abschnitt „[App oder Erweiterungen lassen sich nicht installieren](/docs/guides/troubleshooting/#app-or-extension-installation-issues)“.

## Fortgeschrittene Fehler {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Dieser Fehler bedeutet, dass die ausgewählte Quelle durch **Cloudflare** geschützt ist.

Lösungen findest du in der [Cloudflare-Anleitung](/docs/guides/troubleshooting/#cloudflare).
Bleiben die Probleme bestehen, hat die Quelle möglicherweise einen hohen **Cloudflare**-Schutz.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Diese Fehler weisen auf Verbindungsprobleme hin. Mögliche Ursachen sind:

* Schwache Internetverbindung.
* Die App hat keinen Internetzugriff.
* Dein Internetanbieter hat die Website gesperrt.
* Die Website ist nicht erreichbar.

Probiere diese Lösungen:

* Aktiviere **DNS over HTTPS** unter <nav to="advanced">.
* Wechsle das Netzwerk (WLAN, mobile Daten, VPN).
* Starte den Router neu.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problem bei der Überprüfung des Zertifikats der Quelle.

Probiere diese Lösungen:

* Prüfe mit einem SSL-Checker, ob das Zertifikat abgelaufen ist.
* Stelle das richtige Datum und die richtige Uhrzeit auf dem Gerät ein.
* Versuche unter <nav to="advanced"> **Kapitel- und Folgen-Zwischenspeicher leeren** und **Cookies löschen**.
* Wechsle das Netzwerk (WLAN, mobile Daten, VPN).
* Starte das Gerät neu.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Mögliche Ursachen für diesen speicherbezogenen Fehler:

* Speicher voll; überprüfe Gerät bzw. SD-Karte.
* Gewähre **Nekoyomi** in den Android-Einstellungen Zugriff auf die SD-Karte.
* Probleme beim Zugriff auf den Downloadordner; überprüfe die Pfade.
* Beschädigtes oder nicht zugängliches Speicherlaufwerk; überprüfe es mit einem Dateimanager.

## HTTP-Fehler {#http-errors}
Du stößt auf HTTP-Fehler? Hier erfährst du, was sie bedeuten und wie du sie behebst.

### `HTTP Error: 403` - Verboten {#http-error-403-forbidden}
Mögliche Gründe für diesen Fehler:
* Die ausgewählte Quelle hat einen Cloudflare-Schutz. Lösungen findest du in der [Cloudflare-Anleitung](/docs/guides/troubleshooting/#cloudflare).
* Die Quelle ist möglicherweise nicht erreichbar, hat die Serie entfernt oder deine IP gesperrt.
  > Öffne WebView, um das zu überprüfen.

### `HTTP Error: 404` - Nicht gefunden {#http-error-404-not-found}
Dieser Fehler deutet wahrscheinlich auf eine nicht erreichbare Quelle oder eine entfernte Serie hin.
* Nutze **WebView** zur Überprüfung.
  > Erwäge, für die Serie zu einer anderen Quelle zu wechseln.

### `HTTP Error: 429` - Zu viele Anfragen {#http-error-429-too-many-requests}
Dieser Fehler deutet darauf hin, dass die Quelle deine IP wegen zu schneller Downloads oder Lesevorgänge vorübergehend gesperrt hat.

### `HTTP Error: 5xx` {#http-error-5xx}
Fehler wie `500`, `502` usw. weisen auf serverseitige Probleme bei der Quelle hin.

[Überprüfe die Quelle in WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview), um festzustellen, ob sie nicht erreichbar ist.

### `HTTP Error: 1006` {#http-error-1006}
Dieser Fehler bedeutet eine vorübergehende IP-Sperre durch die Quelle.

### `HTTP Error: 1020` {#http-error-1020}
Dieser Fehler weist auf einen Verstoß gegen eine Firewall-Regel hin, die der Betreiber der Website festgelegt hat.
Der Betreiber hat möglicherweise den Cloudflare-Schutz erhöht oder sperrt IPs von außerhalb seines Landes.

::: warning
Bei nicht aufgeführten Fehlern oder wenn die Anleitungen nicht helfen, sieh dir die [Diagnose](/docs/guides/troubleshooting/diagnosis) an.
:::
