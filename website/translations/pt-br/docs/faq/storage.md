---
title: Armazenamento
titleTemplate: Perguntas frequentes
description: Entendendo as permissões de armazenamento.
---

# Local de armazenamento {#storage-location}

O Nekoyomi gerencia várias coisas dentro de um local de armazenamento selecionado, incluindo backups automáticos, downloads de capítulos e a fonte local.

O exemplo abaixo mostra a estrutura de pastas:

:::info Exemplo
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
    <span class="folder root">[o local de armazenamento que você selecionou]</span>
    <li>
      <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Arquivo" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="Arquivo" class="tree-icon icon-tachiyomi">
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
                    <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-cbz">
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
          <span class="folder dynamic">Outro título de anime</span>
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
              <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder dynamic">Outro título de série</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="Arquivo compactado" class="tree-icon icon-cbz">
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
              <img src="/img/file.svg" alt="Arquivo" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="Arquivo" class="tree-icon icon-epub">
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
              <img src="/img/zip.svg" alt="Arquivo de fonte" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="Arquivo de fonte" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Arquivo de script" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="Pasta" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="Arquivo de configuração de script" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Os prefixos dos nomes dos arquivos de backup são exclusivos do app, para evitar possíveis conflitos entre forks.

## Migrando da v0.14.x ou anterior {#migrating-from-v0-14-x-or-earlier}

Se você usava os locais padrão antes, basta selecionar a pasta `Nekoyomi` existente.

::: warning
Se você já tem uma pasta `downloads`, deve selecionar a pasta que a contém (se for o caso; evite escolher a raiz do armazenamento) ou mover seus downloads para um novo local.

Observe, no exemplo ilustrado acima, que `downloads` é uma pasta _dentro_ do local que está sendo definido, e que as pastas de cada fonte ficam _dentro_ dessa pasta `downloads`.
:::

Se você precisar mudar o local de armazenamento ou tiver movido arquivos por fora do app, talvez seja necessário forçar o app a verificar os arquivos novamente acessando <nav to="data-and-storage"> (ou <nav to="advanced">) e tocando em **Invalidar o índice de downloads**.

# Armazenamento com escopo {#scoped-storage}

Desde o Android 11, a maioria dos apps é obrigada a usar o [armazenamento com escopo](https://developer.android.com/about/versions/11/privacy/storage) para dar mais segurança aos usuários, de modo que os apps não consigam ler tudo o que há no dispositivo.

A introdução do **armazenamento com escopo** afeta várias funções relacionadas ao armazenamento no **Nekoyomi**.
Essas funções podem ficar mais lentas por causa da latência própria do **armazenamento com escopo**, como explicado em detalhes [aqui](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/).

Isso pode afetar tarefas como excluir capítulos, o tempo de carregamento da biblioteca, o acesso a arquivos locais como downloads ou a fonte local, entre outras. Como sempre, se a latência for uma preocupação, é recomendável usar o armazenamento interno em vez de cartões SD.

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
