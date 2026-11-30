---
title: Bibliothèque
titleTemplate: Foire aux questions
description: Foire aux questions sur la bibliothèque.
---

# Bibliothèque {#library}
Foire aux questions sur la bibliothèque.

## Pourquoi la mise à jour globale ignore-t-elle certaines entrées ? {#why-is-global-update-skipping-entries}
Par défaut, l'application ignore les mises à jour des entrées qui remplissent les critères suivants :

* Elles ont des épisodes non vus/chapitres non lus
* Elles n'ont pas été commencées
* Elles ont le statut « **Terminé** »
* Elles ne devraient pas encore avoir de nouveaux chapitres

Ces règles ne s'appliquent qu'aux mises à jour automatiques, pas à une actualisation que vous lancez vous-même.

Cette stratégie évite une charge inutile qui pourrait pousser les sources à prendre des mesures contre **Nekoyomi**.
Pour gérer les entrées rarement ou jamais mises à jour, pensez à utiliser des catégories et à les exclure des mises à jour.

Nous vous recommandons de conserver les paramètres par défaut et de donner la priorité aux épisodes non vus à regarder et aux chapitres non lus à lire.

Si vous souhaitez désactiver la notification concernant les éléments ignorés, vous pouvez le faire dans <nav to="advanced">, puis **Notifications** (cela nécessite Android 8 ou une version ultérieure).

## Pourquoi suis-je averti lors de mises à jour et de téléchargements en masse ? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Une charge excessive sur les serveurs peut amener les sources à prendre des mesures contre **Nekoyomi**. Consultez la question précédente pour plus de contexte. Les vérifications de mises à jour et les téléchargements de longue durée peuvent aussi affecter l'autonomie de la batterie de votre appareil.

Pour limiter ces problèmes :

* Utilisez des catégories pour segmenter votre bibliothèque (« En cours », « À regarder », « Terminé », etc.).
* Mettez à jour uniquement la catégorie « En cours » en allant dans <nav to="library">, puis appuyez sur **Catégories** sous **Mises à jour** (ou **Catégories de romans** pour les romans).
* Si l'avertissement persiste, créez une nouvelle catégorie pour les entrées rarement mises à jour (comme les séries mensuelles ou en pause) et configurez les mises à jour globales pour cibler la catégorie « en cours », mise à jour plus fréquemment.

## Pourquoi les mises à jour de la bibliothèque ne fonctionnent-elles pas ? {#why-aren-t-library-updates-working}
Certaines surcouches Android (par exemple **MIUI**) économisent la batterie de manière agressive et peuvent fermer les applications en arrière-plan.

Ajoutez **Nekoyomi** à la liste blanche de votre économiseur de batterie en allant dans <nav to="advanced"> et en appuyant sur **Désactiver la fonction d'optimisation de la batterie**.

