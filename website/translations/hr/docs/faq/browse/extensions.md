---
title: Proširenja
titleTemplate: Pretraži - Često postavljana pitanja
description: Često postavljana pitanja o proširenjima.
---

# Proširenja {#extensions}
Često postavljana pitanja o proširenjima.

## Koja su preporučena proširenja i izvori? {#what-are-some-recommended-extensions-and-sources}
Nekoyomi radi po načelu "donesite vlastiti sadržaj" i sam ne nudi ništa.

::: info Izjava o odricanju odgovornosti
**Nekoyomi** nije odgovoran za spore, nedostupne izvore, poglavlja/epizode koje nedostaju ili lošu kvalitetu slike/videa izvora jer ne hostira sadržaj.
:::

## Omogućavanje instalacija iz trećih izvora {#enabling-third-party-installations}
::::tabs
== Android 8.0 i noviji
Kada se to zatraži tijekom instalacije prvog proširenja, dopustite instalaciju nepoznatih aplikacija iz tog izvora. Na novijim verzijama Androida to omogućite za svaku aplikaciju posebno u postavci **Instaliranje nepoznatih aplikacija**.

::: details Video vodič - Snimljeno na Androidu 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Još imate pitanja?
Ako vam treba dodatna pomoć u vezi s ovim, pročitajte [ovaj članak](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 i stariji
Kada se to zatraži tijekom instalacije prvog proširenja, dopustite instalaciju nepoznatih aplikacija iz tog izvora. Na starijim verzijama Androida to omogućite globalno u postavci **Nepoznati izvori**.

::: details Video vodič - Snimljeno na Androidu 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Koje repozitorije mogu dodati? {#which-repositories-can-i-add}
**Nekoyomi** radi s repozitorijima proširenja za Aniyomi i Mihon, uključujući one koji koriste noviji format proširenja za mangu (tachiyomix 1.6), poput repozitorija Keiyoushi.
Repozitorij možete dodati pomoću njegovog osnovnog URL-a ili bilo koje od njegovih indeksnih datoteka (`index.min.json`, `index.json` ili `index.pb`).
Svako instalirano proširenje prikazuje iz kojeg repozitorija dolazi.

Za repozitorije novela pogledajte [vodič za light novele](/docs/guides/novels#add-novel-sources).

## Mogu li instalirati više proširenja odjednom? {#can-i-install-several-extensions-at-once}
Da. Proširenja se stavljaju u red čekanja i instaliraju jedno po jedno, tako da se sistemski upiti za instalaciju ne gomilaju.
Proširenja koja čekaju na red prikazuju oznaku **U redu čekanja**.

## Zašto ne mogu ažurirati proširenje? {#why-can-t-i-update-an-extension}
Ako je nova verzija potpisana drugim certifikatom (obično zato što dolazi iz drugog repozitorija), Android joj neće dopustiti da zamijeni instaliranu verziju.
**Nekoyomi** u tom slučaju prikazuje poruku: najprije deinstalirajte proširenje, a zatim ga ponovno instalirajte.

## Kako deinstalirati proširenje? {#how-do-i-uninstall-an-extension}
Proširenja deinstalirajte kao obične aplikacije: putem postavki uređaja ili u aplikaciji **Nekoyomi**.

::: tip Deinstaliranje proširenja
U aplikaciji **Nekoyomi** proširenje deinstalirajte putem <nav to="extensions">, a zatim dodirnite **Deinstaliraj** na odabranom proširenju.
:::
