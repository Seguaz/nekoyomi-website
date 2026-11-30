---
title: Transferências
titleTemplate: Perguntas frequentes
description: Perguntas frequentes sobre as transferências.
---

# Transferências {#downloads}
Perguntas frequentes sobre as transferências.

## Como transfiro vários capítulos/episódios ou séries ao mesmo tempo? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
A aplicação não suporta transferências em paralelo a partir de uma única fonte, para evitar possíveis bloqueios de IP devido a pedidos excessivos.
Embora isto possa afetar a velocidade, é preferível a tornar uma fonte inacessível.

Tenha em conta que o Nekoyomi transfere de até cinco fontes diferentes em paralelo.

## Porque é que as minhas transferências pararam a meio? {#why-did-my-downloads-stop-midway}
As transferências que param a meio podem estar relacionadas com problemas na ligação à rede ou com problemas da fonte.
O **Nekoyomi** apresenta notificações sobre os erros encontrados durante as tentativas de transferência.

Se perder a ligação, as transferências são pausadas e retomadas sozinhas quando a ligação voltar.

## Como posso ver quanto espaço ocupam as minhas transferências? {#how-can-i-see-how-much-space-my-downloads-use}
Ative **Mostrar tamanho da transferência** em <nav to="appearance"> para ver, na respetiva lista, o tamanho em disco de cada capítulo ou episódio transferido.

## Porque é que não vejo as minhas transferências? {#why-can-t-i-see-my-downloads}
As transferências podem não ser detetadas por vários motivos:

* O local de transferência está inacessível.
  > Se usar um cartão SD, certifique-se de que é detetado corretamente.
* O nome da fonte mudou.
  > Mude o nome da pasta da fonte para corresponder ao novo nome.
* O título da série foi alterado pela fonte.
  > Ajuste o título da pasta para o nome atualizado.
* A aplicação não detetou ficheiros que moveu por conta própria.
  > Vá a <nav to="data-and-storage"> e toque em **Reindexar descargas**.

## Posso transferir novels? {#can-i-download-novels}
Sim. Os capítulos de novels de extensões podem ser transferidos e lidos offline no leitor de texto.
Aparecem no separador **Manga** da fila de transferências. São guardados como texto, por isso **Guardar como ficheiro CBZ** não se aplica a eles.

## Como faço a gestão do que está a ser transferido? {#how-do-i-manage-what-s-downloading}
Vá a <nav to="download-queue"> para interagir com as transferências em fila.

Cancele todos os itens tocando no botão **Mais opções** junto a um capítulo de uma série ou no canto superior direito.

Para reordenar a fila, mantenha premido e arraste o ícone `=` junto a um item da fila.

## Posso usar o armazenamento interno e um cartão SD externo ao mesmo tempo? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
Não, tem de escolher um único local. O armazenamento interno tem um desempenho melhor do que os cartões SD externos.

## Porque é que a galeria de fotos do meu dispositivo contém miniaturas e episódios de séries? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
Por predefinição, o **Nekoyomi** impede normalmente que as imagens/vídeos das séries transferidas apareçam na galeria de fotos do seu dispositivo, através de um ficheiro `.nomedia`.
No entanto, em alguns casos, isto pode não funcionar como previsto.

Uma solução rápida é criar o ficheiro `.nomedia` manualmente, com esse nome exato, e colocá-lo na sua pasta de transferências. Se o problema estiver na fonte local, coloque o ficheiro `.nomedia` na respetiva pasta local.
