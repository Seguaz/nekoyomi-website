---
title: Descargar
description: Página de descarga para acceder a la última versión de la app e instalarla.
lastUpdated: false
editLink: false
prev: false
next: false
---

<script setup>
import DownloadButtons from "@theme/components/DownloadButtons.vue";
import ReleaseDate from "@theme/components/ReleaseDate.vue";
import Changelog from "@theme/components/Changelog.vue";
</script>

# Descargar {#download}

La última versión de **Nekoyomi** se publicó **<ReleaseDate type="stable" />**.

<DownloadButtons />

::: tip Por tu seguridad
Descarga **Nekoyomi** solo desde esta página o desde el [repositorio oficial de GitHub](https://github.com/Seguaz/Nekoyomi/releases).
Todas las versiones están firmadas con la misma clave, así que Android se negará a instalar una actualización que no venga de nosotros.
:::

<Changelog type="stable" />
