---
title: Paramètres du décodeur
titleTemplate: Paramètres du player
description: Paramètres du décodeur du lecteur vidéo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Décodeur {#decoder}

Cette section regroupe les paramètres de décodage et de rendu.

## Options {#options}

### Essayer le décodage matériel <Badge text="Activé" type="info" /> {#try-hardware-decoding}

Activez cette option pour utiliser n'importe quel décodeur matériel, s'il y en a un de disponible.

### Activer gpu-next <Badge text="Désactivé" type="info" /> {#enable-gpu-next}

Activez cette option pour utiliser gpu-next. Désactivez-la si la vidéo devient violette. <MpvLink link="https://mpv.io/manual/stable/#video-output-drivers-gpu-next"/>

### Debanding <Badge text="Aucun" type="info" /> {#debanding}

Selon le modèle de téléphone, mpv peut parfois ne pas réussir à lire des vidéos avec certains codecs (surtout le h.264 10 bits) et affiche alors un écran noir. Utilisez l'une de ces options si vous avez rencontré ce problème.
- **Aucun** - Pas de debanding, la vidéo est lue telle quelle.
- **CPU** - Utilise le processeur pour le debanding. A aussi pour effet secondaire de convertir la vidéo en couleurs 8 bits. C'est l'option la plus lente, mais elle fonctionne sur la plupart des appareils.
- **GPU** - Utilise l'accélération matérielle pour le debanding. Option plus rapide, mais qui n'est pas forcément compatible avec tous les appareils.

### Utiliser le format de pixel YUV420P <Badge text="Activé" type="info" /> {#use-yuv420p-pixel-format}

Voir la description de l'option.

### Réduire le déchirement d'image (expérimental) <Badge text="Désactivé" type="info" /> {#reduce-screen-tearing}

Synchronise la lecture avec le taux de rafraîchissement de votre écran et interpole les images pour réduire le déchirement.
Le déchirement peut ne pas disparaître sur tous les appareils, et cette option peut consommer davantage de batterie.
