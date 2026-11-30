---
title: Lecteur vidéo
titleTemplate: Guides
description: Informations sur le lecteur vidéo.
---

<script setup>
import ColorTag from "@theme/components/ColorTag.vue";
import TitleIcon from "@theme/components/TitleIcon.vue";
</script>

# Lecteur vidéo {#video-player}

Cette section explique ce que fait chaque bouton du player, ainsi que d'autres fonctionnalités. Les boutons sont présentés de gauche à droite, puis de haut en bas.

![ <ColorTag title="Top" color="#B1E0BB"/> <ColorTag title="Middle" color="#BBB1B6"/> <ColorTag title="Bottom" color="#F1AD8B"/> ](/docs/guides/video-player/player.webp =648x306)

## Partie supérieure {#top-section}

### <TitleIcon name="back_arrow"/> Flèche de retour {#back-arrow}

Quitte le player.

### Titre et épisode {#title-and-episode-text}

Le texte du haut est le nom de l'animé et celui du bas est le nom de l'épisode. Appuyez dessus pour ouvrir la liste des épisodes dans une fenêtre contextuelle du player.

### <TitleIcon name="autoplay"/> Lecture automatique {#autoplay}

Lorsque cette option est activée, l'épisode suivant démarre automatiquement à la fin de la vidéo.

### <TitleIcon name="subtitle_tracks"/> Sous-titres {#subtitles}

Appuyez pour ouvrir la feuille [Sous-titres](/docs/guides/video-player/sheets#subtitle-tracks). Faites un appui long pour ouvrir le panneau [Paramètres des sous-titres](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="audio_tracks"/> Audio {#audio}

Appuyez pour ouvrir la feuille [Audio](/docs/guides/video-player/sheets#audio-tracks). Faites un appui long pour ouvrir le panneau [Délai audio](/docs/guides/video-player/panels#audio-delay).

### <TitleIcon name="video_tracks"/> Liste des vidéos {#video-list}

Ouvre une feuille permettant de choisir la qualité vidéo. Ce bouton n'est pas présent pour la source locale.

### <TitleIcon name="overflow"/> Plus de paramètres du player {#more-player-settings}

Appuyez pour ouvrir la feuille [Plus](/docs/guides/video-player/sheets#more-sheet).

### La lecture automatique est désactivée {#auto-play-is-off}

C'est ici que s'affichent des messages supplémentaires, comme l'état de la [lecture automatique](/docs/guides/video-player/#autoplay), le [mode d'affichage](/docs/guides/video-player/#cycle-view-mode) actuel et [`aniyomi.show_text(text)`](/docs/guides/player-settings/custom-buttons#aniyomi-show-text-text).

## Partie centrale {#middle-section}

### <TitleIcon name="previous"/> Épisode précédent {#skip-previous}

Passe à l'épisode précédent de la liste des épisodes.

### <TitleIcon name="play"/>/ <TitleIcon name="pause"/> Lecture / Pause {#play-pause}

Alterne entre la lecture et la pause de la vidéo.

### <TitleIcon name="next"/> Épisode suivant {#skip-next}

Passe à l'épisode suivant de la liste des épisodes.

## Partie inférieure {#bottom-section}

### <TitleIcon name="lock"/> Verrouiller le player {#lock-player}

Appuyez pour verrouiller le player. Lorsqu'il est verrouillé, il n'est plus possible d'interagir avec le player : seule l'icône de cadenas s'affiche à nouveau, et un appui dessus déverrouille le player.

### <TitleIcon name="rotate"/> Faire pivoter le player {#rotate-player}

Appuyez pour faire pivoter le player entre le mode paysage et le mode portrait.

### Vitesse de lecture 1,00x {#_1-00x-playback-speed}

Appuyez pour augmenter la vitesse de lecture par paliers de 0,25x. Faites un appui long pour afficher la feuille [Lecture](/docs/guides/video-player/sheets#playback-sheet).

### <TitleIcon name="chapters"/> Chapitre {#chapter}

Affiche l'horodatage du début du chapitre actuel, ainsi que son nom. Appuyez pour ouvrir une feuille listant les chapitres disponibles, puis appuyez sur un chapitre pour vous y rendre.

::: warning Pour information
Cet élément n'apparaît que si la vidéo contient des chapitres.
:::

### +85 s {#_85-s}

Affiche le [bouton personnalisé](/docs/guides/player-settings/custom-buttons) principal, s'il est défini.

### <TitleIcon name="pip"/> Incrustation vidéo {#picture-in-picture}

Appuyez pour activer le mode d'incrustation vidéo (PiP).

::: warning Pour information
Ce bouton n'apparaît que si votre appareil prend en charge le PiP et que **Permettre l'utilisation du mode PiP** est activé dans <nav to="internal-player">
:::

### <TitleIcon name="aspect_ratio"/> Changer de mode d'affichage {#cycle-view-mode}

Passe d'un mode d'affichage à l'autre. Les valeurs possibles sont :
- **Ajuster à l'écran** - Essaie d'afficher la vidéo au mieux, en préservant à la fois le format d'image et l'intégralité de la vidéo. Des bandes noires peuvent apparaître autour de la vidéo.
- **Recadrer à l'écran** - Recadre la vidéo pour qu'elle occupe tout l'écran. Supprime les bandes noires et préserve le format d'image, mais certaines parties de la vidéo peuvent être coupées.
- **Étirer à l'écran** - Étire la vidéo pour qu'elle occupe tout l'écran. Supprime les bandes noires et préserve l'intégralité de la vidéo, mais le format d'image peut être modifié.

## Autres {#other}

### Appui long {#long-press}

Si **Maintenir pour accélérer** est activé dans <nav to="gestures">, maintenez le doigt appuyé sur le player (n'importe où sauf sur un bouton) pour lire en vitesse 2x.
Sans lever le doigt, faites glisser vers la gauche ou vers la droite pour changer la vitesse, de 0.25x jusqu'à 4x. Relâchez pour revenir à la vitesse normale.

### Appui à deux doigts {#two-finger-press}

Appuyez sur le player avec deux doigts pour afficher la feuille [Partager](/docs/guides/video-player/sheets#share-sheet), où vous pouvez enregistrer ou partager une capture d'écran de l'image actuelle.

### Balayage horizontal {#horizontal-swiping}

Si **Activer le geste de recherche horizontale** est activé dans <nav to="gestures">, balayer vers la gauche ou vers la droite permet d'avancer ou de reculer dans la vidéo.

### Balayage vertical {#vertical-swiping}

Si **Gestes de basculement du volume et de la luminosité** est activé dans <nav to="gestures">, balayer vers le haut ou vers le bas sur la partie droite du player règle le volume, et balayer vers le haut ou vers le bas sur la partie gauche règle la luminosité.
