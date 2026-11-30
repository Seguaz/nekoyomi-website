---
title: Paramètres des gestes
titleTemplate: Paramètres du player
description: Paramètres des gestes du lecteur vidéo.
---

# Gestes {#gestures}

Cette section regroupe les paramètres des gestes.

## Curseurs {#sliders}

### Gestes de basculement du volume et de la luminosité <Badge text="Activé" type="info" /> {#enable-volume-and-brightness-gestures}

Option permettant d'activer les curseurs de volume et de luminosité en balayant vers le haut ou vers le bas sur le player.

### Échanger les curseurs de volume et de luminosité <Badge text="Désactivé" type="info" /> {#swap-volume-and-brightness-slider}

Option permettant d'intervertir les curseurs. Par défaut (désactivé), on balaie sur le côté droit pour le volume et sur le côté gauche pour la luminosité.

## Recherche en cours {#seeking}

### Activer le geste de recherche horizontale <Badge text="Activé" type="info" /> {#enable-horizontal-seek-gesture}

Cette option active ou désactive le geste de recherche horizontale, qui vous permet d'avancer ou de reculer dans la vidéo en balayant vers la gauche ou vers la droite sur le player.

### Afficher la barre de recherche lors de la recherche <Badge text="Désactivé" type="info" /> {#show-seekbar-when-seeking}

Le nom parle de lui-même.

### Longueur par défaut du saut d'intro <Badge text="85s" type="info" /> {#default-skip-intro-length}

Durée d'intro par défaut. Appuyez pour choisir une valeur comprise entre 1 et 255 secondes. Régler cette valeur sur 0 désactive par défaut le bouton +85s pour tous les animés.

### Durée de saut par double tap <Badge text="10s" type="info" /> {#double-tap-to-skip-length}

Un double appui sur la partie gauche ou droite du player fait respectivement reculer ou avancer la vidéo de la durée choisie.

### Activer la recherche précise <Badge text="Désactivé" type="info" /> {#enable-precise-seeking}

Lorsque cette option est activée, la recherche ne se cale plus sur les images clés, ce qui la rend plus lente mais plus précise. Cela peut avoir un impact négatif sur les performances.

### Activer AniSkip <Badge text="Désactivé" type="info" /> {#enable-aniskip}

AniSkip est une fonctionnalité conçue pour passer automatiquement les segments d'ouverture et de fin d'un épisode.

::: warning Pour information
Pour qu'AniSkip fonctionne, l'entrée doit être suivie avec AniList ou MyAnimeList.
:::

### Activer le passage d'intro automatique <Badge text="Désactivé" type="info" /> {#enable-auto-skip}

Lorsque cette option est activée, toutes les ouvertures et fins sont automatiquement passées.

### Activer le mode Netflix <Badge text="Désactivé" type="info" /> {#enable-netflix-style}

Lorsque cette option est activée et qu'une ouverture ou une fin est atteinte, un message indique le temps restant avant qu'elle ne soit passée ; pendant ce temps, l'utilisateur peut choisir de ne pas la passer.

### Délai d'expiration du bouton <Badge text="5s" type="info" /> {#button-timeout}

Le temps qui s'écoule avant qu'une ouverture ou une fin ne soit passée lorsque le **mode Netflix** est activé.

## Appui prolongé {#press-and-hold}

### Maintenir pour accélérer <Badge text="Activé" type="info" /> {#hold-speed}

Maintenez le doigt appuyé sur la vidéo pour la lire en vitesse 2x, puis faites glisser votre doigt vers la gauche ou vers la droite pour changer la vitesse (de 0.25x à 4x). Relâchez pour revenir à la vitesse normale.

## Double tap {#double-tap}

Modifiez l'action d'un double appui sur chaque zone du player. Si **Custom** est choisi, la gauche envoie le code de touche `0x10001`, le centre envoie le code de touche `0x10002` et la droite envoie le code de touche `0x10003`.

## Contrôles {#media-controls}

Modifiez l'action des contrôles multimédias. Si **Custom** est choisi, précédent envoie le code de touche `0x10004`, lecture/pause envoie le code de touche `0x10005` et suivant envoie le code de touche `0x10006`.
