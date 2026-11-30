---
title: Extensiones
titleTemplate: Explorar - Preguntas frecuentes
description: Preguntas frecuentes sobre las extensiones.
---

# Extensiones {#extensions}
Preguntas frecuentes sobre las extensiones.

## ¿Qué extensiones y fuentes se recomiendan? {#what-are-some-recommended-extensions-and-sources}
Con Nekoyomi, el contenido lo aportas tú: la app no ofrece nada por sí misma.

::: info Aviso
**Nekoyomi** no se hace responsable de fuentes lentas o caídas, de capítulos/episodios que falten ni de la mala calidad de imagen/vídeo de las fuentes, ya que no aloja contenido.
:::

## Permitir instalaciones de terceros {#enabling-third-party-installations}
::::tabs
== Android 8.0 y superior
Cuando se te pida al instalar tu primera extensión, permite la instalación de apps desconocidas desde ese origen. En las versiones de Android más recientes, actívalo app por app en **Instalar aplicaciones desconocidas**.

::: details Videoguía - Grabada en Android 10
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A10.light.webm" type="video/webm">
</video>
:::

::: tip ¿Aún tienes dudas?
Si necesitas más ayuda con esto, lee [esta publicación](https://nerdschalk.com/how-to-allow-apps-installation-from-unknown-sources-on-android-9-pie/ "nerdschalk.com | How to allow apps installation from unknown sources on Android 9 Pie").
:::
== Android 7.1 e inferior
Cuando se te pida al instalar tu primera extensión, permite la instalación de apps desconocidas desde ese origen. En las versiones de Android más antiguas, actívalo de forma global en **Orígenes desconocidos**.

::: details Videoguía - Grabada en Android 7
<video controls muted preload="metadata">
  <source src="/docs/faq/browse/extensions/unknown-sources-A7.light.webm">
</video>
:::
::::

## ¿Qué repositorios puedo añadir? {#which-repositories-can-i-add}
**Nekoyomi** funciona con los repositorios de extensiones de Aniyomi y Mihon, incluidos los que usan el formato más reciente de extensiones de manga (tachiyomix 1.6), como Keiyoushi.
Puedes añadir un repositorio por su URL base o por cualquiera de sus archivos de índice (`index.min.json`, `index.json` o `index.pb`).
Cada extensión instalada muestra de qué repositorio procede.

Para los repositorios de novelas, consulta la [guía de novelas ligeras](/docs/guides/novels#add-novel-sources).

## ¿Puedo instalar varias extensiones a la vez? {#can-i-install-several-extensions-at-once}
Sí. Las extensiones se ponen en cola y se instalan de una en una, para que no se acumulen los avisos de instalación del sistema.
Las extensiones que esperan su turno muestran **En cola**.

## ¿Por qué no puedo actualizar una extensión? {#why-can-t-i-update-an-extension}
Si la nueva versión está firmada con un certificado distinto (normalmente porque procede de otro repositorio), Android no permite que sustituya a la instalada.
**Nekoyomi** muestra un mensaje cuando ocurre esto: desinstala primero la extensión y luego vuelve a instalarla.

## ¿Cómo desinstalo una extensión? {#how-do-i-uninstall-an-extension}
Las extensiones se desinstalan como cualquier otra app: desde los ajustes del dispositivo o en **Nekoyomi**.

::: tip Desinstalar una extensión
En **Nekoyomi**, desinstala una extensión desde <nav to="extensions"> y luego toca **Desinstalar** en la extensión que elijas.
:::
