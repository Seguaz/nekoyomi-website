---
title: Copias de seguridad
titleTemplate: Guías
description: Las copias de seguridad te ayudan a no perder tu biblioteca si pasa algo.
---

# Copias de seguridad {#backups}

Las copias de seguridad de **Nekoyomi** son compatibles entre distintas versiones de la app.

::: tip Cómo crear una copia de seguridad
1. Ve a <nav to="data-and-storage">.
1. Selecciona **Crear una copia de seguridad** y elige dónde guardarla.

![Copia de seguridad y restauración](/docs/guides/backups/backup.light.webp#light =414x194)

![Copia de seguridad y restauración](/docs/guides/backups/backup.dark.webp#dark =414x194)
:::

## Información general sobre las copias de seguridad {#general-backup-details}

### ¿Qué se incluye en una copia de seguridad? {#what-s-included-in-a-backup}
- **Títulos** (anime, manga y novelas)
- **Categorías**, incluidas las categorías de novelas
- **Episodios vistos / Capítulos leídos** de los títulos de la biblioteca
- Contadores de **Veces visto / Veces leído**
- **Ajustes de seguimiento**
- **Historial de visionado/lectura**
- **Información de las series**
  - Autor, artista, fecha en que se añadió a la biblioteca, visor seleccionado, tiempo de lectura, etc.
- **Extensiones** usadas
- **Ajustes**, incluidos los ajustes de la app y los de cada fuente

### ¿Qué NO se incluye en una copia de seguridad? {#what-s-not-included-in-a-backup}
- **Historial de visionado/lectura** de los títulos que NO están en la biblioteca
- Episodios/capítulos **descargados**, incluidos los episodios/capítulos de la [fuente local](/docs/faq/browse/local-source.md)
- **Portadas personalizadas**

## Restaurar una copia de seguridad {#restoring-a-backup}
Puedes restaurar una copia de seguridad desde los ajustes de "Datos y almacenamiento".

Para que la restauración vaya sin problemas, recuerda:

1. Iniciar sesión en los servicios de seguimiento que usabas.
1. Descargar todas las extensiones que se usaban en tu copia de seguridad.

Antes de empezar a importar la copia de seguridad seleccionada, la app te lo recordará.

### Transferir descargas a una nueva instalación {#transferring-downloads-to-a-new-installation}
Puedes transferir los episodios/capítulos descargados de una versión de **Nekoyomi** a otra
indicando correctamente la ubicación de descarga.

## Recomendaciones para las copias de seguridad {#suggestions-for-backups}

### Activar las copias de seguridad automáticas {#enabling-automatic-backups}
Te recomendamos encarecidamente activar las copias de seguridad automáticas para poder recuperar tus datos si surge cualquier problema.

::: tip Cómo activar las copias de seguridad automáticas
1. Ve a <nav to="data-and-storage">.
1. Elige una **Frecuencia de respaldo automático** para programar copias de seguridad automáticas.
Así podrás recuperarte de fallos graves.

![Copias de seguridad automáticas](/docs/guides/backups/automatic_backups.light.webp#light =414x402)

![Copias de seguridad automáticas](/docs/guides/backups/automatic_backups.dark.webp#dark =414x402)
:::

### Sincronizar copias de seguridad con servicios en la nube externos {#syncing-backups-with-external-cloud-services}
De momento **Nekoyomi** no permite sincronizar entre dispositivos, pero puedes usar
[Autosync for Google Drive](https://play.google.com/store/apps/details?id=com.ttxapps.drivesync)
para sincronizar automáticamente los archivos de copia de seguridad con Drive siguiendo estos pasos:

1. Instala la app desde el enlace de arriba
2. Activa las [copias de seguridad automáticas](/docs/guides/backups#enabling-automatic-backups) y elige la frecuencia y la ubicación de almacenamiento que quieras.
3. Descarga la copia de seguridad más reciente desde Google Drive y restáurala en el dispositivo que quieras

Si conoces [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite)
o [Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm), puedes configurar la sincronización automática de tus copias de seguridad de forma parecida.

## Información adicional para forks {#additional-information-for-forks}

::: warning
Esta sección trata algunos detalles adicionales sobre los forks (versiones alternativas de la app).
:::

**Nekoyomi**, **Aniyomi**, **Mihon** y la mayoría de sus forks admiten el formato `.tachibk`/`.proto.gz` para hacer y restaurar copias de seguridad de tu biblioteca.

Además, algunos forks tienen limitaciones específicas al restaurar copias de seguridad:

- Todos los forks tienen ajustes y cambios propios que pueden guardarse en las copias de seguridad.
  Esos ajustes no se restauran en **Nekoyomi** y se perderán al crear una nueva copia de seguridad.
- Las novelas y las categorías de novelas son una función de **Nekoyomi**, así que otras apps no pueden restaurarlas como novelas.

Ten en cuenta estas limitaciones al trabajar con copias de seguridad entre distintos forks de **Aniyomi** y **Mihon**.
