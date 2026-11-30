---
title: Biblioteca
titleTemplate: Preguntas frecuentes
description: Preguntas frecuentes sobre la biblioteca.
---

# Biblioteca {#library}
Preguntas frecuentes sobre la biblioteca.

## ¿Por qué la actualización global se salta entradas? {#why-is-global-update-skipping-entries}
Por defecto, la app no actualiza las entradas que cumplen alguno de estos criterios:

* Tienen episodios sin ver/capítulos sin leer
* No se han empezado
* Tienen el estado "**Completado**"
* Todavía no se espera que tengan capítulos nuevos

Estas reglas solo se aplican a las actualizaciones automáticas, no a las que inicias tú.

Esta estrategia evita una carga innecesaria que podría llevar a las fuentes a tomar medidas contra **Nekoyomi**.
Para gestionar las entradas que se actualizan poco o nunca, plantéate usar categorías y excluirlas de las actualizaciones.

Te recomendamos usar los ajustes predeterminados y dar prioridad a ver los episodios sin ver y a leer los capítulos sin leer.

Si quieres desactivar la notificación sobre los elementos omitidos, puedes hacerlo en <nav to="advanced"> y luego en **Gestionar notificaciones** (requiere Android 8 o superior).

## ¿Por qué recibo avisos sobre actualizaciones y descargas masivas? {#why-am-i-warned-about-large-bulk-updates-and-downloads}
Una carga excesiva en los servidores puede hacer que las fuentes tomen medidas contra **Nekoyomi**. Consulta la pregunta anterior para más contexto. Las comprobaciones de actualizaciones y las descargas largas también pueden afectar a la batería de tu dispositivo.

Para reducir estos problemas:

* Usa categorías para dividir tu biblioteca ("Viendo", "Pendiente", "Completado", etc.).
* Actualiza solo la categoría "Viendo": ve a <nav to="library"> y toca **Categorías** en **Actualización global** (o **Categorías de las novelas** para las novelas).
* Si el aviso sigue apareciendo, crea una categoría nueva para las entradas que se actualizan poco (como series mensuales o en pausa) y haz que la actualización global se centre en la categoría "Viendo", que se actualiza con más frecuencia.

## ¿Por qué no funcionan las actualizaciones de la biblioteca? {#why-aren-t-library-updates-working}
Algunas capas de Android (por ejemplo, **MIUI**) ahorran batería de forma agresiva y pueden cerrar las apps en segundo plano.

Excluye a **Nekoyomi** del ahorro de batería: ve a <nav to="advanced"> y toca **Desactivar la optimización de batería**.

