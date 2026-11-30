---
title: Paramètres avancés du player
titleTemplate: Paramètres du player
description: Paramètres avancés du lecteur vidéo.
---

<script setup>
import MpvLink from "@theme/components/MpvLink.vue";
</script>

# Paramètres avancés du lecteur vidéo {#advanced-video-player-settings}

Cette section concerne la personnalisation de l'expérience de visionnage dans l'application.

::: warning
Cette page aborde certaines fonctionnalités avancées.
:::

## Options {#options}

### Activer les scripts MPV <Badge text="Désactivé" type="info" /> {#enable-mpv-scripts}

Active l'utilisation de scripts lua, placés dans le sous-dossier `mpv-config/scripts` de votre emplacement de stockage. <MpvLink link="https://mpv.io/manual/master/#lua-scripting"/>

### Modifier le fichier de configuration MPV <Badge text="Aucun" type="info" /> {#edit-mpv-configuration-file}

Nekoyomi utilise le player [mpv-android](https://github.com/mpv-android/mpv-android), qui permet de configurer ses paramètres en détail grâce à un fichier de configuration dédié. Avec cette fonctionnalité, vous pouvez modifier facilement ce fichier de configuration directement dans l'application. <MpvLink link="https://mpv.io/manual/stable/#configuration-files"/>

### Modifier le fichier d'entrée MPV <Badge text="Aucun" type="info" /> {#edit-mpv-input-file}
Nekoyomi peut aussi utiliser certains raccourcis clavier de mpv, configurables ici. <MpvLink link="https://mpv.io/manual/stable/#command-interface"/>
