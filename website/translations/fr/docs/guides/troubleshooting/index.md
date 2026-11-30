---
title: Dépannage
titleTemplate: Guides
description: Vous rencontrez des problèmes avec une source ou l'application ? Voici comment les résoudre.
---

# Dépannage {#troubleshooting}

Vous rencontrez des problèmes avec une source ou l'application ? Voici comment les résoudre.

Pensez aussi à consulter la [Foire aux questions](/docs/faq/general) pour savoir comment résoudre les problèmes courants.

## WebView {#webview}

### Accéder aux sites via WebView {#accessing-websites-via-webview}
Une fois dans une source ou une série, allez dans <nav to="webview">, ou appuyez simplement sur l'icône <nav to="webview-single"> directement dans une série.

::: tabs
== Depuis Explorer
1. Ouvrez **Explorer** depuis la barre de navigation inférieure.
2. Appuyez sur la source souhaitée.
3. Appuyez sur l'icône **WebView** dans la barre d'outils en haut.
4. Résolvez le **CAPTCHA** s'il s'en affiche un.
5. Fermez en appuyant sur `X` en haut à gauche.
== Depuis une série
1. Ouvrez une série.
2. Appuyez sur le bouton avec l'icône **WebView**.
3. Résolvez le **CAPTCHA** s'il s'en affiche un.
4. Fermez en appuyant sur `X` en haut à gauche.
:::

### Effacer les cookies et les données WebView {#clearing-cookies-and-webview-data}
Cela réinitialise votre **WebView** dans un état propre, y compris les éventuelles connexions à des comptes.

1. Allez dans <nav to="advanced">.
1. Appuyez sur **Effacer les cookies**.
1. Appuyez sur **Effacer les données WebView**.

### Mettre à jour WebView {#webview-update}
Pour mettre à jour **WebView**, vous devez savoir quelle implémentation de **WebView** est utilisée sur votre appareil.

L'implémentation par défaut habituelle dépend de la version d'Android :

::: tabs
== Android 10 et versions ultérieures
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 et versions antérieures
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** et versions ultérieures
Sur les versions récentes d'Android, vous pouvez vérifier ou changer le WebView dans les [Options pour les développeurs](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Attention aux WebView non standard
Utiliser un **WebView** non standard (comme **Firefox**) peut entraîner des dysfonctionnements ou des plantages de **Nekoyomi**.

Il est préférable d'utiliser le [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) standard ou [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare**, un mécanisme anti-bots, est utilisé par certaines sources.
Certaines sources ont volontairement une protection **Cloudflare** plus élevée pour dissuader les applications comme **Nekoyomi**.

### Gérer les boucles Cloudflare {#dealing-with-cloudflare-looping}
Certaines sources peuvent utiliser une protection **Cloudflare** plus avancée, ce qui fait que le **WebView** se recharge sans cesse lorsque vous essayez de la contourner avec la solution ci-dessus.
Si cela se produit, essayez d'[accéder au site via WebView](#accessing-websites-via-webview).

### Changer votre agent utilisateur {#changing-your-user-agent}
Une chaîne d'agent utilisateur transmet aux sites des informations sur l'auteur de la requête, ce qui peut influer sur la détection des bots par **Cloudflare**.
Si certaines sources ont leurs propres chaînes d'agent utilisateur, la plupart utilisent celle de l'application par défaut.

::: info Changer votre agent utilisateur
1. Allez dans <nav to="advanced">.
1. Remplacez la **Liste d'agents utilisateurs par défaut** par une autre chaîne d'agent utilisateur.
   >    [Voici un site de référence](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Vous pouvez utiliser n'importe quelle chaîne d'agent utilisateur disponible sur le site de référence ou trouvée en cherchant en ligne.
   * Vous devrez peut-être essayer différents agents utilisateurs provenant de différents appareils, navigateurs et/ou systèmes d'exploitation.
1. Après avoir changé la chaîne d'agent utilisateur, pensez à redémarrer l'application et à vérifier dans WebView si la vérification passe.
:::

::: tip Ces méthodes n'ont pas fonctionné ?
Attendez que la source abaisse sa protection ou passez à d'autres sources.
:::

## Général {#general}

### Obtenir les journaux de plantage et d'erreurs {#obtaining-crash-error-logs}
Pour enquêter sur un plantage, allez dans <nav to="advanced"> et appuyez sur **Partager les rapports de plantage**.

![Partager les rapports de plantage](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Obtenir plus de journaux {#obtaining-more-logs}
Pour diagnostiquer un comportement anormal de l'application, enregistrez les journaux de l'appareil avec [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problèmes d'installation de l'application ou des extensions {#app-or-extension-installation-issues}
Vous rencontrez des problèmes en essayant d'installer les fichiers `.apk` de l'application ou d'une extension ?
Suivez ces étapes :

1. Installez [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) depuis le Google Play Store.
1. Essayez d'installer votre `.apk` avec Split APK Installer.

::: warning
Split APK Installer n'est pas pris en charge sur Android 13+
:::

**Split APK Installer** permet d'afficher de meilleurs messages d'erreur, et peut même réussir à installer votre `.apk` sans problème.
Les erreurs courantes incluent :

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Si cette erreur apparaît lors de l'installation du `.apk` par-dessus une version existante provenant d'ailleurs (par exemple une version non officielle), cela indique que les signatures ne correspondent pas.
Il faut sauvegarder vos données, désinstaller l'application, puis la réinstaller.
:::

::: details `DISPLAY_NAME column is null`
Cette erreur indique un `.apk` corrompu.
Essayez de télécharger à nouveau le `.apk`.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Cette erreur suggère que le `.apk` n'est pas compatible avec l'architecture de votre processeur.
Procurez-vous la version adaptée ou un `.apk` universel (c'est-à-dire l'option dont le fichier est le plus lourd sur GitHub).
:::
