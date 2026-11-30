---
title: Suivi
titleTemplate: Guides
description: Le suivi vous permet de synchroniser votre bibliothèque avec différents services en ligne.
---

# Suivi {#tracking}
Le suivi vous permet d'envoyer automatiquement les chapitres lus aux trackers pris en charge, pour garder une trace en ligne de ce que vous avez lu et quand.

## Services {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) et [Kitsu](https://kitsu.io/).

- Le suivi est manuel pour chaque entrée.
- Vous devez regarder le pourcentage indiqué d'un épisode (défini dans les paramètres du player) pour le marquer comme vu et le suivre, ou lire la dernière page d'un chapitre pour le marquer comme lu et le suivre.
- Définissez les chapitres/épisodes en appuyant sur le compteur ou en le faisant glisser.
- La progression hors ligne est synchronisée une fois en ligne.
- La date de début est définie automatiquement.
- Le statut de complétion se met à jour automatiquement.
- Le suivi est à sens unique : **Nekoyomi -> Tracker**.

## Services améliorés {#enhanced-services}

::::tabs
==Komga
- Aucune connexion séparée n'est nécessaire.
- Suivi automatique.
- Fonctionne uniquement avec les sources **Komga**.
- Synchronisation dans les deux sens pour les chapitres locaux.
- Les chapitres lus manuellement se synchronisent avec un délai.
- Suivi automatique à l'ajout à la bibliothèque : <nav to="tracking">.

> Découvrez comment le configurer sur le site web de [Komga](https://komga.org/).
==Kavita
> Découvrez comment le configurer sur le site web de [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Découvrez comment le configurer sur le site web de [Suwayomi](https://suwayomi.org/).
::::

## Light novels {#light-novels}

Les romans ont eux aussi le bouton **Suivi**, et ils utilisent les mêmes trackers que les mangas.
Cependant, la plupart des trackers excluent les light novels de leurs résultats de recherche, il se peut donc que vous ne trouviez pas le roman que vous lisez.

## Questions générales {#general-questions}

### Comment me connecter aux trackers ? {#how-do-i-log-in-to-trackers}
1. Allez dans <nav to="tracking">.
1. Appuyez sur le tracker souhaité pour commencer la connexion.

### Comment configurer le suivi pour chaque série ? {#how-do-i-set-up-tracking-for-each-series}
1. Ouvrez la série.
1. Appuyez sur **Suivi**.
1. Appuyez sur **Ajouter le suivi** pour le service souhaité.

::: tip
Vous pouvez aussi modifier la requête de recherche s'il n'y a aucune correspondance.
:::

### Comment me connecter avec Kitsu ? {#how-do-i-log-in-with-kitsu}
Pour vous connecter avec Kitsu, vous devez utiliser votre adresse e-mail comme nom d'utilisateur.

### Vous ne trouvez pas une série sur MyAnimeList ? {#can-t-find-a-series-on-myanimelist}
Si vous ne trouvez pas une série par son nom, vous pouvez la chercher sur MyAnimeList, puis la rechercher dans **Nekoyomi** au format suivant : `id:<id from series URL>`.

Vous pouvez aussi rechercher une série dans la liste de votre profil MAL au format suivant : `my:<series name>`.

::: warning Pour information
Issue GitHub associée : [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Trouver les séries suivies/non suivies dans votre bibliothèque {#finding-tracked-untracked-series-in-your-library}
Allez dans <nav to="main_library">, puis **Filtre (en haut à droite) -> onglet Filtre**, puis activez ou désactivez **Suivis**.
Si vous êtes connecté à plusieurs trackers, activez ou désactivez le tracker que vous voulez inclure ou exclure.
