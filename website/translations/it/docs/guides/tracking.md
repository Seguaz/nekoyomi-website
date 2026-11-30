---
title: Tracciamento
titleTemplate: Guide
description: Il tracciamento ti aiuta a tenere traccia della tua libreria con diversi servizi online.
---

# Tracciamento {#tracking}
Il tracciamento ti aiuta a inviare automaticamente i capitoli letti ai tracker supportati, così puoi tenere traccia online di cosa hai letto e quando.

## Servizi {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) e [Kitsu](https://kitsu.io/).

- Il tracciamento si attiva manualmente per ogni voce.
- Per segnare un episodio come visto e tracciarlo devi guardarne una determinata percentuale (impostata nelle Impostazioni del player); per segnare un capitolo come letto e tracciarlo devi leggerne l'ultima pagina.
- Imposta capitoli/episodi toccando o trascinando il selettore.
- I progressi fatti offline vengono sincronizzati quando torni online.
- La data di inizio viene impostata automaticamente.
- Lo stato di completamento si aggiorna automaticamente.
- Il tracciamento è unidirezionale: **Nekoyomi -> Tracker**.

## Servizi avanzati {#enhanced-services}

::::tabs
==Komga
- Non serve un accesso separato.
- Tracciamento automatico.
- Funziona solo con le fonti **Komga**.
- Sincronizzazione bidirezionale per i capitoli locali.
- I capitoli letti manualmente vengono sincronizzati con un certo ritardo.
- Tracciamento automatico all'aggiunta alla libreria: <nav to="tracking">.

> Scopri come configurarlo sul sito di [Komga](https://komga.org/).
==Kavita
> Scopri come configurarlo sul sito di [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Scopri come configurarlo sul sito di [Suwayomi](https://suwayomi.org/).
::::

## Light novel {#light-novels}

Anche i romanzi hanno il pulsante **Tracciamento** e usano gli stessi tracker dei manga.
Tuttavia, la maggior parte dei tracker esclude le light novel dai risultati di ricerca, quindi potresti non trovare il romanzo che stai leggendo.

## Domande generali {#general-questions}

### Come accedo ai tracker? {#how-do-i-log-in-to-trackers}
1. Vai in <nav to="tracking">.
1. Tocca il tracker che vuoi per iniziare l'accesso.

### Come imposto il tracciamento per ogni serie? {#how-do-i-set-up-tracking-for-each-series}
1. Apri la serie.
1. Tocca **Tracciamento**.
1. Tocca **Aggiungi tracking** per il servizio che vuoi.

::: tip
Se non ci sono corrispondenze, puoi anche modificare la query di ricerca.
:::

### Come accedo con Kitsu? {#how-do-i-log-in-with-kitsu}
Per accedere con Kitsu, devi usare il tuo indirizzo email come nome utente.

### Non trovi una serie su MyAnimeList? {#can-t-find-a-series-on-myanimelist}
Se non riesci a trovare una serie per nome, puoi cercarla su MyAnimeList e poi cercarla in **Nekoyomi** usando il seguente formato: `id:<id from series URL>`.

Puoi anche cercare una serie nella lista del tuo profilo MAL usando il seguente formato: `my:<series name>`.

::: warning Per tua informazione
Issue di GitHub correlata: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Trovare le serie tracciate/non tracciate nella libreria {#finding-tracked-untracked-series-in-your-library}
Vai in <nav to="main_library">, poi in **Filtro (in alto a destra) -> scheda Filtro**, quindi attiva o disattiva **Tracciati**.
Se hai effettuato l'accesso a più di un tracker, attiva o disattiva il tracker che vuoi includere o escludere.
