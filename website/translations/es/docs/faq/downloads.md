---
title: Descargas
titleTemplate: Preguntas frecuentes
description: Preguntas frecuentes sobre las descargas.
---

# Descargas {#downloads}
Preguntas frecuentes sobre las descargas.

## ¿Cómo descargo varios capítulos/episodios o series a la vez? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
La app no admite descargas en paralelo desde una misma fuente, para evitar posibles bloqueos de IP por exceso de peticiones.
Aunque esto pueda afectar a la velocidad, es preferible a dejar una fuente inaccesible.

Ten en cuenta que Nekoyomi descarga en paralelo desde hasta cinco fuentes distintas.

## ¿Por qué se han detenido mis descargas a medias? {#why-did-my-downloads-stop-midway}
Que las descargas se detengan a medias puede deberse a problemas de conexión de red o de la fuente.
**Nekoyomi** te avisará con notificaciones de los errores que se produzcan durante las descargas.

Si pierdes la conexión, las descargas se pausan y se reanudan solas cuando vuelve la conexión.

## ¿Cómo puedo ver cuánto espacio ocupan mis descargas? {#how-can-i-see-how-much-space-my-downloads-use}
Activa **Mostrar tamaño de descarga** en <nav to="appearance"> para ver en la lista el tamaño en disco de cada capítulo o episodio descargado.

## ¿Por qué no veo mis descargas? {#why-can-t-i-see-my-downloads}
Puede que las descargas no se detecten por varios motivos:

* No se puede acceder a la ubicación de descarga.
  > Si usas una tarjeta SD, asegúrate de que se detecta correctamente.
* La fuente ha cambiado de nombre.
  > Cambia el nombre de la carpeta de la fuente para que coincida con el nuevo.
* La fuente ha modificado el título de la serie.
  > Ajusta el nombre de la carpeta al título actualizado.
* La app no ha detectado archivos que has movido tú.
  > Ve a <nav to="data-and-storage"> y toca **Reconstruir el índice de descargas**.

## ¿Puedo descargar novelas? {#can-i-download-novels}
Sí. Los capítulos de novelas de las extensiones se pueden descargar y leer sin conexión en el lector de texto.
Aparecen en la pestaña **Manga** de la cola de descargas. Se guardan como texto, así que **Guardar como archivo CBZ** no se aplica a ellos.

## ¿Cómo gestiono lo que se está descargando? {#how-do-i-manage-what-s-downloading}
Ve a <nav to="download-queue"> para gestionar las descargas en cola.

Cancela todos los elementos pulsando el botón de **Más opciones** que hay junto a un capítulo de una serie o en la esquina superior derecha.

Para reordenar la cola, mantén pulsado el icono `=` que hay junto a un elemento de la cola y arrástralo.

## ¿Puedo usar a la vez el almacenamiento interno y una tarjeta SD externa? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
No, tienes que elegir una única ubicación. El almacenamiento interno rinde mejor que las tarjetas SD externas.

## ¿Por qué aparecen miniaturas y episodios de series en la galería de fotos de mi dispositivo? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
Por defecto, **Nekoyomi** suele evitar que las imágenes/vídeos de las series descargadas aparezcan en la galería de fotos de tu dispositivo mediante un archivo `.nomedia`.
Sin embargo, en algunos casos puede que esto no funcione como debería.

Una solución rápida es crear tú mismo el archivo `.nomedia`, con ese nombre exacto, y colocarlo en tu carpeta de descargas. Si el problema afecta a la fuente local, coloca el archivo `.nomedia` en la carpeta local correspondiente.
