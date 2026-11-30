---
title: Panneaux du player
titleTemplate: Lecteur vidéo - Guides
description: Panneaux du lecteur vidéo.
---

<script setup>
import TitleIcon from "@theme/components/TitleIcon.vue";
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Panneaux du player {#player-panels}

Cette section explique à quoi servent les différents panneaux.

## Paramètres des sous-titres {#subtitle-settings}

### Paramètres de typographie des sous-titres {#subtitle-typography-settings}

Paramètres permettant de modifier le style des sous-titres.

![Panneau des paramètres de typographie des sous-titres](/docs/guides/video-player/subtitle-settings-typography.light.webp#light =648x661)

![Panneau des paramètres de typographie des sous-titres](/docs/guides/video-player/subtitle-settings-typography.dark.webp#dark =648x661)

#### <TitleIcon name="font_bold"/> Activer/désactiver le gras {#toggle-bold}

Active ou désactive le gras. <MpvLink link="https://mpv.io/manual/master/#options-sub-bold"/>

#### <TitleIcon name="font_italic"/> Activer/désactiver l'italique {#toggle-italic}

Active ou désactive l'italique. <MpvLink link="https://mpv.io/manual/master/#options-sub-italic"/>

#### Alignement des sous-titres {#subtitle-justification}

Façon dont les sous-titres sur plusieurs lignes sont alignés. <MpvLink link="https://mpv.io/manual/master/#options-sub-justify"/>

* <TitleIcon name="justify_left"/> - Alignement à gauche
* <TitleIcon name="justify_center"/> - Alignement centré
* <TitleIcon name="justify_right"/> - Alignement à droite
* Aucun sélectionné - Alignement automatique

#### <TitleIcon name="typography_clear"/> Réinitialiser {#reset}

Réinitialise tous les paramètres de typographie des sous-titres.

#### <TitleIcon name="font_family"/> Police {#font-family}

Choisissez la police. Les options comprennent « Sans Serif » (par défaut) et toutes les polices placées dans le sous-dossier `mpv-config/fonts` de l'[emplacement de stockage](/docs/faq/storage#storage-location). <MpvLink link="https://mpv.io/manual/master/#options-sub-font"/>

#### <TitleIcon name="font_size"/> Taille de la police {#font-size}

Choisissez la taille de la police. <MpvLink link="https://mpv.io/manual/master/#options-sub-font-size"/>

#### <TitleIcon name="border_style"/> Style de la bordure {#border-style}

Style de la bordure des sous-titres. <MpvLink link="https://mpv.io/manual/master/#options-sub-border-style"/>

#### <TitleIcon name="border_size"/> Taille de la bordure {#border-size}

Taille de la bordure des sous-titres. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-size"/>

#### <TitleIcon name="shadow_offset"/> Décalage de l'ombre {#shadow-offset}

Décalage de l'ombre des sous-titres. <MpvLink link="https://mpv.io/manual/master/#options-sub-shadow-offset"/>

### Paramètres de couleur des sous-titres {#subtitle-colors-settings}

Paramètres permettant de modifier la couleur des sous-titres.

![Panneau des paramètres de couleur des sous-titres](/docs/guides/video-player/subtitle-settings-colors.light.webp#light =648x543)

![Panneau des paramètres de couleur des sous-titres](/docs/guides/video-player/subtitle-settings-colors.dark.webp#dark =648x543)

Pour changer une couleur, choisissez d'abord l'une des trois propriétés dont vous voulez modifier la couleur, puis utilisez les curseurs pour régler la couleur. Les propriétés sont les suivantes :

* <TitleIcon name="font_color"/>- Couleur du texte. <MpvLink link="https://mpv.io/manual/master/#options-sub-color"/>
* <TitleIcon name="border_color"/>- Couleur de l'arrière-plan ou du contour. <MpvLink link="https://mpv.io/manual/master/#options-sub-outline-color"/>
* <TitleIcon name="shadow_color"/>- Couleur de l'ombre du texte. <MpvLink link="https://mpv.io/manual/master/#options-sub-back-color"/>

#### <TitleIcon name="color_reset"/> Réinitialiser {#reset-1}

Réinitialise les couleurs du texte.

### Paramètres divers des sous-titres {#subtitle-miscellaneous-settings}

![Panneau des paramètres divers des sous-titres](/docs/guides/video-player/subtitle-settings-misc.light.webp#light =648x469)

![Panneau des paramètres divers des sous-titres](/docs/guides/video-player/subtitle-settings-misc.dark.webp#dark =648x469)

#### Passer outre les sous-titres ASS/SSA {#override-ass-ssa-subtitles}

Interrupteur permettant de choisir s'il faut appliquer le style aux sous-titres ass/ssa. <MpvLink link="https://mpv.io/manual/master/#options-sub-ass-override"/>

#### <TitleIcon name="font_size"/> Échelle des sous-titres {#subtitle-scale}

Ajoute une mise à l'échelle des sous-titres. <MpvLink link="https://mpv.io/manual/master/#options-sub-scale"/>

#### <TitleIcon name="subtitle_pos"/> Position des sous-titres {#subtitle-position}

Position verticale des sous-titres. <MpvLink link="https://mpv.io/manual/master/#options-sub-pos"/>

## Délai des sous-titres {#subtitle-delay}

![Panneau du délai des sous-titres](/docs/guides/video-player/subtitle-delay.light.webp#light =648x543)

![Panneau du délai des sous-titres](/docs/guides/video-player/subtitle-delay.dark.webp#dark =648x543)

Définit le délai des sous-titres. Appuyez sur la liste déroulante pour appliquer le délai aux sous-titres primaires, secondaires ou aux deux. Notez que la vitesse des sous-titres ne peut être réglée que pour les sous-titres primaires. Au lieu d'essayer d'ajuster le délai manuellement, vous pouvez aussi utiliser les boutons **Voix entendue** et **Texte vu**. Si le texte apparaît avant le moment voulu, appuyez sur le bouton **Texte vu** lorsque le sous-titre apparaît, puis sur **Voix entendue** lorsque vous entendez la voix correspondant à ce sous-titre.

### Définir par défaut {#set-as-default}

Définit le délai et la vitesse actuels comme valeurs par défaut. Appuyez sur <TitleIcon name="delay_reset"/>pour réinitialiser à la fois le délai et la vitesse.

## Délai audio {#audio-delay}

![Panneau du délai audio](/docs/guides/video-player/audio-delay.light.webp#light =648x419)

![Panneau du délai audio](/docs/guides/video-player/audio-delay.dark.webp#dark =648x419)

Définit le délai audio. Au lieu d'essayer d'ajuster le délai manuellement, vous pouvez aussi utiliser **Son entendu** et **Son repéré**. Si le son arrive avant le moment voulu, appuyez sur le bouton **Son entendu** lorsque vous entendez un son, puis sur **Son repéré** au moment où ce son devrait être joué.

<!-- markdownlint-disable MD024 -->
### Définir par défaut {#set-as-default-1}
<!-- markdownlint-enable MD024 -->

Définit le délai actuel comme valeur par défaut. Appuyez sur <TitleIcon name="delay_reset"/>pour réinitialiser le délai.

## Filtres vidéo {#video-filters}

![Panneau des filtres](/docs/guides/video-player/filters.light.webp#light =648x585)

![Panneau des filtres](/docs/guides/video-player/filters.dark.webp#dark =648x585)

### Luminosité {#brightness}

Luminosité de la vidéo. <MpvLink link="https://mpv.io/manual/master/#options-brightness"/>

### Saturation {#saturation}

Saturation de la vidéo. <MpvLink link="https://mpv.io/manual/master/#options-saturation"/>

### Contraste {#contrast}

Contraste de la vidéo. <MpvLink link="https://mpv.io/manual/master/#options-contrast"/>

### Gamma {#gamma}

Gamma de la vidéo. <MpvLink link="https://mpv.io/manual/master/#options-gamma"/>

### Teinte {#hue}

Teinte de la vidéo. <MpvLink link="https://mpv.io/manual/master/#options-hue"/>
