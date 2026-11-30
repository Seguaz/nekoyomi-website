---
title: Acompanhamento
titleTemplate: Guias
description: O acompanhamento ajuda-o a acompanhar a sua biblioteca com diferentes serviços online.
---

# Acompanhamento {#tracking}
O acompanhamento permite-lhe enviar automaticamente os capítulos lidos para os serviços de acompanhamento suportados, para que possa registar online o que leu e quando o leu.

## Serviços {#services}

[MyAnimeList](https://myanimelist.net/), [AniList](https://anilist.co/), [MangaUpdates](https://www.mangaupdates.com/), [Shikimori](https://shikimori.one/), [Bangumi](https://bangumi.tv/) e [Kitsu](https://kitsu.io/).

- O acompanhamento é manual para cada entrada.
- Tem de ver a percentagem especificada de um episódio (definida nas definições do reprodutor) para o marcar como visto e o registar, ou ler a última página de um capítulo para o marcar como lido e o registar.
- Defina os capítulos/episódios tocando no contador ou arrastando-o.
- O progresso feito offline é sincronizado quando voltar a estar online.
- A data de início é definida automaticamente.
- O estado de conclusão é atualizado automaticamente.
- O acompanhamento é unidirecional: **Nekoyomi -> serviço de acompanhamento**.

## Serviços avançados {#enhanced-services}

::::tabs
==Komga
- Não é necessário iniciar sessão à parte.
- Acompanhamento automático.
- Funciona apenas com fontes do **Komga**.
- Sincronização bidirecional para capítulos locais.
- Os capítulos lidos manualmente são sincronizados com atraso.
- Acompanhamento automático ao adicionar à biblioteca: <nav to="tracking">.

> Saiba como o configurar no site do [Komga](https://komga.org/).
==Kavita
> Saiba como o configurar no site do [Kavita](https://www.kavitareader.com/).
==Suwayomi
> Saiba como o configurar no site do [Suwayomi](https://suwayomi.org/).
::::

## Light novels {#light-novels}

As novels também têm o botão **Monitorização** e usam os mesmos serviços de acompanhamento que o manga.
No entanto, a maioria dos serviços de acompanhamento deixa as light novels de fora dos resultados de pesquisa, por isso pode não encontrar a novel que está a ler.

## Perguntas gerais {#general-questions}

### Como inicio sessão nos serviços de acompanhamento? {#how-do-i-log-in-to-trackers}
1. Vá a <nav to="tracking">.
1. Toque no serviço pretendido para iniciar sessão.

### Como configuro o acompanhamento de cada série? {#how-do-i-set-up-tracking-for-each-series}
1. Abra a série.
1. Toque em **Monitorização**.
1. Toque em **Adicionar à monitorização** no serviço pretendido.

::: tip
Também pode alterar o termo de pesquisa se não houver nenhuma correspondência.
:::

### Como inicio sessão no Kitsu? {#how-do-i-log-in-with-kitsu}
Para iniciar sessão no Kitsu, tem de usar o seu endereço de email como nome de utilizador.

### Não encontra uma série no MyAnimeList? {#can-t-find-a-series-on-myanimelist}
Se não conseguir encontrar uma série pelo nome, pode procurá-la no MyAnimeList e, depois, pesquisá-la no **Nekoyomi** com o seguinte formato: `id:<id from series URL>`.

Também pode procurar uma série na lista do seu perfil do MAL, pesquisando com o seguinte formato: `my:<series name>`.

::: warning Para sua informação
Issue relacionado no GitHub: [#65](https://git.mihon.tech/tachiyomi/tachiyomi/issues/65)
:::

### Encontrar séries acompanhadas/não acompanhadas na sua biblioteca {#finding-tracked-untracked-series-in-your-library}
Vá a <nav to="main_library"> e, depois, a **Filtro (canto superior direito) -> separador Filtro** e ative **Monitorizado**.
Se tiver sessão iniciada em mais do que um serviço de acompanhamento, ative o serviço que quer incluir ou excluir.
