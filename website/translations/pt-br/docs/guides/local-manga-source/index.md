---
title: Fonte local
titleTemplate: Guias
description: Para usuários que querem baixar e organizar suas próprias mídias.
---

# Fonte local {#local-source}

Se você gosta de baixar e organizar suas mídias, vai querer saber como gerenciar suas próprias séries no Nekoyomi.

::: warning
Esta página aborda alguns recursos avançados.
:::

## Importando pelo app {#importing-from-the-app}

A forma mais fácil de adicionar séries é importá-las pelo próprio **Nekoyomi**, sem precisar de um gerenciador de arquivos.

1. Abra <nav to="sources"> e toque em **Fonte local**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Digite um título para a série.
1. Toque em **Adicionar arquivos** ou **Adicionar pasta** e escolha o que você quer importar. As subpastas de capítulos são mantidas como capítulos.
1. Confirme, e a série aparecerá na fonte local.

O **Nekoyomi** copia os arquivos para a pasta `local`, então seus arquivos originais não são alterados.

::: tip Excluindo séries locais
Mantenha pressionada uma série na fonte local e escolha **Excluir da fonte local** para removê-la junto com os arquivos copiados.
Se você importar o mesmo título de novo mais tarde, ele começará do zero.
:::

::: tip Light novels
Para novels em texto no formato `.epub`, use a **Fonte local de novels**. Veja o [guia de light novels](/docs/guides/novels#local-novels).
:::

## Criando séries locais {#creating-local-series}

1. No local que você definiu como local de armazenamento (por exemplo, `/Nekoyomi/`), deve haver uma pasta `local`. Coloque dentro dela as séries com a estrutura correta (por exemplo, `/Nekoyomi/local/`).

    > Se você adicionar séries em pastas, é recomendável adicionar um arquivo chamado `.nomedia` à pasta local para que as imagens não apareçam na galeria.

1. Agora você deve conseguir acessar as séries em <nav to="sources">, em **Fonte local**.

Se você adicionar mais capítulos, precisará atualizar manualmente a lista de capítulos (puxando a lista para baixo).

Os formatos de capítulo compatíveis são pastas com imagens dentro (como `.jpg`, `.png` etc.) ou arquivos compactados (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT` e `EPUB`).
Para ler light novels em `.epub` como texto, use a [Fonte local de novels](/docs/guides/local-novel-source/).
Mas espere um desempenho melhor com pastas e com `ZIP`/`CBZ`.

Observe que uma única pasta ou um único arquivo compactado é tratado como um único capítulo. Por exemplo, o Nekoyomi não divide automaticamente um arquivo `EPUB` com vários capítulos em capítulos separados dentro do app.

### Estrutura de pastas {#folder-structure}

O Nekoyomi exige uma estrutura de pastas específica para que as séries locais sejam processadas corretamente.
As séries locais são lidas a partir da pasta `local`.
Cada série precisa ter uma pasta `Series` e uma pasta `Chapter`.
As imagens ficam dentro da pasta do capítulo.
Veja abaixo mais informações sobre arquivos compactados.
Você pode usar o seguinte exemplo como referência:

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[seu local de armazenamento]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título da série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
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

O Nekoyomi verá três capítulos em uma única série.
O caminho até a pasta com as imagens precisa conter tanto o título da série quanto o nome do capítulo (como mostrado acima).

### Arquivos compactados {#archive-files}

Arquivos compactados como `ZIP`/`CBZ` são compatíveis, mas a estrutura de pastas dentro deles não é.
Todas as pastas dentro do arquivo compactado são ignoradas.
Você deve colocar o arquivo compactado dentro da pasta `Series`, e o nome dele se tornará o título do `Chapter`.
Todas as imagens dentro do arquivo, independentemente da estrutura de pastas, se tornarão páginas desse capítulo.

#### Exemplo {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[seu local de armazenamento]/local</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título da série]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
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
