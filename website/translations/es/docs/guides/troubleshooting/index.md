---
title: Solución de problemas
titleTemplate: Guías
description: ¿Tienes problemas con una fuente o con la app? Así puedes solucionarlos.
---

# Solución de problemas {#troubleshooting}

¿Tienes problemas con una fuente o con la app? Así puedes solucionarlos.

No olvides consultar también las [preguntas frecuentes](/docs/faq/general) para ver cómo resolver los problemas más habituales.

## WebView {#webview}

### Acceder a sitios web mediante WebView {#accessing-websites-via-webview}
Cuando estés dentro de una fuente o serie, ve a <nav to="webview">, o simplemente pulsa el icono <nav to="webview-single"> directamente dentro de una serie.

::: tabs
== Desde Explorar
1. Abre **Explorar** desde la barra de navegación inferior.
2. Toca la fuente que quieras.
3. Toca el icono de **WebView** en la barra de herramientas superior.
4. Completa el **CAPTCHA** si aparece alguno.
5. Ciérralo tocando `X` en la esquina superior izquierda.
== Desde una serie
1. Abre una serie.
2. Toca el botón con el icono de **WebView**.
3. Completa el **CAPTCHA** si aparece alguno.
4. Ciérralo tocando `X` en la esquina superior izquierda.
:::

### Borrar las cookies y los datos del WebView {#clearing-cookies-and-webview-data}
Esto devuelve tu **WebView** a un estado limpio, incluidas las sesiones iniciadas.

1. Ve a <nav to="advanced">.
1. Toca **Borrar cookies**.
1. Toca **Limpiar datos del WebView**.

### Actualizar el WebView {#webview-update}
Para actualizar el **WebView**, tienes que averiguar qué implementación de **WebView** usa tu dispositivo.

La implementación predeterminada habitual depende de la versión de Android:

::: tabs
== Android 10 y superior
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 e inferior
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** y superior
En las versiones más recientes de Android, puedes comprobar o cambiar el WebView en las [Opciones de desarrollador](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Precaución con los WebView no estándar
Usar un **WebView** no estándar (como **Firefox**) puede hacer que **Nekoyomi** funcione mal o se cierre inesperadamente.

Lo mejor es usar el [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) estándar o [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

Algunas fuentes usan **Cloudflare**, un mecanismo contra bots.
Algunas fuentes tienen a propósito una protección de **Cloudflare** más alta para disuadir a apps como **Nekoyomi**.

### Cómo afrontar los bucles de Cloudflare {#dealing-with-cloudflare-looping}
Algunas fuentes pueden usar una protección de **Cloudflare** más avanzada, lo que hace que el **WebView** se recargue continuamente al intentar superarla con la solución anterior.
Si te ocurre, prueba a [acceder al sitio web mediante WebView](#accessing-websites-via-webview).

### Cambiar tu user agent {#changing-your-user-agent}
La cadena de user agent comparte información sobre quién hace la petición con los sitios web, lo que puede influir en la detección de bots de **Cloudflare**.
Aunque algunas fuentes tienen sus propias cadenas de user agent, la mayoría usan la predeterminada de la app.

::: info Cambiar tu user agent
1. Ve a <nav to="advanced">.
1. Sustituye el valor de **Identificarse como otro navegador web («user agent»)** por otra cadena de user agent.
   >    [Aquí tienes un sitio de referencia](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Puedes usar cualquier cadena de user agent disponible en el sitio de referencia o que encuentres buscando en internet.
   * Puede que tengas que probar distintos user agents de diferentes dispositivos, navegadores o sistemas operativos.
1. Después de cambiar la cadena de user agent, recuerda reiniciar la app y comprobar en el WebView si supera la verificación.
:::

::: tip ¿No han funcionado estos métodos?
Espera a que la fuente reduzca su protección o cambia a otras fuentes.
:::

## General {#general}

### Obtener registros de fallos o errores {#obtaining-crash-error-logs}
Para investigar los fallos, ve a <nav to="advanced"> y toca **Compartir los registros de fallos**.

![Compartir los registros de fallos](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Obtener más registros {#obtaining-more-logs}
Para diagnosticar un comportamiento anómalo de la app, guarda los registros del dispositivo con un [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problemas al instalar la app o las extensiones {#app-or-extension-installation-issues}
¿Tienes problemas al intentar instalar archivos `.apk` de la app o de extensiones?
Sigue estos pasos:

1. Instala [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) desde Google Play Store.
1. Intenta instalar tu `.apk` desde Split APK Installer.

::: warning
Split APK Installer no es compatible con Android 13+
:::

**Split APK Installer** ayuda a mostrar mensajes de error más claros, o incluso puede instalar tu `.apk` sin problemas.
Entre los errores más comunes están:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Si ves este error al instalar el `.apk` encima de una versión instalada desde otro sitio (por ejemplo, una versión no oficial), significa que las firmas no coinciden.
Tendrás que hacer una copia de seguridad de los datos, desinstalar la app e instalarla de nuevo.
:::

::: details `DISPLAY_NAME column is null`
Si ves este error, el `.apk` está dañado.
Prueba a descargar el `.apk` de nuevo.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Si ves este error, probablemente el `.apk` no es compatible con la arquitectura de tu CPU.
Descarga la versión adecuada o un `.apk` universal (es decir, la opción con el archivo más grande en GitHub).
:::
