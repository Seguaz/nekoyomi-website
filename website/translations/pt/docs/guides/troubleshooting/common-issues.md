---
title: Problemas comuns
titleTemplate: Resolução de problemas - Guias
description: Está com problemas numa fonte ou na aplicação? Saiba como resolver as dificuldades mais comuns.
---

# Problemas comuns {#common-issues}

Está com problemas numa fonte ou na aplicação?
Saiba como resolver as dificuldades mais comuns.

## Problemas básicos {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Mude temporariamente a localização das transferências para fora do cartão SD; depois, reponha-a e reinicie a aplicação.
* Os nomes de ficheiro longos provocam este erro. O gestor de ficheiros do Android não suporta mais de **255** caracteres.
  * Se souber quais são, encurte o nome do ficheiro/pasta num computador com o cartão SD ligado.
* Caso contrário, elimine a pasta de transferências do **Nekoyomi** no cartão SD.

### Problemas de armazenamento no Android 11+ {#storage-issues-with-android-11}
Consulte [esta](/docs/faq/storage) secção das perguntas frequentes para saber como o Armazenamento delimitado (Scoped Storage) afeta o **Nekoyomi** no **Android 11+** e como resolver o problema.

### Carregamento lento {#slow-loading}
A lentidão das fontes pode dever-se à lentidão do site, à sua ligação à internet ou a limites de pedidos/bloqueios de IP impostos pela fonte.

### A leitura está lenta {#reading-is-laggy}
* É causado por imagens demasiado grandes nos capítulos.
* Liberte memória RAM.
* Use fontes com imagens mais pequenas.

### Aplicação não instalada {#app-not-installed}
Consulte a secção "[Não é possível instalar a aplicação ou as extensões](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## Erros avançados {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Este erro indica que a fonte selecionada está protegida pelo **Cloudflare**.

Consulte o [guia do Cloudflare](/docs/guides/troubleshooting/#cloudflare) para ver as soluções.
Se os problemas persistirem, a fonte pode ter uma proteção **Cloudflare** elevada.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Estes erros indicam problemas de ligação. As causas possíveis incluem:

* Ligação à internet fraca.
* A aplicação não tem acesso à internet.
* O seu fornecedor de internet bloqueou o site.
* O site está em baixo.

Experimente estas soluções:

* Ative o **DNS por HTTPS** em <nav to="advanced">.
* Mude de rede (Wi-Fi, dados móveis, VPN).
* Reinicie o router.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problema de validação do certificado da fonte.

Experimente estas soluções:

* Verifique se o certificado expirou com um verificador de SSL.
* Acerte a data e a hora do dispositivo.
* Em <nav to="advanced">, experimente **Limpar cache** e **Limpar cookies**.
* Mude de rede (Wi-Fi, dados móveis, VPN).
* Reinicie o dispositivo.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Causas deste erro relacionado com o armazenamento:

* Armazenamento cheio; verifique o dispositivo/cartão SD.
* Conceda ao **Nekoyomi** acesso ao cartão SD nas definições do Android.
* Problemas de acesso à pasta de transferências; confirme os caminhos.
* Unidade de escrita corrompida ou inacessível; verifique-a com um gestor de ficheiros.

## Erros HTTP {#http-errors}
Está a ver erros HTTP? Saiba o que significam e como os resolver.

### `HTTP Error: 403` - Proibido {#http-error-403-forbidden}
Motivos possíveis para este erro:
* A fonte selecionada tem proteção Cloudflare. Consulte o [guia do Cloudflare](/docs/guides/troubleshooting/#cloudflare) para ver as soluções.
* A fonte pode estar em baixo, ter removido a série ou ter bloqueado o seu IP.
  > Abra o WebView para confirmar.

### `HTTP Error: 404` - Não encontrado {#http-error-404-not-found}
Este erro indica provavelmente que a fonte está em baixo ou que a série foi removida.
* Use o **WebView** para confirmar.
  > Considere mudar para outra fonte para essa série.

### `HTTP Error: 429` - Demasiados pedidos {#http-error-429-too-many-requests}
Este erro sugere que a fonte bloqueou temporariamente o seu IP devido a transferências/leituras demasiado rápidas.

### `HTTP Error: 5xx` {#http-error-5xx}
Erros como `500`, `502`, etc., indicam problemas do lado do servidor da fonte.

[Verifique a fonte no WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) para confirmar se está em baixo.

### `HTTP Error: 1006` {#http-error-1006}
Este erro significa um bloqueio temporário do IP por parte da fonte.

### `HTTP Error: 1020` {#http-error-1020}
Este erro indica a violação de uma regra de firewall definida pelo proprietário do site.
O proprietário pode aumentar a proteção Cloudflare ou bloquear IPs de fora do seu país.

::: warning
Para erros que não estão na lista ou se as instruções não ajudarem, consulte o [Diagnóstico](/docs/guides/troubleshooting/diagnosis).
:::
