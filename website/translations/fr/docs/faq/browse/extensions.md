---
title: Extensions
titleTemplate: Explorer - Foire aux questions
description: Foire aux questions sur les extensions.
---

# Extensions {#extensions}
Foire aux questions sur les extensions.

## Quelles extensions et sources recommandez-vous ? {#what-are-some-recommended-extensions-and-sources}
Avec Nekoyomi, vous apportez votre propre contenu : l'application ne propose rien elle-même.

::: info Avertissement
**Nekoyomi** n'est pas responsable des sources lentes, hors service, des chapitres/épisodes manquants ou d'une qualité d'image/vidéo médiocre, car l'application n'héberge aucun contenu.
:::

## Autoriser les installations depuis des sources tierces {#enabling-third-party-installations}
::::tabs
== Android 8.0 et versions ultérieures
Lorsque la demande s'affiche pendant l'installation de votre première extension, autorisez l'installation d'applications inconnues depuis cette source. Sur les versions récentes d'Android, activez-la application par application dans **Installer des applis inconnues**.

::: details Guide vidéo - Enregistré sur Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Encore des questions ?
Si vous avez besoin de plus d'aide à ce sujet, lisez [cet article](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 et versions antérieures
Lorsque la demande s'affiche pendant l'installation de votre première extension, autorisez l'installation d'applications inconnues depuis cette source. Sur les anciennes versions d'Android, activez-la globalement dans **Sources inconnues**.

::: details Guide vidéo - Enregistré sur Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Quels dépôts puis-je ajouter ? {#which-repositories-can-i-add}
**Nekoyomi** fonctionne avec les dépôts d'extensions d'Aniyomi et de Mihon, y compris ceux qui utilisent le nouveau format d'extensions de manga (tachiyomix 1.6), comme Keiyoushi.
Vous pouvez ajouter un dépôt par son URL de base ou par n'importe lequel de ses fichiers d'index (`index.min.json`, `index.json` ou `index.pb`).
Chaque extension installée indique le dépôt dont elle provient.

Pour les dépôts de romans, consultez le [guide des light novels](/docs/guides/novels#add-novel-sources).

## Puis-je installer plusieurs extensions à la fois ? {#can-i-install-several-extensions-at-once}
Oui. Les extensions sont mises en file d'attente et installées une par une, pour que les demandes d'installation du système ne s'empilent pas.
Les extensions qui attendent leur tour affichent **En file d'attente**.

## Pourquoi ne puis-je pas mettre à jour une extension ? {#why-can-t-i-update-an-extension}
Si la nouvelle version est signée avec un certificat différent (généralement parce qu'elle provient d'un autre dépôt), Android ne la laisse pas remplacer celle qui est installée.
**Nekoyomi** affiche un message dans ce cas : désinstallez d'abord l'extension, puis installez-la à nouveau.

## Comment désinstaller une extension ? {#how-do-i-uninstall-an-extension}
Désinstallez les extensions comme des applications ordinaires : depuis les paramètres de l'appareil ou dans **Nekoyomi**.

::: tip Désinstaller une extension
Dans **Nekoyomi**, désinstallez une extension via <nav to="extensions">, puis appuyez sur **Désinstaller** sur l'extension choisie.
:::
