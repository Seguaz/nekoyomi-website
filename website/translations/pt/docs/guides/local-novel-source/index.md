---
title: Fonte local de novels
titleTemplate: Guias
description: Leia as suas próprias light novels em EPUB no Nekoyomi com a fonte local de novels.
---

# Fonte local de novels {#local-novel-source}

Se tiver light novels em ficheiros `.epub`, pode lê-las no **Nekoyomi** com a **Fonte local de novels**.
Estas vão para a sua biblioteca, as suas atualizações e o seu histórico de novels, e abrem no [leitor de texto](/docs/guides/novels#reading).

## Importar a partir da aplicação {#importing-from-the-app}

A forma mais fácil de adicionar novels é importá-las a partir do próprio **Nekoyomi**, sem um gestor de ficheiros.

1. Abra o separador **Fontes de novels** em <nav to="main_browse"> e toque em **Fonte local de novels**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Introduza um título para a novel.
1. Toque em **Adicionar ficheiros** ou **Adicionar pasta** e escolha os seus ficheiros `.epub`. Os outros tipos de ficheiro são ignorados.
1. Toque em **Importar** e a novel aparece na fonte local de novels.

O **Nekoyomi** copia os ficheiros para a sua pasta `localnovel`, por isso os seus ficheiros originais não são alterados.
Para adicionar mais volumes mais tarde, importe-os com o mesmo título.

::: tip Eliminar novels locais
Mantenha premida uma novel na fonte local de novels e escolha **Eliminar da fonte local** para a remover juntamente com os ficheiros copiados.
:::

## Criar novels locais {#creating-local-novels}

1. No seu local de armazenamento (por exemplo, `/Nekoyomi/`), deverá existir uma pasta `localnovel`. Coloque aí as suas novels (por exemplo, `/Nekoyomi/localnovel/`).
1. Deverá agora conseguir aceder às novels no separador **Fontes de novels** de <nav to="main_browse">, em **Fonte local de novels**.

Se adicionar mais ficheiros mais tarde, deslize a lista de capítulos para baixo para a atualizar.

O formato suportado é `.epub`.

### Estrutura de pastas {#folder-structure}

Cada novel precisa da sua própria pasta dentro de `localnovel`. O nome da pasta é o título da novel.
Cada ficheiro `.epub` dentro dela é um capítulo, por isso pode ter um ficheiro por volume.
Os capítulos são numerados a partir dos nomes dos ficheiros.

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[o seu local de armazenamento]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título da novel]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Ficheiro" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Ficheiro" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Ficheiro" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Capas e detalhes {#covers-and-details}

- **Capa:** uma imagem chamada `cover` (por exemplo, `cover.jpg`) na pasta da novel é usada como capa. Se não existir, o **Nekoyomi** usa a primeira imagem do primeiro `.epub` e guarda-a como `cover.jpg`.
- **Autor e descrição:** são lidos a partir dos ficheiros `.epub`.
- **Nomes dos capítulos:** cada capítulo recebe o título guardado no respetivo `.epub`.

Para definir os detalhes manualmente, adicione um ficheiro `details.json` à pasta da novel (e um ficheiro `chapters.json` para os nomes dos capítulos), como explicado no [guia de edição avançada](/docs/guides/local-manga-source/advanced). Funciona da mesma forma para as novels.

::: tip
Um `.epub` composto sobretudo por imagens (como um volume de manga) abre no leitor de manga em vez do leitor de texto.
As novels locais não podem ser transferidas, uma vez que já estão no seu dispositivo.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
