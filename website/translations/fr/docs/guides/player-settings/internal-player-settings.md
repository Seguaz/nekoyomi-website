---
title: Paramètres du player interne
titleTemplate: Paramètres du player
description: Paramètres du player interne du lecteur vidéo.
---

# Player interne {#internal-player}

Cette section regroupe les paramètres des contrôles, de l'affichage, de l'incrustation vidéo et les autres paramètres qui n'entrent dans aucune autre catégorie.

## Options {#options}

### À quel moment marquer l'épisode comme vu <Badge type="info" text="85%" /> {#at-what-point-to-mark-the-episode-as-seen}

Ce paramètre vous permet de choisir quel pourcentage d'un épisode doit être regardé pour qu'il soit automatiquement marqué comme vu.

#### 70 % - 100 % (par paliers de 5 %) {#_70-100-5-increments}
- Cette option marque l'épisode comme vu une fois que vous en avez regardé les premiers 70 % à 100 %.

### Conserver la position de veille sur les épisodes vus <Badge text="Activé" type="info" /> {#preserve-watch-position-on-seen-episodes}
Cette option conserve la position de visionnage des épisodes même après qu'ils ont été marqués comme vus.

### Orientation <Badge type="info" text="Paysage du capteur" /> {#orientation}

Cette option vous permet de choisir l'orientation par défaut du player.
- **Libre** - Le player pivote selon l'orientation de l'appareil.
- **Vidéo** - Le player pivote selon le format d'image de la vidéo.
- **Portrait** - Le player est toujours en mode portrait.
- **Portrait inversé** - Le player est toujours en mode portrait inversé.
- **Paysage** - Le player est toujours en mode paysage.
- **Paysage inversé** - Le player est toujours en mode paysage inversé.
- **Paysage du capteur** - Le player bascule entre le mode paysage et le mode paysage inversé selon l'orientation de l'appareil.

## Contrôles {#controls}

### Autoriser les gestes dans les panneaux <Badge text="Désactivé" type="info" /> {#allow-gesture-in-panels}

Option permettant d'autoriser les gestes lorsqu'un panneau est affiché.

### Afficher le cercle de chargement <Badge text="Activé" type="info" /> {#show-loading-circle}

Option permettant d'afficher un cercle de chargement pendant le chargement de la vidéo et des pistes.

### Afficher l'indicateur du chapitre actuel <Badge text="Activé" type="info" /> {#show-current-chapter-indicator}

