---
title: Téléchargements
titleTemplate: Foire aux questions
description: Foire aux questions sur les téléchargements.
---

# Téléchargements {#downloads}
Foire aux questions sur les téléchargements.

## Comment télécharger plusieurs chapitres/épisodes ou séries en même temps ? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
L'application ne prend pas en charge les téléchargements parallèles depuis une même source, afin d'éviter d'éventuels bannissements d'IP dus à un nombre excessif de requêtes.
Cela peut réduire la vitesse, mais c'est préférable à rendre une source inaccessible.

Notez que Nekoyomi télécharge en parallèle depuis cinq sources différentes au maximum.

## Pourquoi mes téléchargements se sont-ils arrêtés en cours de route ? {#why-did-my-downloads-stop-midway}
Des téléchargements qui s'arrêtent en cours de route peuvent être liés à des problèmes de connexion réseau ou à des problèmes de la source.
**Nekoyomi** vous informe par des notifications des erreurs rencontrées lors des tentatives de téléchargement.

Si vous perdez la connexion, les téléchargements se mettent en pause et reprennent d'eux-mêmes lorsque la connexion revient.

## Comment voir l'espace occupé par mes téléchargements ? {#how-can-i-see-how-much-space-my-downloads-use}
Activez **Afficher la taille des téléchargements** dans <nav to="appearance"> pour voir la taille sur le disque de chaque chapitre ou épisode téléchargé dans sa liste.

## Pourquoi ne vois-je pas mes téléchargements ? {#why-can-t-i-see-my-downloads}
Plusieurs raisons peuvent empêcher la détection des téléchargements :

* L'emplacement de téléchargement est inaccessible.
  > Si vous utilisez une carte SD, vérifiez qu'elle est correctement détectée.
* Le nom de la source a changé.
  > Renommez le dossier de la source pour qu'il corresponde au nouveau nom.
* Le titre de la série a été modifié par la source.
  > Adaptez le nom du dossier au nouveau titre.
* L'application n'a pas détecté des fichiers que vous avez déplacés vous-même.
  > Allez dans <nav to="data-and-storage"> et appuyez sur **Réindexe les téléchargements**.

## Puis-je télécharger des romans ? {#can-i-download-novels}
Oui. Les chapitres de romans provenant d'extensions peuvent être téléchargés et lus hors ligne dans le lecteur de texte.
Ils apparaissent dans l'onglet **Manga** de la file de téléchargement. Comme ils sont enregistrés sous forme de texte, **Enregistrer comme archive CBZ** ne s'applique pas à eux.

## Comment gérer ce qui est en cours de téléchargement ? {#how-do-i-manage-what-s-downloading}
Allez dans <nav to="download-queue"> pour gérer les téléchargements en file d'attente.

Annulez tous les éléments en appuyant sur le bouton **Plus d'options** à côté d'un chapitre d'une série ou dans le coin supérieur droit.

Pour réorganiser la file, appuyez longuement sur l'icône `=` à côté d'un élément de la file et faites-la glisser.

## Puis-je utiliser à la fois le stockage interne et une carte SD externe ? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Non, vous devez choisir un seul emplacement. Le stockage interne offre de meilleures performances que les cartes SD externes.

## Pourquoi la galerie photo de mon appareil contient-elle des miniatures et des épisodes de séries ? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
Par défaut, **Nekoyomi** empêche normalement les images/vidéos des séries téléchargées d'apparaître dans la galerie photo de votre appareil grâce à un fichier `.nomedia`.
Cependant, dans certains cas, cela peut ne pas fonctionner comme prévu.

Une solution rapide consiste à créer vous-même le fichier `.nomedia`, à le nommer ainsi et à le placer dans votre dossier de téléchargements. Si le problème concerne la source locale, placez le fichier `.nomedia` dans le dossier local correspondant.
