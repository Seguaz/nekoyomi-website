---
title: Fonte local de anime
titleTemplate: Guias
description: Para usuários que querem baixar e organizar suas próprias mídias.
---

# Fonte local de anime {#local-anime-source}

Se você gosta de baixar e organizar suas mídias, vai querer saber como gerenciar seus próprios animes no Nekoyomi.

::: warning
Esta página aborda alguns recursos avançados.
:::

## Importando pelo app {#importing-from-the-app}

A forma mais fácil de adicionar animes é importá-los pelo próprio **Nekoyomi**, sem precisar de um gerenciador de arquivos.

1. Abra <nav to="sources"> e toque em **Fonte local de anime**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Digite um título para o anime.
1. Toque em **Adicionar arquivos** ou **Adicionar pasta** e escolha o que você quer importar. Os vídeos dentro de subpastas por episódio são importados como episódios.
1. Confirme, e o anime aparecerá na fonte local de anime.

O **Nekoyomi** copia os arquivos para a pasta `localanime`, então seus arquivos originais não são alterados.

::: tip Excluindo animes locais
Mantenha pressionado um anime na fonte local de anime e escolha **Excluir da fonte local** para removê-lo junto com os arquivos copiados.
Se você importar o mesmo título de novo mais tarde, ele começará do zero.
:::

## Criando séries locais {#creating-local-series}

1. No local que você definiu como local de armazenamento (por exemplo, `/Nekoyomi/`), deve haver uma pasta `localanime`. Coloque dentro dela as séries com a estrutura correta (por exemplo, `/Nekoyomi/localanime/`).

    > Se você adicionar séries em pastas, é recomendável adicionar um arquivo chamado `.nomedia` à pasta local para que imagens e vídeos não apareçam na galeria.

1. Agora você deve conseguir acessar as séries em <nav to="sources">, em **Fonte local de anime**.

Se você adicionar mais episódios, precisará atualizar manualmente a lista de episódios (puxando a lista para baixo).

Os formatos de episódio compatíveis são arquivos de vídeo `.mp4`, `.mkv`, `.webm`, `.avi`, `.mov`, `.wmv` e `.flv`.

### Estrutura de pastas {#folder-structure}

O Nekoyomi exige uma estrutura de pastas específica para que as séries locais sejam processadas corretamente.
Os animes locais são lidos a partir da pasta `localanime`.
Cada série precisa ter uma pasta `Anime`.
Os vídeos ficam dentro da pasta do anime.
Veja abaixo mais informações sobre arquivos compactados.
Você pode usar o seguinte exemplo como referência:

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[seu local de armazenamento]/localanime</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título do anime]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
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
