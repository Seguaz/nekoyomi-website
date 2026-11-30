---
title: Erweiterungen
titleTemplate: Stöbern - Häufig gestellte Fragen
description: Häufig gestellte Fragen zu Erweiterungen.
---

# Erweiterungen {#extensions}
Häufig gestellte Fragen zu Erweiterungen.

## Welche Erweiterungen und Quellen werden empfohlen? {#what-are-some-recommended-extensions-and-sources}
Bei Nekoyomi bringst du deine eigenen Inhalte mit; die App selbst bietet keine an.

::: info Haftungsausschluss
**Nekoyomi** ist nicht verantwortlich für langsame, nicht erreichbare Quellen, fehlende Kapitel/Episoden oder mangelhafte Bild-/Videoqualität von Quellen, da die App keine Inhalte hostet.
:::

## Installationen aus Drittquellen erlauben {#enabling-third-party-installations}
::::tabs
== Android 8.0 und höher
Wenn du bei der Installation deiner ersten Erweiterung dazu aufgefordert wirst, erlaube die Installation unbekannter Apps aus dieser Quelle. Bei neueren Android-Versionen aktivierst du dies pro App unter **Unbekannte Apps installieren**.

::: details Videoanleitung - Aufgenommen unter Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Noch Fragen?
Wenn du dazu weitere Hilfe brauchst, lies [diesen Beitrag](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 und niedriger
Wenn du bei der Installation deiner ersten Erweiterung dazu aufgefordert wirst, erlaube die Installation unbekannter Apps aus dieser Quelle. Bei älteren Android-Versionen aktivierst du dies global unter **Unbekannte Herkunft**.

::: details Videoanleitung - Aufgenommen unter Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Welche Repositorys kann ich hinzufügen? {#which-repositories-can-i-add}
**Nekoyomi** funktioniert mit Erweiterungs-Repositorys von Aniyomi und Mihon, auch mit solchen, die das neuere Manga-Erweiterungsformat (tachiyomix 1.6) verwenden, wie Keiyoushi.
Du kannst ein Repository über seine Basis-URL oder über eine seiner Indexdateien (`index.min.json`, `index.json` oder `index.pb`) hinzufügen.
Bei jeder installierten Erweiterung wird angezeigt, aus welchem Repository sie stammt.

Zu Roman-Repositorys siehe die [Anleitung zu Light Novels](/docs/guides/novels#add-novel-sources).

## Kann ich mehrere Erweiterungen auf einmal installieren? {#can-i-install-several-extensions-at-once}
Ja. Erweiterungen werden in eine Warteschlange gestellt und nacheinander installiert, damit sich die Installationsabfragen des Systems nicht stapeln.
Erweiterungen, die noch warten, zeigen **In Warteschlange** an.

## Warum kann ich eine Erweiterung nicht aktualisieren? {#why-can-t-i-update-an-extension}
Wenn die neue Version mit einem anderen Zertifikat signiert ist (meist, weil sie aus einem anderen Repository stammt), lässt Android nicht zu, dass sie die installierte Version ersetzt.
**Nekoyomi** zeigt in diesem Fall eine Meldung an: Deinstalliere die Erweiterung zuerst und installiere sie dann erneut.

## Wie deinstalliere ich eine Erweiterung? {#how-do-i-uninstall-an-extension}
Deinstalliere Erweiterungen wie normale Apps: über die Geräteeinstellungen oder in **Nekoyomi**.

::: tip Eine Erweiterung deinstallieren
In **Nekoyomi** deinstallierst du eine Erweiterung über <nav to="extensions">, indem du bei der gewählten Erweiterung auf **Deinstallieren** tippst.
:::
