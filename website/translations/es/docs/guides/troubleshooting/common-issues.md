---
title: Problemas comunes
titleTemplate: Solución de problemas - Guías
description: ¿Tienes problemas con una fuente o con la app? Así puedes resolver los problemas más habituales.
---

# Problemas comunes {#common-issues}

¿Tienes problemas con una fuente o con la app?
Así puedes resolver los problemas más habituales.

## Problemas básicos {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Cambia temporalmente la ubicación de descarga para que no esté en la tarjeta SD; después, vuelve a dejarla como estaba y reinicia la app.
* Los nombres de archivo largos provocan este error. El gestor de archivos de Android no admite más de **255** caracteres.
  * Si sabes cuál es, acorta el nombre del archivo o la carpeta desde un ordenador con la tarjeta SD conectada.
* Si no, elimina la carpeta de descargas de **Nekoyomi** de la tarjeta SD.

### Problemas de almacenamiento en Android 11+ {#storage-issues-with-android-11}
Consulta [esta](/docs/faq/storage) sección de las preguntas frecuentes para saber cómo afecta el almacenamiento con ámbito (Scoped Storage) a **Nekoyomi** en **Android 11+** y cómo solucionarlo.

### Carga lenta {#slow-loading}
La lentitud de las fuentes puede deberse a que el sitio va lento, a tu conexión a internet o a límites de peticiones o bloqueos de IP impuestos por la fuente.

### La lectura va a tirones {#reading-is-laggy}
* Se debe a imágenes demasiado grandes en los capítulos.
* Libera memoria RAM.
* Usa fuentes con imágenes más pequeñas.

### App no instalada {#app-not-installed}
Consulta la sección "[No se puede instalar la app o las extensiones](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## Errores avanzados {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Este error indica que la fuente seleccionada está protegida por **Cloudflare**.

Consulta la [guía de Cloudflare](/docs/guides/troubleshooting/#cloudflare) para ver posibles soluciones.
Si el problema continúa, puede que la fuente tenga una protección de **Cloudflare** muy alta.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Estos errores indican problemas de conexión. Entre las posibles causas están:

* Una conexión a internet débil.
* La app no tiene acceso a internet.
* Tu proveedor de internet ha bloqueado el sitio.
* El sitio está caído.

Prueba estas soluciones:

* Activa **DNS sobre HTTPS (DoH)** en <nav to="advanced">.
* Cambia de red (Wi-Fi, datos móviles, VPN).
* Reinicia el router.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problema al validar el certificado de la fuente.

Prueba estas soluciones:

* Comprueba si el certificado ha caducado con un verificador de SSL.
* Configura correctamente la fecha y la hora del dispositivo.
* En <nav to="advanced">, prueba **Limpiar la caché** y **Borrar cookies**.
* Cambia de red (Wi-Fi, datos móviles, VPN).
* Reinicia el dispositivo.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Causas de este error relacionado con el almacenamiento:

* Almacenamiento lleno: revisa el dispositivo o la tarjeta SD.
* Concede a **Nekoyomi** acceso a la tarjeta SD en los ajustes de Android.
* Problemas de acceso a la carpeta de descargas: comprueba las rutas.
* Unidad de escritura dañada o inaccesible: compruébala con un gestor de archivos.

## Errores HTTP {#http-errors}
¿Te aparecen errores HTTP? Esto es lo que significan y cómo solucionarlos.

### `HTTP Error: 403` - Prohibido {#http-error-403-forbidden}
Posibles motivos de este error:
* La fuente seleccionada tiene protección de Cloudflare. Consulta la [guía de Cloudflare](/docs/guides/troubleshooting/#cloudflare) para ver posibles soluciones.
* Puede que la fuente esté caída, haya eliminado la serie o haya bloqueado tu IP.
  > Abre el WebView para comprobarlo.

### `HTTP Error: 404` - No encontrado {#http-error-404-not-found}
Este error probablemente indica que la fuente está caída o que la serie se ha eliminado.
* Usa el **WebView** para comprobarlo.
  > Plantéate cambiar a otra fuente para esa serie.

### `HTTP Error: 429` - Demasiadas peticiones {#http-error-429-too-many-requests}
Este error indica que la fuente ha bloqueado temporalmente tu IP por descargar o leer demasiado rápido.

### `HTTP Error: 5xx` {#http-error-5xx}
Errores como `500`, `502`, etc. indican problemas en el servidor de la fuente.

[Comprueba la fuente en el WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) para confirmar si está caída.

### `HTTP Error: 1006` {#http-error-1006}
Este error indica un bloqueo temporal de tu IP por parte de la fuente.

### `HTTP Error: 1020` {#http-error-1020}
Este error indica que se ha infringido una regla del cortafuegos establecida por el propietario del sitio.
Puede que el propietario haya aumentado la protección de Cloudflare o que bloquee las IP de fuera de su país.

::: warning
Si el error no aparece en la lista o estas instrucciones no te ayudan, consulta [Diagnóstico](/docs/guides/troubleshooting/diagnosis).
:::
