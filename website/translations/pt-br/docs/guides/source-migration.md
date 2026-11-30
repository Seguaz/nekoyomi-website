---
title: Migração de fontes
titleTemplate: Guias
description: A migração é o processo de mover séries entre fontes sem perder o progresso.
---

# Migração de fontes {#source-migration}
A migração é o processo de mover séries entre fontes sem perder o progresso. Ela é usada principalmente quando uma fonte não está mais acessível ou quando outra fonte está mais atualizada.

::: warning
Sempre tenha um backup, caso algo inesperado aconteça.
:::

::: danger
Os episódios/capítulos baixados não são transferidos nas migrações.

Migrações com episódios/capítulos baixados podem deixar os downloads para trás.
Você vai precisar removê-los manualmente com um gerenciador de arquivos.
:::

## Guia de migração {#migration-guide}

::::tabs
==Nekoyomi
### Migrando a partir da série {#migrating-from-series}

1. Toque em uma **série** na sua biblioteca.
1. Toque em **Mais opções** -> **Migrar**.
    > O **Nekoyomi** fará uma pesquisa global em todas as fontes que você tem instaladas e ativadas.
1. Selecione as **Fontes** em que você quer pesquisar e _para_ as quais quer migrar, e toque na seta no canto inferior direito.
1. Aguarde até a série ser encontrada, selecione _concluído_ no canto superior direito e pronto.

    > Se uma série não for encontrada ou estiver errada, você pode pesquisá-la manualmente tocando em Mais opções -> **Pesquisar manualmente**

### Migrando a partir da fonte {#migrating-from-source}

1. Toque em Navegar na barra de navegação inferior.
1. Abra a aba **Migrar Animes**, **Migrar Mangás** ou **Migrar novels**, no topo.
1. Selecione a **Fonte** _da_ qual você quer migrar.
1. Toque na **Série** que você quer migrar _dessa_ **Fonte**.

    > O **Nekoyomi** fará uma pesquisa global em todas as fontes que você tem instaladas e ativadas.
1. Selecione a **Fonte** _para_ a qual você quer migrar tocando na miniatura da **Série**.
1. Escolha quais dados você quer transferir e pronto.

### Migrando várias séries de uma vez {#migrating-several-series-at-once}

1. Toque em Navegar na barra de navegação inferior e abra a aba **Migrar Animes**, **Migrar Mangás** ou **Migrar novels**.
1. Selecione a **Fonte** _da_ qual você quer migrar.
1. Mantenha pressionada uma **Série** para começar a selecionar e depois toque nas outras séries que você quer migrar (ou use **Selecionar tudo**).
1. Toque na seta **Migrar** na barra de ferramentas. O **Nekoyomi** pesquisa cada série nas suas fontes e mostra a melhor correspondência que encontrar.
1. Revise os resultados. Toque no menu <nav to="overflow"> de qualquer cartão para escolher manualmente outra correspondência ou para pular essa série.
1. Toque em **Migrar tudo**.
1. Em **Selecione os dados para incluir**, escolha o que transferir (como **Capítulos** ou **Episódios**, **Categorias** e **Capa personalizada**) e se quer **Deletar os disponíveis offline** da série antiga.
1. Toque em **Migrar** para substituir a série antiga, ou em **Copiar** para manter as duas.

::::

## Prioridade de fontes {#source-priority}

Você pode escolher a ordem em que as fontes são pesquisadas durante a migração.

1. Em uma tela de migração, abra **Prioridade de fontes**.
1. Arraste suas fontes preferidas para o topo. As correspondências são procuradas primeiro nelas e depois nas demais.
1. Desmarque uma fonte para pulá-la e use os chips de idioma para mostrar apenas as fontes de um determinado idioma.

A mesma ordem é usada pela [fonte alternativa automática](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) no player de vídeo.

::: tip
A migração respeita os tipos de conteúdo: as novels só são associadas a fontes de novels, e os mangás só a fontes de mangá.
:::
