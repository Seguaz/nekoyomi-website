---
title: Diagnóstico
titleTemplate: Solución de problemas - Guías
description: ¿Tienes problemas con una fuente o con la app? Sigue estos pasos para diagnosticarlos y encontrar soluciones.
---

# Diagnóstico {#diagnosis}

¿Tienes problemas con una fuente o con la app?
Sigue estos pasos para diagnosticarlos y encontrar soluciones.

## Diagnóstico básico {#primary-diagnosis}

1. **Actualiza las extensiones**: revisa si hay actualizaciones en <nav to="extensions">; no debería quedar ninguna pendiente.
1. **Actualiza la app**: ve a <nav to="about"> y toca **Buscar actualizaciones**.
1. **Actualiza la serie manualmente**: desliza hacia abajo para actualizar manualmente la serie que da problemas.
1. **Prueba otras series**: prueba con otras series de la misma fuente.
1. **Actualiza el WebView**: asegúrate de que tu WebView está al día.
1. **WebView público**: intenta abrir la serie en el WebView público. Espera al CAPTCHA o a la protección de Cloudflare si es necesario.
1. **Cambia de conexión**: cambia de red (Wi-Fi, datos móviles, VPN) y comprueba que tu IP ha cambiado.
1. **Comprobación en grupo**: pide a otras personas que intenten reproducir el error.
1. **Estado de la fuente**: comprueba el estado de la fuente en un navegador.
1. **Botón de reintentar**: busca un botón de reintentar en la página de la serie.
1. **Ajustes avanzados**: en <nav to="advanced">, prueba estas opciones:
   - Limpiar la caché
   - Borrar cookies
   - Borrar la base de datos
   - DNS sobre HTTPS (DoH)
1. **Problemas con las descargas**: elimina la cola y vuelve a intentar las descargas.
1. **Reinicia Nekoyomi**: fuerza el cierre de la app y vuelve a abrirla.

Si alguna de estas soluciones te ayuda, ve a [Problema personal](#personalized-issue).
Si no te pasa solo a ti, ve a [Problema generalizado](#widespread-issue).

Si ninguna de estas soluciones te ayuda, prueba a preguntar en nuestro [servidor de Discord](https://discord.gg/ZAUadQD5EM).

Revisa primero los canales de Discord para ver si tu problema ya es conocido.
Si no aparece, indica tu versión de la app y la fuente, el anime y el episodio que dan el problema.

::: tip Una actualización de la extensión puede solucionar tu problema
Espera o busca una actualización de la extensión si todavía no lo has hecho.
No hay fechas estimadas para las actualizaciones.
:::

## Problema personal {#personalized-issue}
Si eres la única persona con el problema, puede que te estés encontrando con la protección de [Cloudflare](/docs/guides/troubleshooting/#cloudflare), un bloqueo de IP u otras medidas que los propietarios de los sitios web aplican contra programas como **Nekoyomi**.

**Para reducir problemas en el futuro:**
- Evita usar las descargas con esa fuente.
- Reduce el número de series de esa fuente en tu biblioteca.

::: warning
Son pautas generales, ya que cada sitio tiene sus propios límites y desencadenantes, que no hace públicos.
:::

## Problema generalizado {#widespread-issue}
Cuando a todo el mundo le pasa lo mismo, el problema puede estar en la extensión o en la app:

1. Revisa las [incidencias abiertas](https://github.com/Seguaz/Nekoyomi/issues)
2. Revisa las [incidencias cerradas](https://github.com/Seguaz/Nekoyomi/issues?q=is%3Aissue+is%3Aclosed) por si ya está resuelto pero aún no se ha publicado.
3. Si no lo encuentras, crea una nueva incidencia.

::: warning
Si el problema está en el propio sitio, la única solución es tener paciencia hasta que vuelva a funcionar.
:::
