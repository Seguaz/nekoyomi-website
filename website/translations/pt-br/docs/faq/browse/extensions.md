---
title: Extensões
titleTemplate: Navegar - Perguntas frequentes
description: Perguntas frequentes sobre extensões.
---

# Extensões {#extensions}
Perguntas frequentes sobre extensões.

## Quais extensões e fontes são recomendadas? {#what-are-some-recommended-extensions-and-sources}
O Nekoyomi funciona com o conteúdo que você mesmo traz e não oferece nenhum conteúdo.

::: info Aviso
O **Nekoyomi** não é responsável por fontes lentas, fora do ar, com capítulos/episódios faltando ou com qualidade de imagem/vídeo inferior, já que não hospeda conteúdo.
:::

## Permitindo instalações de terceiros {#enabling-third-party-installations}
::::tabs
== Android 8.0 ou superior
Quando for solicitado ao instalar sua primeira extensão, permita a instalação de apps desconhecidos a partir dessa origem. Nos Androids mais recentes, ative por app em **Instalar apps desconhecidos**.

::: details Guia em vídeo - Gravado no Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip Ainda tem dúvidas?
Se precisar de mais ajuda com isso, leia [esta publicação](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 ou inferior
Quando for solicitado ao instalar sua primeira extensão, permita a instalação de apps desconhecidos a partir dessa origem. Nos Androids mais antigos, ative de forma global em **Fontes desconhecidas**.

::: details Guia em vídeo - Gravado no Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## Quais repositórios posso adicionar? {#which-repositories-can-i-add}
O **Nekoyomi** funciona com repositórios de extensões do Aniyomi e do Mihon, incluindo os que usam o formato mais recente de extensões de mangá (tachiyomix 1.6), como o Keiyoushi.
Você pode adicionar um repositório pela URL base ou por qualquer um dos seus arquivos de índice (`index.min.json`, `index.json` ou `index.pb`).
Cada extensão instalada mostra de qual repositório ela veio.

Para repositórios de novels, veja o [guia de light novels](/docs/guides/novels#add-novel-sources).

## Posso instalar várias extensões de uma vez? {#can-i-install-several-extensions-at-once}
Sim. As extensões entram em uma fila e são instaladas uma de cada vez, para que os avisos de instalação do sistema não se acumulem.
As extensões que estão aguardando a vez mostram **Na fila**.

## Por que não consigo atualizar uma extensão? {#why-can-t-i-update-an-extension}
Se a nova versão for assinada com um certificado diferente (normalmente porque vem de outro repositório), o Android não permite que ela substitua a que está instalada.
O **Nekoyomi** mostra uma mensagem quando isso acontece: desinstale a extensão primeiro e depois instale-a novamente.

## Como desinstalo uma extensão? {#how-do-i-uninstall-an-extension}
Desinstale extensões como apps comuns: pelas configurações do dispositivo ou no **Nekoyomi**.

::: tip Desinstalando uma extensão
No **Nekoyomi**, desinstale uma extensão em <nav to="extensions"> e depois toque em **Desinstalar** na extensão escolhida.
:::