Option permettant d'afficher l'[indicateur du chapitre actuel](/docs/guides/video-player/#chapter).

### Appliquer la dernière luminosité utilisée <Badge text="Désactivé" type="info" /> {#remember-and-switch-to-the-last-used-brightness}

Cette option active ou désactive la mémorisation du dernier niveau de luminosité utilisé.

### Appliquer le dernier volume utilisé <Badge text="Désactivé" type="info" /> {#remember-and-switch-to-the-last-used-volume}

Cette option active ou désactive la mémorisation du dernier niveau de volume utilisé.

## Affichage {#display}

### Ignorer les entailles en plein écran <Badge text="Activé" type="info" /> {#show-content-in-display-cutout}
Cette option active ou désactive la marge sur le côté gauche du player, afin que l'encoche des téléphones qui en ont une ne masque pas l'interface du player.

::: tabs
=== Encoche activée
![Encoche activée](/docs/guides/player-settings/display-cutout-on.webp =512x788)
=== Encoche désactivée
![Encoche désactivée](/docs/guides/player-settings/display-cutout-off.webp =512x788)
:::

### Cacher les contrôles à l'ouverture du lecteur <Badge text="Désactivé" type="info" /> {#hide-player-controls-when-opening-the-player}

Cette option affiche ou masque les contrôles du player pendant son ouverture.

### Afficher le volume en pourcentage <Badge text="Activé" type="info" /> {#display-volume-as-percentage}

Option permettant d'afficher le volume en pourcentage ou sous forme de volume système.

### Afficher la barre d'état avec les contrôles <Badge text="Désactivé" type="info" /> {#show-system-status-bar-with-controls}

Option permettant d'afficher la barre système en même temps que les contrôles du player.

### Réduire les animations du lecteur <Badge text="Désactivé" type="info" /> {#reduce-player-animation}

Option permettant de faire apparaître et disparaître en fondu les contrôles principaux du player au lieu de les faire glisser horizontalement.

### Délai avant de cacher les contrôles du lecteur <Badge type="info" text="4000 ms" /> {#hide-player-controls-time}

Temps qui s'écoule avant que les contrôles ne se masquent si rien n'est touché.

### Opacité du panneau <Badge type="info" text="60%" /> {#panel-opacity}

Opacité des [panneaux](/docs/guides/video-player/panels) du player.

## Incrustation vidéo (PiP) {#picture-in-picture-pip}

### Permettre l'utilisation du mode PiP <Badge text="Désactivé" type="info" /> {#enable-the-use-of-pip-mode}

Cette option active ou désactive le mode d'incrustation vidéo (PiP), qui vous permet de regarder la vidéo dans une fenêtre flottante tout en utilisant d'autres applications.

### Afficher les toasts d'épisode lors du passage d'un épisode à l'autre en mode PiP <Badge text="Activé" type="info" /> {#show-episode-toasts-when-switching-episodes-in-pip-mode}

Cette option active ou désactive les messages d'épisode qui s'affichent chaque fois qu'un nouvel épisode commence en mode PiP.

### Passer automatiquement en mode PiP en quittant le lecteur <Badge text="Désactivé" type="info" /> {#automatically-switch-to-pip-mode-on-exiting-the-player}

Cette option active ou désactive le passage automatique en mode PiP lorsque vous quittez le player.

### Remplace l'option « Passer 10 secondes » par « Épisode précédent » <Badge text="Désactivé" type="info" /> {#replaces-the-skip-10-seconds-option-with-previous-episode}

Le nom parle de lui-même.

## Hébergeurs {#hosters}

### Changement automatique de source <Badge text="Désactivé" type="info" /> {#automatic-source-fallback}

Lorsqu'une source n'a aucune vidéo fonctionnelle pour un épisode, renvoie une erreur (par exemple à cause de limites de requêtes ou de Cloudflare) ou que sa vidéo ne se lit pas, **Nekoyomi** cherche le même épisode dans vos autres sources installées et passe à la première qui le lit.
Pendant la recherche, le player affiche *« La source n'a pas de vidéo, essai d'une autre… »*.

::: warning Expérimental
Cette fonctionnalité est encore en cours de test et d'amélioration. Vos retours sont les bienvenus sur [Discord](https://discord.gg/ZAUadQD5EM).
:::

### Priorité des sources {#source-priority}

L'ordre dans lequel les sources sont essayées. Il est partagé avec la [migration](/docs/guides/source-migration#source-priority).

## Lecteur externe {#external-player}

### Utiliser toujours un lecteur externe <Badge text="Désactivé" type="info" /> {#always-use-external-player}
Si vous voulez utiliser par défaut des players externes comme MX Player, VLC ou MPV, vous pouvez activer cette option.

### Préférence pour les lecteurs externes <Badge text="Aucun" type="info" /> {#external-player-preference}
Affiche la liste des players installés sur votre téléphone qui sont pris en charge par Nekoyomi comme player externe, et vous permet de choisir celui que vous préférez.

#### Aucun {#none}
- Si l'option « Aucun » est sélectionnée, Nekoyomi vous proposera tous les players externes pris en charge disponibles sur votre téléphone lorsque vous appuierez sur un épisode pour le lire.

::: tip
Sous « Aucun » s'affichent tous les players externes disponibles sur votre téléphone ; en sélectionner un en fait le player par défaut de Nekoyomi.
:::

<!-- markdownlint-disable MD004 -->
::: details Players externes actuellement pris en charge
* [Just Player](https://play.google.com/store/apps/details?id=com.brouken.player)
* [mpv-android](https://play.google.com/store/apps/details?id=is.xyz.mpv)
* [MPV-Remote](https://github.com/husudosu/mpv-remote-app)
* [mpvKt](https://play.google.com/store/apps/details?id=live.mehiz.mpvkt) / [mpvKt Preview](https://github.com/abdallahmehiz/mpvKt)
* [MX Player](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad) / [MX Player Pro](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.pro)
* [Next Player](https://play.google.com/store/apps/details?id=dev.anilbeesetti.nextplayer)
* [VLC](https://play.google.com/store/apps/details?id=org.videolan.vlc)
* [Web Video Cast](https://play.google.com/store/apps/details?id=com.instantbits.cast.webvideo)
* [XPlayer](https://play.google.com/store/apps/details?id=video.player.videoplayer)
  :::
<!-- markdownlint-enable MD004 -->
