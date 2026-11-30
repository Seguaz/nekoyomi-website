---
title: Migração de fontes
titleTemplate: Guias
description: A migração é o processo de mover séries entre fontes sem perder o progresso.
---

# Migração de fontes {#source-migration}
A migração é o processo de mover séries entre fontes sem perder o progresso. É usada sobretudo quando uma fonte deixa de estar acessível ou quando outra fonte está mais atualizada.

::: warning
Certifique-se sempre de que tem uma cópia de segurança, para o caso de acontecer algo inesperado.
:::

::: danger
Os episódios/capítulos transferidos não são mantidos nas migrações.

As migrações de séries com episódios/capítulos transferidos podem deixar as transferências para trás.
Terá de as remover manualmente com um gestor de ficheiros.
:::

## Guia de migração {#migration-guide}

::::tabs
==Nekoyomi
### Migrar a partir de uma série {#migrating-from-series}

1. Toque numa **série** da sua biblioteca.
1. Toque em **Mais opções** -> **Migrar**.
    > O **Nekoyomi** faz uma procura geral em todas as fontes que tem instaladas e ativadas.
1. Selecione as **fontes** em que quer procurar e _para_ as quais quer migrar e toque na seta no canto inferior direito.
1. Aguarde até que a série seja encontrada, selecione _concluído_ no canto superior direito e está feito.

    > Se uma série não for encontrada ou estiver errada, pode procurá-la manualmente tocando em Mais opções -> **Procurar manualmente**

### Migrar a partir de uma fonte {#migrating-from-source}

1. Toque em Navegar na barra de navegação inferior.
1. Abra o separador **Migrar Animes**, **Migrar Mangás** ou **Migrar novels**, no topo.
1. Selecione a **fonte** _a partir da_ qual quer migrar.
1. Toque na **série** que quer migrar _a partir dessa_ **fonte**.

    > O **Nekoyomi** faz uma procura geral em todas as fontes que tem instaladas e ativadas.
1. Selecione a **fonte** _para_ a qual quer migrar, tocando na miniatura da **série**.
1. Escolha que dados quer passar para a nova série e está feito.

### Migrar várias séries de uma só vez {#migrating-several-series-at-once}

1. Toque em Navegar na barra de navegação inferior e abra o separador **Migrar Animes**, **Migrar Mangás** ou **Migrar novels**.
1. Selecione a **fonte** _a partir da_ qual quer migrar.
1. Mantenha premida uma **série** para começar a selecionar e, depois, toque nas outras séries que quer migrar (ou use **Selecionar tudo**).
1. Toque na seta **Migrar** na barra de ferramentas. O **Nekoyomi** procura cada série nas suas fontes e mostra a melhor correspondência que encontrar.
1. Reveja os resultados. Toque no menu <nav to="overflow"> de qualquer cartão para escolher manualmente outra correspondência ou para ignorar essa série.
1. Toque em **Migrar tudo**.
1. Em **Selecione dados para incluir**, escolha o que quer levar (como **Capítulos** ou **Episódios**, **Categorias** e **Capa personalizada**) e se quer apagar os ficheiros transferidos da série antiga com **Apagar download**.
1. Toque em **Migrar** para substituir a série antiga, ou em **Copiar** para manter ambas.

::::

## Prioridade das fontes {#source-priority}

Pode escolher a ordem pela qual as fontes são pesquisadas durante a migração.

1. Num ecrã de migração, abra **Prioridade das fontes**.
1. Arraste as suas fontes preferidas para o topo. As correspondências são procuradas primeiro nessas fontes e, depois, nas restantes.
1. Desmarque uma fonte para a ignorar e use os chips de idioma para mostrar apenas as fontes de um determinado idioma.

A mesma ordem é usada pela [fonte alternativa automática](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) no reprodutor de vídeo.

::: tip
A migração respeita os tipos de conteúdo: as novels só são associadas a fontes de novels e o manga só a fontes de manga.
:::
