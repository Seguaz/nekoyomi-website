---
title: Časté problémy
titleTemplate: Řešení problémů - Návody
description: Máte potíže se zdrojem nebo aplikací? Takto vyřešíte časté problémy.
---

# Časté problémy {#common-issues}

Máte potíže se zdrojem nebo aplikací?
Takto vyřešíte časté problémy.

## Základní problémy {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Dočasně přepněte umístění stahování z SD karty jinam, pak ho vraťte zpět a restartujte aplikaci.
* Způsobují to dlouhé názvy souborů. Správce souborů Androidu nepodporuje názvy s **>255** znaky.
  * Pokud víte, o který soubor jde, zkraťte název souboru/složky na počítači, když je SD karta připojená.
* Jinak smažte složku se staženými soubory **Nekoyomi** na SD kartě.

### Problémy s úložištěm v Androidu 11+ {#storage-issues-with-android-11}
V [této](/docs/faq/storage) sekci častých otázek se dozvíte, jak omezené úložiště (Scoped Storage) ovlivňuje **Nekoyomi** v **Androidu 11+** a jak to vyřešit.

### Pomalé načítání {#slow-loading}
Pomalost zdrojů může být způsobena pomalým webem, vaším internetem nebo omezením počtu požadavků či zablokováním IP ze strany zdroje.

### Čtení se seká {#reading-is-laggy}
* Způsobují to příliš velké obrázky v kapitolách.
* Uvolněte RAM.
* Používejte zdroje s menšími obrázky.

### Aplikace nebyla nainstalována {#app-not-installed}
Viz sekce „[Nelze nainstalovat aplikaci nebo rozšíření](/docs/guides/troubleshooting/#app-or-extension-installation-issues)“.

## Pokročilé chyby {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Tato chyba znamená, že vybraný zdroj je chráněn službou **Cloudflare**.

Řešení najdete v [návodu ke Cloudflare](/docs/guides/troubleshooting/#cloudflare).
Pokud problémy přetrvávají, zdroj může mít vysokou úroveň ochrany **Cloudflare**.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Tyto chyby značí problémy s připojením. Mezi možné příčiny patří:

* Slabé připojení k internetu.
* Aplikace nemá přístup k internetu.
* Váš poskytovatel internetu web zablokoval.
* Web je mimo provoz.

Vyzkoušejte tato řešení:

* Zapněte **DNS přes HTTPS** v <nav to="advanced">.
* Změňte síť (Wi-Fi, mobilní data, VPN).
* Restartujte router.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problém s ověřením certifikátu zdroje.

Vyzkoušejte tato řešení:

* Pomocí nástroje pro kontrolu SSL zkontrolujte, zda certifikát nevypršel.
* Nastavte v zařízení správné datum a čas.
* V <nav to="advanced"> zkuste **Vymazat mezipaměť** a **Vymazat cookies**.
* Změňte síť (Wi-Fi, mobilní data, VPN).
* Restartujte zařízení.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Příčiny této chyby související s úložištěm:

* Plné úložiště, zkontrolujte zařízení/SD kartu.
* Udělte **Nekoyomi** přístup k SD kartě v nastavení Androidu.
* Problémy s přístupem ke složce stahování, ověřte cesty.
* Poškozená nebo nedostupná jednotka pro zápis, ověřte ji pomocí správce souborů.

## Chyby HTTP {#http-errors}
Narazili jste na chyby HTTP? Tady je, co znamenají a jak je řešit.

### `HTTP Error: 403` - Zakázáno {#http-error-403-forbidden}
Možné příčiny této chyby:
* Vybraný zdroj má ochranu Cloudflare. Řešení najdete v [návodu ke Cloudflare](/docs/guides/troubleshooting/#cloudflare).
* Zdroj může být mimo provoz, mohl sérii odstranit nebo zablokovat vaši IP.
  > Ověříte to otevřením WebView.

### `HTTP Error: 404` - Nenalezeno {#http-error-404-not-found}
Tato chyba nejspíš znamená, že zdroj je mimo provoz nebo že série byla odstraněna.
* Ověřte to pomocí **WebView**.
  > Zvažte přechod na jiný zdroj pro tuto sérii.

### `HTTP Error: 429` - Příliš mnoho požadavků {#http-error-429-too-many-requests}
Tato chyba naznačuje, že vám zdroj dočasně zablokoval IP kvůli příliš rychlému stahování/čtení.

### `HTTP Error: 5xx` {#http-error-5xx}
Chyby jako `500`, `502` atd. značí problémy na straně serveru zdroje.

[Zkontrolujte zdroj ve WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) a ověřte, zda není mimo provoz.

### `HTTP Error: 1006` {#http-error-1006}
Tato chyba znamená dočasné zablokování IP ze strany zdroje.

### `HTTP Error: 1020` {#http-error-1020}
Tato chyba ukazuje na porušení pravidla firewallu, které nastavil majitel webu.
Majitel mohl zpřísnit ochranu Cloudflare nebo blokovat IP adresy mimo svou zemi.

::: warning
U chyb, které zde nejsou uvedené, nebo pokud pokyny nepomohou, se podívejte do [Diagnostiky](/docs/guides/troubleshooting/diagnosis).
:::
