---
title: Light novels
titleTemplate: Guias
description: Como adicionar fontes de novels, ler light novels em texto e organizar a sua biblioteca de novels no Nekoyomi.
---

# Light novels {#light-novels}

O **Nekoyomi** trata as light novels como um tipo de conteúdo próprio, ao lado do anime e do manga.
As novels têm uma biblioteca separada, categorias separadas e secções próprias em Atualizações e Histórico, e abrem num leitor de texto pensado para longas sessões de leitura.

## Mostrar o separador Novels {#show-the-novels-tab}

Por predefinição, as instalações novas e existentes não mostram o separador **Novels** na barra inferior.
Enquanto não o adicionar, pode abrir a biblioteca de novels a partir do separador <nav to="main_more">.

Para o adicionar à barra inferior:

1. Vá a <nav to="appearance"> -> **Estilo de navegação**.
1. Marque **Novels** e arraste-o para a posição que pretende.

## Adicionar fontes de novels {#add-novel-sources}

As fontes de novels vêm de repositórios de extensões de novels, tal como as fontes de manga e anime.

1. Vá a <nav to="browse"> -> **Repositórios de extensão de novels**.
    > Também pode abrir o separador **Extensões de novels** em <nav to="main_browse"> e tocar no botão para adicionar um repositório.
1. Cole o URL do repositório (normalmente termina em `index.min.json`).
1. Abra o separador **Extensões de novels** em <nav to="main_browse"> e instale as extensões que pretende.
1. As fontes instaladas aparecem no separador **Fontes de novels**.

::: warning Formato do repositório
O Nekoyomi usa repositórios de novels no formato **tsundoku / NovelSourcery** (`index.min.json` ou `index.pb`).
Os repositórios criados para outras aplicações, como o Mangayomi ou o LNReader, usam um formato diferente e não podem ser adicionados.
:::

::: tip
A ação **Filtro** nos separadores de fontes e extensões de novels só lista idiomas de novels.
:::

## Leitura {#reading}

As novels abrem automaticamente no leitor de texto.
Percorra o texto para ler dentro de uma secção e deslize para passar de uma secção para outra. As ilustrações e as capas dos capítulos são mostradas no meio do texto.
Um capítulo é marcado como lido quando chega ao fim do texto, e não quando o abre.

### Definições do leitor {#reader-settings}

Abra as definições do leitor (o botão ⚙ no menu do leitor) para personalizar o texto.

No separador **Modo de leitura**, pode alterar:

- **Tamanho do texto**.
- **Tipo de letra**: serif, sans ou mono.
- **Espaçamento entre linhas** e **Margens**.
- **Justificar texto**.

No separador **Geral**, pode escolher a cor de fundo, incluindo **Bege**, um fundo quente semelhante a papel, com texto em sépia.

### Deslocamento automático {#auto-scroll}

1. Toque no botão ▶ **Deslocamento automático** no menu do leitor.
1. Ajuste a velocidade com **Velocidade do deslocamento automático** no separador **Modo de leitura** das definições do leitor.

Enquanto o deslocamento automático estiver ativo, o ecrã mantém-se ligado.
Toque no ecrã para o pausar. Deslizar apenas o pausa por um momento, e depois continua.
Quando um capítulo termina, continua para o seguinte e para no fim do último capítulo.

## Transferências {#downloads}

Os capítulos de novels podem ser transferidos tal como os capítulos de manga, e os capítulos transferidos podem ser lidos offline.

## Novels locais {#local-novels}

Para ler os seus próprios ficheiros `.epub`, use a **Fonte local de novels** no separador **Fontes de novels**.

### Importar a partir da aplicação {#importing-from-the-app}

1. Abra a **Fonte local de novels**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Introduza um título, adicione os ficheiros `.epub` (ou uma pasta inteira) e confirme.

### Adicionar ficheiros manualmente {#adding-files-manually}

Também pode colocar novels na pasta `localnovel` dentro do seu local de armazenamento (por exemplo, `/Nekoyomi/localnovel/`), com uma pasta por novel:

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

Os ficheiros EPUB na fonte local de novels contam como novels: vão para a biblioteca, as atualizações e o histórico de novels, e abrem no leitor de texto.

## Organizar as suas novels {#organizing-your-novels}

- **Categorias:** as categorias de novels são independentes das de manga. Faça a gestão delas em <nav to="categories"> -> **Novels**.
- **Definições da biblioteca:** os filtros, os filtros por etiquetas, o agrupamento, a fixação, o número de colunas e as [séries personalizadas](/docs/faq/library#how-do-i-group-several-entries-into-one-series) funcionam da mesma forma que na biblioteca de manga, mas são guardados separadamente.
- **Atualizações e histórico:** as novels têm o seu próprio subseparador **Novels** em Atualizações e Histórico.
- **Atualizações da biblioteca:** atualizar a biblioteca de novels só atualiza novels. Para escolher que categorias de novels são incluídas ou excluídas das atualizações automáticas, vá a <nav to="library">.
- **Migração:** use o separador **Migrar novels** em <nav to="main_browse">. As novels só são associadas a fontes de novels.
- **Cópias de segurança:** as novels e as respetivas categorias são incluídas nas suas cópias de segurança.
