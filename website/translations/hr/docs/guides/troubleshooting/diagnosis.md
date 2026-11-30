---
title: Dijagnostika
titleTemplate: Rješavanje problema - Vodiči
description: Imate problema s izvorom ili aplikacijom? Slijedite ove korake kako biste otkrili uzrok i pronašli rješenje.
---

# Dijagnostika {#diagnosis}

Imate problema s izvorom ili aplikacijom?
Slijedite ove korake kako biste otkrili uzrok i pronašli rješenje.

## Osnovna dijagnostika {#primary-diagnosis}

1. **Ažurirajte proširenja**: Provjerite ima li ažuriranja u <nav to="extensions">; ne bi smjelo biti ažuriranja na čekanju.
1. **Ažurirajte aplikaciju**: Idite na <nav to="about"> i dodirnite **Traži nove verzije**.
1. **Ručno osvježite seriju**: Povucite prema dolje da biste ručno osvježili problematičnu seriju.
1. **Isprobajte druge serije**: Pokušajte s drugim serijama iz istog izvora.
1. **Ažurirajte WebView**: Provjerite je li vaš WebView ažuran.
1. **Javni WebView**: Pokušajte otvoriti seriju u javnom WebViewu. Ako je potrebno, pričekajte CAPTCHA provjeru ili Cloudflare zaštitu.
1. **Promijenite vezu**: Promijenite mrežu (Wi-Fi, mobilni podaci, VPN) i provjerite je li se IP adresa promijenila.
1. **Zajednička provjera**: Zamolite druge da pokušaju ponoviti pogrešku.
1. **Stanje izvora**: Provjerite stanje izvora u pregledniku.
1. **Gumb za ponovni pokušaj**: Potražite gumb za ponovni pokušaj na stranici serije.
1. **Napredne postavke**: U <nav to="advanced"> isprobajte ove opcije:
   - Isprazni predmemoriju
   - Ukloni kolačiće
   - Isprazni bazu podataka
   - DNS preko HTTPS-a
1. **Problemi s preuzimanjem**: Izbrišite red čekanja i ponovno pokrenite preuzimanja.
1. **Ponovno pokrenite Nekoyomi**: Prisilno zatvorite aplikaciju i ponovno je otvorite.

Ako vam je neko od ovih rješenja pomoglo, idite na [Problem samo kod vas](#personalized-issue).
Ako problem nemate samo vi, idite na [Raširen problem](#widespread-issue).

Ako vam nijedno od ovih rješenja ne pomogne, pokušajte pitati na našem [Discord poslužitelju](https://discord.gg/ZAUadQD5EM).

Najprije provjerite Discord kanale kako biste vidjeli je li vaš problem već poznat.
Ako nije naveden, navedite verziju aplikacije te izvor, anime i epizodu s kojima imate problem.

::: tip Ažuriranje proširenja možda će riješiti vaš problem
Pričekajte ažuriranje proširenja ili provjerite postoji li, ako to već niste učinili.
Za ažuriranja nema predviđenih rokova.
:::

## Problem samo kod vas {#personalized-issue}
Ako ste jedini koji ima problem, možda nailazite na [Cloudflare](/docs/guides/troubleshooting/#cloudflare) zaštitu, blokiranje IP adrese ili druge protumjere koje vlasnici web-stranica postavljaju protiv programa poput **Nekoyomija**.

**Da biste smanjili buduće probleme:**
- Izbjegavajte preuzimanja iz tog izvora.
- Smanjite broj serija iz tog izvora u svojoj biblioteci.

::: warning
Ovo su opće smjernice jer svaka web-stranica ima vlastita neobjavljena ograničenja i okidače.
:::

## Raširen problem {#widespread-issue}
Kada problem imaju svi, uzrok može biti u proširenju ili aplikaciji:

1. Provjerite [otvorene prijave problema](https://github.com/Seguaz/Nekoyomi/issues)
2. Provjerite [zatvorene prijave problema](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed) za slučaj da je problem riješen, ali rješenje još nije objavljeno.
3. Ako ga ne pronađete, otvorite novu prijavu problema.

::: warning
Ako je problem u samoj web-stranici, jedino je rješenje strpljivo čekati da ponovno proradi.
:::