Si no funciona, consulta [Don't Kill My App](https://dontkillmyapp.com/) para saber cómo desactivar las opciones de ahorro de batería específicas de tu dispositivo.

## ¿Cómo puedo ver el número de episodios/capítulos descargados? {#how-can-i-see-the-number-of-downloaded-episodes-chapters}
Puedes activar los indicadores en <nav to="main_library">: ve a **Filtrar** y toca la pestaña **Apariencia**.
Después, en la parte inferior, selecciona **Episodios descargados**/**Capítulos descargados**.

## ¿Cómo agrupo varias entradas en una sola serie? {#how-do-i-group-several-entries-into-one-series}
Mantén pulsadas las entradas que quieras agrupar, pulsa **Agrupar en serie** y ponle un nombre a la serie.
La serie se convierte en una carpeta con un indicador del número de entradas. Tócala para ver sus entradas.

Desde el menú <nav to="overflow"> de la carpeta (o manteniéndola pulsada) puedes cambiarle el nombre, ponerle una portada personalizada o un collage de 2×2, o desagruparla.

## ¿Cómo agrupo mi biblioteca por fuente, estado o etiqueta? {#how-do-i-group-my-library-by-source-status-or-tag}
Ve a <nav to="main_library">, abre **Filtrar** y selecciona la pestaña **Grupo**.
Puedes agrupar por fuente, estado, idioma, etiqueta o estado de seguimiento. Tus categorías no cambian.

## ¿Cómo filtro mi biblioteca por etiquetas? {#how-do-i-filter-my-library-by-tags}
Ve a <nav to="main_library">, abre **Filtrar** y despliega la sección **Etiquetas**.
Toca una etiqueta una vez para mostrar solo las entradas que la tienen, y vuelve a tocarla para ocultar esas entradas. Pulsa **Restablecer** para quitarlas todas.

## ¿Cómo mantengo entradas arriba del todo en una categoría? {#how-do-i-keep-entries-at-the-top-of-a-category}
Mantén pulsadas las entradas y pulsa **Fijar arriba**.
Las entradas fijadas siempre se quedan por encima del resto de su categoría y muestran un indicador con una chincheta.

## ¿Cómo veo cuántas veces he visto o leído algo? {#how-do-i-see-how-many-times-i-ve-watched-or-read-something}
Cada vez que terminas un episodio o capítulo, se cuenta, incluidas las veces que lo vuelves a ver o a leer.
Cuando el contador supera uno, aparece como `×N` en la lista de episodios o capítulos.

También puedes ordenar tu biblioteca por **Veces visto** o **Veces leído**.

## ¿Puedo mostrar los episodios o capítulos en cuadrícula? {#can-i-show-episodes-or-chapters-as-a-grid}
Sí. En una entrada, abre el menú **Filtrar** de la lista de episodios o capítulos, ve a la pestaña **Apariencia** y activa **Vista en cuadrícula (2 columnas)**.

## ¿Con qué frecuencia puede actualizarse la biblioteca automáticamente? {#how-often-can-the-library-update-automatically}
En <nav to="library">, configura **Actualizaciones automáticas** en **Actualización global**.
El intervalo más corto es cada 12 horas, para no sobrecargar las fuentes.

## ¿Puedo elegir a qué hora se actualiza la biblioteca? {#can-i-choose-what-time-the-library-updates}
Sí. En <nav to="library">, configura **Actualizar a una hora concreta** en **Actualización global**.
Está disponible para intervalos de actualización diarios o más largos.

## ¿Puedo sincronizar entre varios dispositivos? {#can-i-sync-between-multiple-devices}
**Nekoyomi** no puede sincronizar entre dispositivos.
Usa sus funciones de [copia de seguridad y restauración](/docs/guides/backups), incluidas las [copias de seguridad automáticas](/docs/guides/backups#enabling-automatic-backups), para trasladar la base de datos de series y el contenido a otro dispositivo.

## ¿Cómo puedo ignorar los episodios duplicados? {#how-can-i-ignore-duplicate-episodes}
¿Sigues series traducidas por varios grupos que acaban publicando episodios duplicados?

Marca como favoritos o como vistos los episodios que no quieras, luego abre el menú **Filtrar**, asegúrate de estar en la pestaña **Filtrar** y toca dos veces **Favoritos** o una vez **Sin ver**.

Así se ocultan los episodios marcados como favoritos o vistos, y podrás saltártelos mientras ves la serie.
Asegúrate de que [Saltar episodios excluidos por filtros](/docs/guides/reader-settings#skip-filtered-chapters) está activado en <nav to="reader">, en la sección **Viendo**.

También puedes migrar a una fuente sin duplicados.
Consulta la [guía de migración](/docs/guides/source-migration) para ver las instrucciones detalladas.

## ¿Por qué algunas miniaturas de portada están dañadas o en blanco? {#why-are-some-cover-thumbnails-corrupted-or-blank}
Si las miniaturas de las portadas aparecen dañadas, en blanco o rotas, probablemente se deba a una descarga incompleta. Para solucionarlo, actualiza las portadas desde los ajustes.

Actualiza tus portadas en <nav to="advanced"> y luego toca **Actualizar las portadas de la biblioteca**.

## ¿Por qué se han marcado algunos episodios como no vistos? {#why-have-some-episodes-been-marked-as-unwatched}
Si algunos episodios de una serie se marcan como no vistos sin que hayas hecho nada, puede deberse a que han cambiado sus URL.
**Nekoyomi** detecta estos cambios e interpreta los episodios como nuevos.

## ¿Cómo pauso el historial de visionado? {#how-do-i-pause-watching-history}
Activa el **Modo incógnito** desde <nav to="incognito-mode">.
Mientras está activado, se muestra una notificación. Toca **Desactivar el modo incógnito** en ella para desactivarlo.

## ¿Puedo borrar el historial antiguo automáticamente? {#can-i-delete-old-history-automatically}
Sí. En <nav to="data-and-storage">, ajusta **Borrar automáticamente el historial anterior a** al periodo que quieras.
El historial de lectura y de visionado anterior a ese periodo se borra automáticamente.

## ¿Cómo veo solo los episodios descargados? {#how-do-i-only-read-downloaded-episodes}
Activa **Sólo ya descargados** desde <nav to="downloaded-only">.

## ¿Por qué no puedo desactivar el filtro de descargados? {#why-can-t-i-disable-the-downloaded-filter}
Desactiva **Sólo ya descargados** desde <nav to="downloaded-only">.
