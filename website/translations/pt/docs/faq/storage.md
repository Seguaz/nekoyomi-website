---
title: Armazenamento
titleTemplate: Perguntas frequentes
description: Compreender as permissões de armazenamento.
---

# Local de armazenamento {#storage-location}

O Nekoyomi gere várias coisas dentro de um local de armazenamento selecionado, incluindo as cópias de segurança automáticas, as transferências de capítulos e a fonte local.

O exemplo seguinte ilustra a estrutura de pastas:

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[o local de armazenamento que selecionou]</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Ficheiro" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Ficheiro" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Nome da fonte (IDIOMA)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
                <span class="folder dynamic">Título do anime</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
                <span class="folder dynamic">Título da série</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título do anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título de outro anime</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="Vídeo" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título da série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título de outra série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Ficheiro comprimido" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Título da novel</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Ficheiro" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Ficheiro" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Ficheiro de tipo de letra" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Ficheiro de tipo de letra" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Ficheiro de script" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Ficheiro de configuração de script" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Os prefixos dos nomes dos ficheiros de cópia de segurança são exclusivos da aplicação, para evitar possíveis conflitos entre forks.

## Migrar a partir da v0.14.x ou anterior {#migrating-from-v0-14-x-or-earlier}

Se antes usava os locais predefinidos, basta selecionar a pasta `Nekoyomi` existente.

::: warning
Se já tiver uma pasta `downloads`, deve selecionar a respetiva pasta principal (se aplicável; evite escolher a raiz do armazenamento) ou mover as suas transferências para um novo local.

Repare no exemplo ilustrado acima, em que `downloads` é uma pasta _dentro_ do local que está a ser definido e as pastas de cada fonte estão _dentro_ dessa pasta `downloads`.
:::

Se precisar de mudar o local de armazenamento ou se tiver movido ficheiros fora da aplicação, poderá ter de obrigar a aplicação a verificar novamente os ficheiros: vá a <nav to="data-and-storage"> (ou a <nav to="advanced">) e toque em **Reindexar descargas**.

# Armazenamento delimitado (Scoped Storage) {#scoped-storage}

Desde o Android 11, a maioria das aplicações é obrigada a usar o [Scoped Storage](https://developer.android.com/about/versions/11/privacy/storage), para maior segurança dos utilizadores, de modo a que as aplicações não possam ler tudo o que está no dispositivo.

A introdução do **Scoped Storage** afeta várias funções relacionadas com o armazenamento no **Nekoyomi**.
Estas funções podem tornar-se mais lentas devido à latência inerente ao **Scoped Storage**, como é explicado em detalhe [aqui](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Isto pode afetar tarefas como eliminar capítulos, os tempos de carregamento da biblioteca, o acesso a ficheiros locais como as transferências ou a fonte local, entre outras. Como sempre, se a latência for uma preocupação, recomenda-se usar o armazenamento interno em vez de cartões SD.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
