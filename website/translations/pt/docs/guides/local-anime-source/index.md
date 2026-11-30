---
title: Fonte local de anime
titleTemplate: Guias
description: Para os utilizadores que gostam de transferir e organizar os seus próprios conteúdos.
---

# Fonte local de anime {#local-anime-source}

Se gosta de transferir e organizar os seus conteúdos, vai querer saber como gerir o seu próprio anime no Nekoyomi.

::: warning
Esta página aborda algumas funcionalidades avançadas.
:::

## Importar a partir da aplicação {#importing-from-the-app}

A forma mais fácil de adicionar anime é importá-lo a partir do próprio **Nekoyomi**, sem um gestor de ficheiros.

1. Abra <nav to="sources"> e toque em **Fonte local de anime**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Introduza um título para o anime.
1. Toque em **Adicionar ficheiros** ou **Adicionar pasta** e escolha o que quer importar. Os vídeos dentro de subpastas por episódio são importados como episódios.
1. Confirme e o anime aparece na fonte local de anime.

O **Nekoyomi** copia os ficheiros para a sua pasta `localanime`, por isso os seus ficheiros originais não são alterados.

::: tip Eliminar anime local
Mantenha premido um anime na fonte local de anime e escolha **Eliminar da fonte local** para o remover juntamente com os ficheiros copiados.
Se voltar a importar o mesmo título mais tarde, começa do zero.
:::

## Criar séries locais {#creating-local-series}

1. No local que indicou como local de armazenamento (por exemplo, `/Nekoyomi/`), deverá existir uma pasta `localanime`. Coloque aí as séries com a estrutura correta (por exemplo, `/Nekoyomi/localanime/`).

    > Se adicionar séries em pastas, recomenda-se que adicione um ficheiro chamado `.nomedia` à pasta local, para que as imagens e os vídeos não apareçam na galeria.

1. Deverá agora conseguir aceder às séries em <nav to="sources">, em **Fonte local de anime**.

Se adicionar mais episódios, terá de atualizar manualmente a lista de episódios (deslizando a lista para baixo).

Os formatos de episódio suportados são os ficheiros de vídeo `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` e `.flv`.

### Estrutura de pastas {#folder-structure}

O Nekoyomi requer uma estrutura de pastas específica para que as séries locais sejam processadas corretamente.
O anime local é lido a partir da pasta `localanime`.
Cada série tem de ter uma pasta `Anime`.
Os vídeos são então colocados na pasta do anime.
Consulte abaixo mais informações sobre os ficheiros de arquivo.
Pode usar o seguinte exemplo como referência:

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[o seu local de armazenamento]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título do anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
          <span class="file jpg">ep01<span class="file-extension">.mp4</span></span>
        </li>
        <li>
          <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
          <span class="file jpg">ep02<span class="file-extension">.mkv</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
