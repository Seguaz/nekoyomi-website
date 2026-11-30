---
title: Rozšíření
titleTemplate: Procházet - Často kladené otázky
description: Často kladené otázky o rozšířeních.
---

# Rozšíření {#extensions}
Často kladené otázky o rozšířeních.

## Jaká rozšíření a zdroje doporučujete? {#what-are-some-recommended-extensions-and-sources}
Nekoyomi funguje na principu „přineste si vlastní obsah“ a samo nic nenabízí.

::: info Upozornění
**Nekoyomi** neodpovídá za pomalé, nefunkční nebo chybějící kapitoly/epizody ani za horší kvalitu obrázků/videa u zdrojů, protože žádný obsah nehostuje.
:::

## Povolení instalace aplikací třetích stran {#enabling-third-party-installations}
::::tabs
== Android 8.0 a novější
Když se vás systém při instalaci prvního rozšíření zeptá, povolte instalaci neznámých aplikací z tohoto zdroje. U novějších verzí Androidu se to povoluje pro každou aplikaci zvlášť v nastavení **Instalace neznámých aplikací**.

::: details Videonávod - nahráno na Androidu 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Máte ještě otázky?
Pokud s tím potřebujete další pomoc, přečtěte si [tento článek](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 a starší
Když se vás systém při instalaci prvního rozšíření zeptá, povolte instalaci neznámých aplikací z tohoto zdroje. U starších verzí Androidu se to povoluje globálně v nastavení **Neznámé zdroje**.

::: details Videonávod - nahráno na Androidu 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Jaké repozitáře mohu přidat? {#which-repositories-can-i-add}
**Nekoyomi** funguje s repozitáři rozšíření pro Aniyomi a Mihon, včetně těch, které používají novější formát rozšíření mangy (tachiyomix 1.6), jako je Keiyoushi.
Repozitář můžete přidat pomocí jeho základní adresy URL nebo pomocí kteréhokoli z jeho indexových souborů (`index.min.json`, `index.json` nebo `index.pb`).
U každého nainstalovaného rozšíření je vidět, ze kterého repozitáře pochází.

Repozitáře novel najdete v [návodu k light novelám](/docs/guides/novels#add-novel-sources).

## Mohu nainstalovat několik rozšíření najednou? {#can-i-install-several-extensions-at-once}
Ano. Rozšíření se zařadí do fronty a instalují se jedno po druhém, takže se systémové výzvy k instalaci nehromadí.
Rozšíření, která čekají, až na ně přijde řada, zobrazují **Ve frontě**.

## Proč nemohu aktualizovat rozšíření? {#why-can-t-i-update-an-extension}
Pokud je nová verze podepsána jiným certifikátem (obvykle proto, že pochází z jiného repozitáře), Android nedovolí, aby nahradila tu nainstalovanou.
**Nekoyomi** v takovém případě zobrazí zprávu: nejprve rozšíření odinstalujte a pak ho nainstalujte znovu.

## Jak odinstaluji rozšíření? {#how-do-i-uninstall-an-extension}
Rozšíření se odinstalovávají jako běžné aplikace: v nastavení zařízení nebo přímo v **Nekoyomi**.

::: tip Odinstalace rozšíření
V **Nekoyomi** rozšíření odinstalujete v <nav to="extensions"> klepnutím na **Odinstalovat** u vybraného rozšíření.
:::
