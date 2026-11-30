---
title: Extensões
titleTemplate: Navegar - Perguntas frequentes
description: Perguntas frequentes sobre as extensões.
---

# Extensões {#extensions}
Perguntas frequentes sobre as extensões.

## Quais são as extensões e fontes recomendadas? {#what-are-some-recommended-extensions-and-sources}
O Nekoyomi funciona com o seu próprio conteúdo e não disponibiliza nada.

::: info Aviso legal
O **Nekoyomi** não é responsável por fontes lentas, indisponíveis, com capítulos/episódios em falta ou com qualidade de imagem/vídeo inferior, uma vez que não aloja conteúdo.
:::

## Ativar as instalações de terceiros {#enabling-third-party-installations}
::::tabs
== Android 8.0 e superior
Quando lhe for pedido durante a instalação da sua primeira extensão, permita a instalação de aplicações desconhecidas a partir dessa origem. Nas versões mais recentes do Android, ative a opção para cada aplicação em **Instalar aplicações desconhecidas**.

::: details Guia em vídeo - Gravado no Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Ainda tem dúvidas?
Se precisar de mais ajuda sobre isto, leia [esta publicação](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 e inferior
Quando lhe for pedido durante a instalação da sua primeira extensão, permita a instalação de aplicações desconhecidas a partir dessa origem. Nas versões mais antigas do Android, ative a opção globalmente em **Fontes desconhecidas**.

::: details Guia em vídeo - Gravado no Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Que repositórios posso adicionar? {#which-repositories-can-i-add}
O **Nekoyomi** funciona com os repositórios de extensões do Aniyomi e do Mihon, incluindo os que usam o formato mais recente de extensões de manga (tachiyomix 1.6), como o Keiyoushi.
Pode adicionar um repositório pelo seu URL base ou por qualquer um dos seus ficheiros de índice (`index.min.json`, `index.json` ou `index.pb`).
Cada extensão instalada mostra de que repositório veio.

Para repositórios de novels, consulte o [guia de light novels](/docs/guides/novels#add-novel-sources).

## Posso instalar várias extensões de uma só vez? {#can-i-install-several-extensions-at-once}
Sim. As extensões são colocadas em fila e instaladas uma de cada vez, para que os pedidos de instalação do sistema não se acumulem.
As extensões que aguardam a sua vez mostram **Em fila**.

## Porque é que não consigo atualizar uma extensão? {#why-can-t-i-update-an-extension}
Se a nova versão estiver assinada com um certificado diferente (normalmente porque vem de outro repositório), o Android não permite que substitua a que está instalada.
O **Nekoyomi** mostra uma mensagem quando isto acontece: desinstale primeiro a extensão e, em seguida, instale-a novamente.

## Como desinstalo uma extensão? {#how-do-i-uninstall-an-extension}
Desinstale as extensões como se fossem aplicações normais: através das definições do dispositivo ou no **Nekoyomi**.

::: tip Desinstalar uma extensão
No **Nekoyomi**, desinstale uma extensão através de <nav to="extensions"> e, depois, toque em **Desinstalar** na extensão escolhida.
:::
