---
title: Light novels
titleTemplate: Guias
description: Como adicionar fontes de novels, ler light novels em formato de texto e organizar sua biblioteca de novels no Nekoyomi.
---

# Light novels {#light-novels}

O **Nekoyomi** trata as light novels como um tipo de conteúdo próprio, ao lado de anime e mangá.
As novels têm biblioteca e categorias separadas e seções próprias em Atualizações e Histórico, e abrem em um leitor de texto feito para longas sessões de leitura.

## Mostrar a aba Novels {#show-the-novels-tab}

Instalações novas e existentes não mostram a aba **Novels** na barra inferior por padrão.
Até você adicioná-la, é possível abrir a biblioteca de novels pela aba <nav to="main_more">.

Para adicioná-la à barra inferior:

1. Vá até <nav to="appearance"> -> **Estilo de navegação**.
1. Marque **Novels** e arraste-a para a posição que você quiser.

## Adicionar fontes de novels {#add-novel-sources}

As fontes de novels vêm de repositórios de extensões de novels, assim como as fontes de mangá e anime.

1. Vá até <nav to="browse"> -> **Repositório de extensões de novels**.
    > Você também pode abrir a aba **Extensões de novels** em <nav to="main_browse"> e tocar no botão para adicionar um repositório.
1. Cole a URL do repositório (normalmente ela termina em `index.min.json`).
1. Abra a aba **Extensões de novels** em <nav to="main_browse"> e instale as extensões que você quiser.
1. As fontes instaladas aparecem na aba **Fontes de novels**.

::: warning Formato do repositório
O Nekoyomi usa repositórios de novels no formato **tsundoku / NovelSourcery** (`index.min.json` ou `index.pb`).
Repositórios feitos para outros apps, como o Mangayomi ou o LNReader, usam um formato diferente e não podem ser adicionados.
:::

::: tip
A ação **Filtrar** nas abas de fontes e extensões de novels mostra apenas idiomas de novels.
:::

## Leitura {#reading}

As novels abrem automaticamente no leitor de texto.
Role a tela para ler dentro de uma seção e deslize para passar de uma seção para outra. As ilustrações e capas dos capítulos aparecem no meio do texto.
Um capítulo é marcado como lido quando você chega ao fim do texto dele, e não quando você o abre.

### Configurações do leitor {#reader-settings}

Abra as configurações do leitor (o botão ⚙ no menu do leitor) para personalizar o texto.

Na aba **Modo de leitura**, você pode alterar:

- **Tamanho do texto**.
- **Fonte**: serif, sans ou mono.
- **Espaçamento entre linhas** e **Margens**.
- **Justificar texto**.

Na aba **Geral**, você pode escolher a cor de fundo, incluindo **Bege**, um fundo quente que lembra papel, com texto em sépia.

### Rolagem automática {#auto-scroll}

1. Toque no botão ▶ **Rolagem automática** no menu do leitor.
1. Ajuste a velocidade em **Velocidade da rolagem automática**, na aba **Modo de leitura** das configurações do leitor.

Enquanto a rolagem automática está ativa, a tela fica ligada.
Toque na tela para pausá-la. Deslizar só a pausa por um instante, e depois ela continua.
Quando um capítulo termina, ela segue para o próximo e para no fim do último capítulo.

## Downloads {#downloads}

Os capítulos de novels podem ser baixados como os capítulos de mangá, e os capítulos baixados podem ser lidos offline.

## Novels locais {#local-novels}

Para ler seus próprios arquivos `.epub`, use a **Fonte local de novels** na aba **Fontes de novels**.

### Importando pelo app {#importing-from-the-app}

1. Abra a **Fonte local de novels**.
1. Toque no botão **Importar** na barra de ferramentas.
1. Digite um título, depois adicione os arquivos `.epub` (ou uma pasta inteira) e confirme.

### Adicionando arquivos manualmente {#adding-files-manually}

Você também pode colocar novels na pasta `localnovel` dentro do seu local de armazenamento (por exemplo, `/Nekoyomi/localnovel/`), com uma pasta por novel:

```
Nekoyomi/
└── localnovel/
    └── Novel title/
        ├── Volume 1.epub
        └── Volume 2.epub
```

Os epubs na fonte local de novels contam como novels: eles vão para a biblioteca, as atualizações e o histórico de novels, e abrem no leitor de texto.

## Organizando suas novels {#organizing-your-novels}

- **Categorias:** as categorias de novels são separadas das de mangá. Gerencie-as em <nav to="categories"> -> **Novels**.
- **Configurações da biblioteca:** filtros, filtros por tags, agrupamento, fixação, número de colunas e [séries personalizadas](/docs/faq/library#how-do-i-group-several-entries-into-one-series) funcionam da mesma forma que na biblioteca de mangás, mas são salvos separadamente.
- **Atualizações e histórico:** as novels têm uma subaba **Novels** própria em Atualizações e Histórico.
- **Atualizações da biblioteca:** atualizar a biblioteca de novels atualiza apenas as novels. Para escolher quais categorias de novels são incluídas ou excluídas das atualizações automáticas, vá até <nav to="library">.
- **Migração:** use a aba **Migrar novels** em <nav to="main_browse">. As novels só são associadas a fontes de novels.
- **Backups:** as novels e as categorias delas são incluídas nos seus backups.