Si cela ne suffit pas, consultez [Don't Kill My App](https://dontkillmyapp.com/) pour savoir comment désactiver les options d'économie de batterie propres à votre appareil.

## Comment voir le nombre d'épisodes/chapitres téléchargés ? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Vous pouvez activer des badges en allant dans <nav to="main_library">, puis dans **Filtre**, et en appuyant sur l'onglet **Affichage**.
Ensuite, en bas, sélectionnez **Badges de téléchargement**.

## Comment regrouper plusieurs entrées dans une même série ? {#how-do-i-group-several-entries-into-one-series}
Appuyez longuement sur les entrées que vous voulez regrouper, appuyez sur **Regrouper en série** et donnez un nom à la série.
La série devient un dossier avec un badge indiquant le nombre d'entrées. Appuyez dessus pour voir ses entrées.

Depuis le menu <nav to="overflow"> du dossier (ou en appuyant longuement dessus), vous pouvez le renommer, lui attribuer une couverture personnalisée ou un collage 2×2, ou le dissocier.

## Comment regrouper ma bibliothèque par source, statut ou tag ? {#how-do-i-group-my-library-by-source-status-or-tag}
Allez dans <nav to="main_library">, ouvrez **Filtre** et sélectionnez l'onglet **Regrouper**.
Vous pouvez regrouper par source, statut, langue, tag ou statut de suivi. Vos catégories ne sont pas modifiées.

## Comment filtrer ma bibliothèque par tags ? {#how-do-i-filter-my-library-by-tags}
Allez dans <nav to="main_library">, ouvrez **Filtre** et développez la section **Tags**.
Appuyez une fois sur un tag pour n'afficher que les entrées qui l'ont, et appuyez de nouveau pour masquer plutôt ces entrées. Appuyez sur **Réinitialiser** pour tous les effacer.

## Comment garder des entrées en haut d'une catégorie ? {#how-do-i-keep-entries-at-the-top-of-a-category}
Appuyez longuement sur les entrées et appuyez sur **Épingler**.
Les entrées épinglées restent toujours au-dessus du reste de leur catégorie et affichent un badge en forme de punaise.

## Comment voir combien de fois j'ai regardé ou lu quelque chose ? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Chaque fois que vous terminez un épisode ou un chapitre, il est comptabilisé, revisionnages et relectures compris.
Dès que le compteur dépasse un, il s'affiche sous la forme `×N` dans la liste des épisodes ou des chapitres.

Vous pouvez aussi trier votre bibliothèque par **Nombre de visionnages** ou **Nombre de lectures**.

## Puis-je afficher les épisodes ou les chapitres sous forme de grille ? {#can-i-show-episodes-or-chapters-as-a-grid}
Oui. Dans une entrée, ouvrez le menu **Filtre** de la liste des épisodes ou des chapitres, allez dans l'onglet **Affichage** et activez **Vue en grille (2 colonnes)**.

## À quelle fréquence la bibliothèque peut-elle se mettre à jour automatiquement ? {#how-often-can-the-library-update-automatically}
Dans <nav to="library">, réglez **Mises à jour automatiques** sous **Mises à jour**.
L'intervalle le plus court est de 12 heures, pour éviter de surcharger les sources.

## Puis-je choisir l'heure de mise à jour de la bibliothèque ? {#can-i-choose-what-time-the-library-updates}
Oui. Dans <nav to="library">, définissez **Mettre à jour à une heure précise** sous **Mises à jour**.
Cette option est disponible pour les intervalles de mise à jour quotidiens ou plus longs.

## Puis-je synchroniser plusieurs appareils ? {#can-i-sync-between-multiple-devices}
**Nekoyomi** ne peut pas synchroniser plusieurs appareils.
Utilisez ses fonctions de [sauvegarde et restauration](/docs/guides/backups), y compris les [sauvegardes automatiques](/docs/guides/backups#enabling-automatic-backups), pour transférer la base de données de vos séries et votre contenu vers un autre appareil.

## Comment ignorer les épisodes en double ? {#how-can-i-ignore-duplicate-episodes}
Vous suivez des séries traduites par plusieurs groupes, ce qui donne des épisodes en double ?

Ajoutez aux favoris ou marquez comme vus les épisodes indésirables, puis ouvrez le menu **Filtre**, assurez-vous d'être sur l'onglet **Filtre**, puis appuyez deux fois sur **Favori** ou une fois sur **Non vus**.

Cela masque les épisodes en favoris ou déjà vus, ce qui vous permet de les passer pendant le visionnage.
Assurez-vous que [Passer les épisodes filtrés](/docs/guides/reader-settings#skip-filtered-chapters) est activé dans <nav to="reader">, dans la section **En lecture**.

Vous pouvez aussi migrer vers une source sans doublons.
Consultez le [guide de migration](/docs/guides/source-migration) pour des instructions détaillées.

## Pourquoi certaines miniatures de couverture sont-elles corrompues ou vides ? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Si des miniatures de couverture semblent corrompues, vides ou cassées, c'est probablement dû à un téléchargement incomplet. Corrigez cela en actualisant les couvertures dans les paramètres.

Actualisez vos couvertures dans <nav to="advanced">, puis appuyez sur **Actualiser les couvertures de la bibliothèque**.

## Pourquoi certains épisodes ont-ils été marqués comme non vus ? {#why-have-some-episodes-been-marked-as-unwatched}
Si certains épisodes d'une série sont marqués comme non vus sans que vous ayez rien fait, cela peut être dû à un changement d'URL.
**Nekoyomi** détecte ces changements et considère ces épisodes comme nouveaux.

## Comment mettre en pause l'historique de visionnage ? {#how-do-i-pause-watching-history}
Activez le **Mode navigation privée** via <nav to="incognito-mode">.
Tant qu'il est activé, une notification s'affiche. Appuyez sur **Désactiver le mode incognito** dans celle-ci pour le désactiver.

## Puis-je supprimer automatiquement l'ancien historique ? {#can-i-delete-old-history-automatically}
Oui. Dans <nav to="data-and-storage">, réglez **Supprimer automatiquement l'historique datant de plus de** sur la durée souhaitée.
L'historique de lecture et de visionnage plus ancien est alors supprimé automatiquement.

## Comment ne lire que les épisodes téléchargés ? {#how-do-i-only-read-downloaded-episodes}
Activez **Téléchargés uniquement** via <nav to="downloaded-only">.

## Pourquoi ne puis-je pas désactiver le filtre Téléchargé ? {#why-can-t-i-disable-the-downloaded-filter}
Désactivez **Téléchargés uniquement** via <nav to="downloaded-only">.
