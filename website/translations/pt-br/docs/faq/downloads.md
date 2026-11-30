---
title: Downloads
titleTemplate: Perguntas frequentes
description: Perguntas frequentes sobre downloads.
---

# Downloads {#downloads}
Perguntas frequentes sobre downloads.

## Como baixo vários capítulos/episódios ou séries ao mesmo tempo? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
O app não oferece downloads paralelos de uma mesma fonte, para evitar possíveis bloqueios de IP por excesso de requisições.
Embora isso possa afetar a velocidade, é preferível a deixar uma fonte inacessível.

Observe que o Nekoyomi baixa de até cinco fontes diferentes em paralelo.

## Por que meus downloads pararam no meio? {#why-did-my-downloads-stop-midway}
Downloads que param no meio podem estar relacionados a problemas de conexão com a internet ou a problemas na fonte.
O **Nekoyomi** envia notificações sobre os erros encontrados durante as tentativas de download.

Se você perder a conexão, os downloads são pausados e retomados sozinhos quando a conexão voltar.

## Como posso ver quanto espaço meus downloads ocupam? {#how-can-i-see-how-much-space-my-downloads-use}
Ative **Mostrar tamanho do download** em <nav to="appearance"> para ver, na lista, o tamanho em disco de cada capítulo ou episódio baixado.

## Por que não consigo ver meus downloads? {#why-can-t-i-see-my-downloads}
Os downloads podem não ser detectados por vários motivos:

* O local de download está inacessível.
  > Se estiver usando um cartão SD, verifique se ele foi detectado corretamente.
* O nome da fonte mudou.
  > Renomeie a pasta da fonte para que corresponda ao novo nome.
* O título da série foi alterado pela fonte.
  > Ajuste o nome da pasta para o título atualizado.
* O app não percebeu arquivos que você moveu por conta própria.
  > Vá até <nav to="data-and-storage"> e toque em **Invalidar o índice de downloads**.

## Posso baixar novels? {#can-i-download-novels}
Sim. Os capítulos de novels das extensões podem ser baixados e lidos offline no leitor de texto.
Eles aparecem na aba **Mangá** da fila de downloads. Como são salvos em texto, **Salvar como arquivo CBZ** não se aplica a eles.

## Como gerencio o que está sendo baixado? {#how-do-i-manage-what-s-downloading}
Vá até <nav to="download-queue"> para interagir com os downloads na fila.

Cancele todos os itens tocando no botão **Mais opções** ao lado de um capítulo de uma série ou no canto superior direito.

Para reordenar a fila, mantenha pressionado e arraste o ícone `=` ao lado de um item da fila.

## Posso usar o armazenamento interno e um cartão SD externo ao mesmo tempo? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Não, você precisa escolher um único local. O armazenamento interno tem um desempenho melhor do que cartões SD externos.

## Por que a galeria de fotos do meu dispositivo mostra miniaturas e episódios das séries? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
Por padrão, o **Nekoyomi** normalmente impede que as imagens/vídeos das séries baixadas apareçam na galeria de fotos do seu dispositivo por meio de um arquivo `.nomedia`.
No entanto, em alguns casos, isso pode não funcionar como deveria.

Uma solução rápida é criar você mesmo o arquivo `.nomedia`, com exatamente esse nome, e colocá-lo na sua pasta de downloads. Se o problema for com a fonte local, coloque o arquivo `.nomedia` na respectiva pasta local.
