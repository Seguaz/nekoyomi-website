---
title: Řešení problémů
titleTemplate: Návody
description: Máte potíže se zdrojem nebo aplikací? Takto je vyřešíte.
---

# Řešení problémů {#troubleshooting}

Máte potíže se zdrojem nebo aplikací? Takto je vyřešíte.

Nezapomeňte se také podívat do [Často kladených otázek](/docs/faq/general), kde najdete řešení běžných problémů.

## WebView {#webview}

### Přístup k webům přes WebView {#accessing-websites-via-webview}
Jakmile otevřete zdroj/sérii, přejděte do <nav to="webview"> nebo jednoduše stiskněte ikonu <nav to="webview-single"> přímo v sérii.

::: tabs
== Z Procházet
1. Otevřete **Procházet** ze spodního navigačního panelu.
2. Klepněte na požadovaný zdroj.
3. Klepněte na ikonu **WebView** na horním panelu nástrojů.
4. Pokud se zobrazí **CAPTCHA**, vyřešte ji.
5. Zavřete klepnutím na `X` vlevo nahoře.
== Ze série
1. Otevřete sérii.
2. Klepněte na tlačítko s ikonou **WebView**.
3. Pokud se zobrazí **CAPTCHA**, vyřešte ji.
4. Zavřete klepnutím na `X` vlevo nahoře.
:::

### Vymazání cookies a dat WebView {#clearing-cookies-and-webview-data}
Tímto obnovíte **WebView** do čistého stavu, včetně všech přihlášení.

1. Přejděte do <nav to="advanced">.
1. Klepněte na **Vymazat cookies**.
1. Klepněte na **Vyčistit data WebView**.

### Aktualizace WebView {#webview-update}
Chcete-li aktualizovat **WebView**, musíte zjistit, jakou implementaci **WebView** vaše zařízení používá.

Obvyklá výchozí implementace závisí na verzi Androidu takto:

::: tabs
== Android 10 a novější
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 a starší
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** a novější
Uživatelé novějších verzí Androidu mohou WebView zkontrolovat nebo změnit v [Možnostech pro vývojáře](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Pozor na nestandardní WebView
Používání nestandardního **WebView** (například **Firefox**) může způsobit, že **Nekoyomi** nebude fungovat správně nebo bude padat.

Nejlepší je používat standardní [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) nebo [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare**, mechanismus proti botům, používají některé zdroje.
Některé zdroje mají záměrně vyšší ochranu **Cloudflare**, aby odradily aplikace, jako je **Nekoyomi**.

### Řešení zacyklení Cloudflare {#dealing-with-cloudflare-looping}
Některé zdroje mohou používat pokročilejší ochranu **Cloudflare**, kvůli které se **WebView** při obcházení výše uvedeným řešením neustále znovu načítá.
Pokud k tomu dojde, zkuste [přístup k webu přes WebView](#accessing-websites-via-webview).

### Změna user agenta {#changing-your-user-agent}
Řetězec user agenta sděluje webům informace o tom, kdo požadavek odesílá, což může ovlivnit detekci botů ve službě **Cloudflare**.
Některé zdroje mají vlastní řetězce user agenta, většina ale spoléhá na výchozí nastavení aplikace.

::: info Změna user agenta
1. Přejděte do <nav to="advanced">.
1. Nahraďte **Výchozí řetězec pro user agent** jiným řetězcem user agenta.
   >    [Zde je referenční web](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Můžete použít jakýkoli řetězec user agenta z referenčního webu nebo nalezený na internetu.
   * Možná budete muset vyzkoušet různé user agenty z různých zařízení, prohlížečů a/nebo operačních systémů.
1. Po změně řetězce user agenta nezapomeňte restartovat aplikaci a ve WebView zkontrolovat, zda ověření projde.
:::

::: tip Tyto metody nefungovaly?
Počkejte, až zdroj svou ochranu sníží, nebo přejděte na jiné zdroje.
:::

## Obecné {#general}

### Získání protokolů o pádech a chybách {#obtaining-crash-error-logs}
Pro zkoumání pádů přejděte do <nav to="advanced"> a klepněte na **Sdílet protokoly o selhání**.

![Sdílet protokoly o selhání](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Získání dalších protokolů {#obtaining-more-logs}
Pro diagnostiku neobvyklého chování aplikace zaznamenejte protokoly zařízení pomocí aplikace [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problémy s instalací aplikace nebo rozšíření {#app-or-extension-installation-issues}
Máte potíže při instalaci souborů `.apk` aplikace nebo rozšíření?
Postupujte takto:

1. Nainstalujte [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) z Obchodu Google Play.
1. Zkuste svůj `.apk` nainstalovat přes Split APK Installer.

::: warning
Split APK Installer není v Androidu 13+ podporován
:::

**Split APK Installer** pomáhá zobrazit srozumitelnější chybové zprávy, nebo může váš `.apk` dokonce bez potíží úspěšně nainstalovat.
Mezi časté chyby patří:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Pokud se tato chyba zobrazí při instalaci `.apk` přes existující sestavení odjinud (například neoficiální sestavení), znamená to, že se neshodují podpisy.
Je nutné zálohovat data, aplikaci odinstalovat a nainstalovat ji znovu.
:::

::: details `DISPLAY_NAME column is null`
Tato chyba ukazuje na poškozený `.apk`.
Zkuste `.apk` stáhnout znovu.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Tato chyba naznačuje, že `.apk` není kompatibilní s architekturou vašeho procesoru.
Získejte vhodnou verzi nebo univerzální `.apk` (tj. možnost s největší velikostí souboru na GitHubu).
:::
