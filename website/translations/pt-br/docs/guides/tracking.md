---
title: Monitoramento
titleTemplate: Guias
description: O monitoramento ajuda a acompanhar sua biblioteca em diferentes serviços online.
---

# Monitoramento {#tracking}
O monitoramento ajuda você a enviar automaticamente os capítulos lidos para os serviços de monitoramento compatíveis, para que você possa acompanhar online o que leu e quando.

## Serviços {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) e [Kitsu](https://kitsu.io/).

- O monitoramento é configurado manualmente para cada entrada.
- Você precisa assistir à porcentagem definida do episódio (configurada nas Configurações do player) para marcá-lo como visto e monitorá-lo, ou ler a última página de um capítulo para marcá-lo como lido e monitorá-lo.
- Defina os capítulos/episódios tocando no contador ou arrastando-o.
- O progresso offline é sincronizado quando você fica online.
- A data de início é definida automaticamente.
- O status de conclusão é atualizado automaticamente.
- O monitoramento é unidirecional: **Nekoyomi -> serviço de monitoramento**.

## Serviços avançados {#enhanced-services}

::::tabs
==Komga
- Não é preciso fazer login separado.
- Monitoramento automático.
- Funciona apenas com fontes do **Komga**.
- Sincronização bidirecional para capítulos locais.
- Capítulos lidos manualmente são sincronizados com atraso.
- Monitoramento automático ao adicionar à biblioteca: <nav to="tracking">.

> Saiba como configurá-lo no site do [Komga](https://komga.org/).
==Kavita
> Saiba como configurá-lo no site do [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Saiba como configurá-lo no site do [Suwayomi](https://suwayomi.org/).
::::

## Light novels {#light-novels}

As novels também têm o botão **Monitoramento** e usam os mesmos serviços de monitoramento que os mangás.
No entanto, a maioria dos serviços de monitoramento deixa as light novels de fora dos resultados de pesquisa, então talvez você não encontre a novel que está lendo.

## Perguntas gerais {#general-questions}

### Como faço login nos serviços de monitoramento? {#how-do-i-log-in-to-trackers}
1. Vá até <nav to="tracking">.
1. Toque no serviço de monitoramento desejado para iniciar o login.

### Como configuro o monitoramento de cada série? {#how-do-i-set-up-tracking-for-each-series}
1. Abra a série.
1. Toque em **Monitoramento**.
1. Toque em **Adicionar monitoramento** no serviço desejado.

::: tip
Você também pode alterar o termo de pesquisa se não houver correspondência.
:::

### Como faço login no Kitsu? {#how-do-i-log-in-with-kitsu}
Para fazer login no Kitsu, você precisa usar seu endereço de e-mail como nome de usuário.

### Não encontra uma série no MyAnimeList? {#can-t-find-a-series-on-myanimelist}
Se não conseguir encontrar uma série pelo nome, você pode procurá-la no MyAnimeList e depois pesquisá-la no **Nekoyomi** usando o seguinte formato: `id:<id from series URL>`.

Você também pode procurar uma série na lista do seu perfil do MAL pesquisando no seguinte formato: `my:<series name>`.

::: warning Para sua informação
Issue relacionada no GitHub: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Encontrando séries monitoradas/não monitoradas na sua biblioteca {#finding-tracked-untracked-series-in-your-library}
Vá até <nav to="main_library">, depois em **Filtrar (canto superior direito) -> aba Filtrar** e ative **Monitorado**.
Se você estiver conectado a mais de um serviço de monitoramento, ative o serviço que quer incluir ou excluir.
