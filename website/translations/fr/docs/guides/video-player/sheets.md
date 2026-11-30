---
title: Feuilles du player
titleTemplate: Lecteur vidéo - Guides
description: Feuilles du lecteur vidéo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Feuilles du player {#player-sheets}

Cette section explique à quoi servent les différentes feuilles.

## Pistes de sous-titres {#subtitle-tracks}

![Feuille des pistes de sous-titres](/docs/guides/video-player/subtitle.light.webp#light =648x243)

![Feuille des pistes de sous-titres](/docs/guides/video-player/subtitle.dark.webp#dark =648x243)

### Ajouter des sous-titres externes {#add-external-subtitles}

Ajoute des sous-titres à partir d'un fichier de votre appareil.

### Rechercher sur OpenSubtitles {#search-opensubtitles}

Recherchez sur [OpenSubtitles](https://www.opensubtitles.com/) des sous-titres pour l'épisode en cours et ajoutez-en un à la vidéo, sans quitter le player. Aucun compte n'est nécessaire.

### <TitleIcon name="subtitle_settings"/> Paramètres des sous-titres {#subtitle-settings}

Ouvre le panneau [Paramètres des sous-titres](/docs/guides/video-player/panels#subtitle-settings).

### <TitleIcon name="delay"/> Délai des sous-titres {#subtitle-delay}

Ouvre le panneau [Délai des sous-titres](/docs/guides/video-player/panels#subtitle-delay).

### Liste des sous-titres {#subtitle-list}

Choisissez les sous-titres à utiliser. #1 désigne les sous-titres primaires et #2 les sous-titres secondaires.

::: warning Pour information
Les sous-titres secondaires ont certaines restrictions, par exemple le style y est désactivé. <MpvLink link="https://mpv.io/manual/stable/#options-secondary-sid"/>
:::

## Pistes audio {#audio-tracks}

![Feuille des pistes audio](/docs/guides/video-player/audio.light.webp#light =648x194)

![Feuille des pistes audio](/docs/guides/video-player/audio.dark.webp#dark =648x194)

### Ajouter des pistes audio externes {#add-external-audio}

Ajoute une piste audio à partir d'un fichier de votre appareil.

### <TitleIcon name="delay"/> Délai audio {#audio-delay}

Ouvre le panneau [Délai audio](/docs/guides/video-player/panels#audio-delay).

### Liste des pistes audio {#audio-list}

Choisissez la piste audio à utiliser, ou « Éteint » pour ne pas avoir de son.

## Feuille Plus {#more-sheet}

![Feuille Plus](/docs/guides/video-player/more.light.webp#light =648x437)

![Feuille Plus](/docs/guides/video-player/more.dark.webp#dark =648x437)

### <TitleIcon name="timer"/> Délai de mise en veille {#sleep-timer}

Ouvre une boîte de dialogue pour régler une minuterie de mise en veille. Lorsque la minuterie arrive à zéro, la vidéo se met en pause.

### <TitleIcon name="filters"/> Filtres vidéo {#video-filters}

Ouvre le panneau [Filtres vidéo](/docs/guides/video-player/panels#video-filters).

### Définir le mode de décodage matériel par défaut {#hardware-decoding-mode}

Indique l'API de décodage vidéo matériel à utiliser si possible. Consultez la [documentation de mpv](https://mpv.io/manual/master/#options-hwdec) pour plus d'informations. Les valeurs possibles sont les suivantes :
- **Auto** - Choisit automatiquement le meilleur décodeur.
- **HW+** - Performances légèrement meilleures que `HW`, mais certains filtres ne sont pas disponibles.
- **HW** - Utilise le matériel pour décoder la vidéo, ce qui offre de meilleures performances et une meilleure autonomie.
- **SW** - Utilise le logiciel pour décoder la vidéo ; moins performant que `HW`, mais plus compatible avec les téléphones anciens.

### Page des statistiques par défaut {#default-statistics-page}

Affiche des statistiques sur mpv ; pour plus d'informations, consultez la [documentation de mpv](https://mpv.io/manual/master/#stats). Les différentes pages affichent :
- **Éteint** - Aucune statistique n'est affichée.
- **Page 1** - Statistiques habituelles
- **Page 2** - Temps de rendu des images
- **Page 3** - Statistiques du cache d'entrée
- **Page 4** - Raccourcis clavier actifs
- **Page 5** - Informations sur les pistes sélectionnées

### Boutons personnalisés {#custom-buttons}

C'est ici que s'affiche la liste de tous les [boutons personnalisés](/docs/guides/player-settings/custom-buttons).

### Chaînes audio {#audio-channels}

Voir les [paramètres du player](/docs/guides/player-settings/audio#audio-channels).

## Feuille Lecture {#playback-sheet}

![Feuille Lecture](/docs/guides/video-player/playback.light.webp#light =648x292)

![Feuille Lecture](/docs/guides/video-player/playback.dark.webp#dark =648x292)

### Vitesse 1.00x {#speed-1-00x}

La vitesse actuelle. Réglez la vitesse plus précisément avec le curseur.

### Liste des vitesses {#speed-list}

Ajoutez ou supprimez des vitesses. Appuyez sur <TitleIcon name="reset"/>pour réinitialiser la liste.

### Activer la correction de la hauteur de l'audio {#enable-audio-pitch-correction}

Empêche l'audio de devenir plus aigu à vitesse élevée et plus grave à vitesse réduite. <MpvLink link="https://mpv.io/manual/stable/#options-audio-pitch-correction"/>

### Définir comme vitesse par défaut {#make-default-speed}

Fait de la vitesse actuelle la vitesse par défaut. Appuyez sur <TitleIcon name="reset"/>pour la remettre à 1.00x.

## Feuille Partager {#share-sheet}

![Feuille Partager](/docs/guides/video-player/share.light.webp#light =648x162)

![Feuille Partager](/docs/guides/video-player/share.dark.webp#dark =648x162)

### <TitleIcon name="share_cover"/> Ajouter comme couverture {#set-as-cover}

Définit l'image actuelle de la vidéo comme couverture de l'entrée.

### <TitleIcon name="share"/> Partager {#share}

Partage l'image actuelle de la vidéo sous forme de fichier image.

### <TitleIcon name="share_save"/> Télécharger la page {#save}

Enregistre l'image actuelle de la vidéo sous forme de fichier image. Les images sont enregistrées dans `Pictures/Nekoyomi/<anime name>/` sur votre téléphone.
