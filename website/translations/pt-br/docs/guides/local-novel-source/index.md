---
title: Fonte local de novels
titleTemplate: Guias
description: Leia suas próprias light novels em EPUB no Nekoyomi com a fonte local de novels.
---

# Fonte local de novels {#local-novel-source}

Se você tem light novels em arquivos `.epub`, pode lê-las no **Nekoyomi** com a **Fonte local de novels**.
Elas vão para a sua biblioteca, as atualizações e o histórico de novels, e abrem no [leitor de texto](/docs/guides/novels#reading).

## Importando pelo app {#importing-from-the-app}

A forma mais fácil de adicionar novels é importá-las pelo próprio **Nekoyomi**, sem precisar de um gerenciador de arquivos.

1. Abra a aba **Fontes de novels** em <nav to="main_browse"> e toque em **Fonte local de novels**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Digite um título para a novel.
1. Toque em **Adicionar arquivos** ou **Adicionar pasta** e escolha seus arquivos `.epub`. Outros tipos de arquivo são ignorados.
1. Toque em **Importar**, e a novel aparecerá na fonte local de novels.

O **Nekoyomi** copia os arquivos para a pasta `localnovel`, então seus arquivos originais não são alterados.
Para adicionar mais volumes depois, importe-os com o mesmo título.

::: tip Excluindo novels locais
Mantenha pressionada uma novel na fonte local de novels e escolha **Excluir da fonte local** para removê-la junto com os arquivos copiados.
:::

## Criando novels locais {#creating-local-novels}

1. No seu local de armazenamento (por exemplo, `/Nekoyomi/`), deve haver uma pasta `localnovel`. Coloque suas novels dentro dela (por exemplo, `/Nekoyomi/localnovel/`).
1. Agora você deve conseguir acessar as novels na aba **Fontes de novels** de <nav to="main_browse">, em **Fonte local de novels**.

Se você adicionar mais arquivos depois, puxe a lista de capítulos para baixo para atualizá-la.

O formato compatível é `.epub`.

### Estrutura de pastas {#folder-structure}

Cada novel precisa ter a sua própria pasta dentro de `localnovel`. O nome da pasta é o título da novel.
Cada arquivo `.epub` dentro dela é um capítulo, então você pode ter um arquivo por volume.
Os capítulos são numerados a partir dos nomes dos arquivos.

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[seu local de armazenamento]/localnovel</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">[o título da novel]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="Arquivo" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Arquivo" class="tree-icon icon-file">
          <span class="file">Volume 1<span class="file-extension">.epub</span></span>
        </li>
        <li>
          <img src="/img/file.svg" alt="Arquivo" class="tree-icon icon-file">
          <span class="file">Volume 2<span class="file-extension">.epub</span></span>
        </li>
      </ul>
    </li>
    <li>...</li>
  </ul>
</div>
:::

## Capas e detalhes {#covers-and-details}

- **Capa:** uma imagem chamada `cover` (por exemplo, `cover.jpg`) na pasta da novel é usada como capa. Se não houver uma, o **Nekoyomi** usa a primeira imagem do primeiro `.epub` e a salva como `cover.jpg`.
- **Autor e descrição:** são lidos dos arquivos `.epub`.
- **Nomes dos capítulos:** cada capítulo recebe o título salvo no seu `.epub`.

Para definir os detalhes você mesmo, adicione um arquivo `details.json` à pasta da novel (e um arquivo `chapters.json` para os nomes dos capítulos), como explicado no [guia de edição avançada](/docs/guides/local-manga-source/advanced). Funciona da mesma forma para novels.

::: tip
Um `.epub` composto principalmente de imagens (como um volume de mangá) abre no leitor de mangá em vez do leitor de texto.
As novels locais não podem ser baixadas, pois já estão no seu dispositivo.
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
