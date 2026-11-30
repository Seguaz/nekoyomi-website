---
title: Fonte local
titleTemplate: Guias
description: Para os utilizadores que gostam de transferir e organizar os seus próprios conteúdos.
---

# Fonte local {#local-source}

Se gosta de transferir e organizar os seus conteúdos, vai querer saber como gerir as suas próprias séries no Nekoyomi.

::: warning
Esta página aborda algumas funcionalidades avançadas.
:::

## Importar a partir da aplicação {#importing-from-the-app}

A forma mais fácil de adicionar séries é importá-las a partir do próprio **Nekoyomi**, sem um gestor de ficheiros.

1. Abra <nav to="sources"> e toque em **Fonte local**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Introduza um título para a série.
1. Toque em **Adicionar ficheiros** ou **Adicionar pasta** e escolha o que quer importar. As subpastas de capítulos são mantidas como capítulos.
1. Confirme e a série aparece na fonte local.

O **Nekoyomi** copia os ficheiros para a sua pasta `local`, por isso os seus ficheiros originais não são alterados.

::: tip Eliminar séries locais
Mantenha premida uma série na fonte local e escolha **Eliminar da fonte local** para a remover juntamente com os ficheiros copiados.
Se voltar a importar o mesmo título mais tarde, começa do zero.
:::

::: tip Light novels
Para novels de texto no formato `.epub`, use antes a **Fonte local de novels**. Consulte o [guia de light novels](/docs/guides/novels#local-novels).
:::

## Criar séries locais {#creating-local-series}

1. No local que indicou como local de armazenamento (por exemplo, `/Nekoyomi/`), deverá existir uma pasta `local`. Coloque aí as séries com a estrutura correta (por exemplo, `/Nekoyomi/local/`).

    > Se adicionar séries em pastas, recomenda-se que adicione um ficheiro chamado `.nomedia` à pasta local, para que as imagens não apareçam na galeria.

1. Deverá agora conseguir aceder às séries em <nav to="sources">, em **Fonte local**.

Se adicionar mais capítulos, terá de atualizar manualmente a lista de capítulos (deslizando a lista para baixo).

Os formatos de capítulo suportados são pastas com imagens (como `.jpg`, `.png`, etc.) ou ficheiros de arquivo (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` e `EPUB`).
Para ler light novels em `.epub` como texto, use antes a [Fonte local de novels](/docs/guides/local-novel-source/).
No entanto, conte com um melhor desempenho com pastas e com `ZIP`/`CBZ`.

Tenha em conta que uma única pasta ou ficheiro de arquivo é tratado como um único capítulo. Por exemplo, o Nekoyomi não divide automaticamente um ficheiro `EPUB` com vários capítulos em capítulos separados dentro da aplicação.

### Estrutura de pastas {#folder-structure}

O Nekoyomi requer uma estrutura de pastas específica para que as séries locais sejam processadas corretamente.
As séries locais são lidas a partir da pasta `local`.
Cada série tem de ter uma pasta `Series` e uma pasta `Chapter`.
As imagens são então colocadas na pasta do capítulo.
Consulte abaixo mais informações sobre os ficheiros de arquivo.
Pode usar o seguinte exemplo como referência:

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[o seu local de armazenamento]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título da série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

O Nekoyomi vê três capítulos numa única série.
O caminho para a pasta com as imagens tem de conter tanto o título da série como o nome do capítulo (como se vê acima).

### Ficheiros de arquivo {#archive-files}

Os ficheiros de arquivo como `ZIP`/`CBZ` são suportados, mas a estrutura de pastas dentro deles não é.
Todas as pastas dentro do ficheiro de arquivo são ignoradas.
Tem de colocar o arquivo dentro da pasta `Series`, e o seu nome passa a ser o título do `Chapter`.
Todas as imagens dentro do arquivo, independentemente da estrutura de pastas, passam a ser páginas desse capítulo.

#### Exemplo {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[o seu local de armazenamento]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título da série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
