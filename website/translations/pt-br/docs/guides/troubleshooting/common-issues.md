---
title: Problemas comuns
titleTemplate: Solução de problemas - Guias
description: Está com problemas em uma fonte ou no app? Veja como lidar com os desafios mais comuns.
---

# Problemas comuns {#common-issues}

Está com problemas em uma fonte ou no app?
Veja como lidar com os desafios mais comuns.

## Problemas básicos {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* Mude temporariamente o local de download para fora do cartão SD, depois volte à configuração anterior e reinicie o app.
* Nomes de arquivo longos causam esse erro. O gerenciador de arquivos do Android não aceita mais de **255** caracteres.
  * Se souber qual é, encurte o nome do arquivo/pasta pelo computador com o cartão SD conectado.
* Caso contrário, apague a pasta de downloads do **Nekoyomi** no cartão SD.

### Problemas de armazenamento no Android 11 ou superior {#storage-issues-with-android-11}
Veja [esta](/docs/faq/storage) seção das perguntas frequentes para saber como o Armazenamento com escopo afeta o **Nekoyomi** no **Android 11 ou superior** e como resolver isso.

### Carregamento lento {#slow-loading}
A lentidão das fontes pode ser causada pela lentidão do site, pela sua internet ou por limites de requisições/bloqueios de IP impostos pela fonte.

### A leitura está travando {#reading-is-laggy}
* Causado por imagens grandes demais nos capítulos.
* Libere memória RAM.
* Use fontes com imagens menores.

### App não instalado {#app-not-installed}
Consulte a seção "[Não é possível instalar o app ou extensões](/docs/guides/troubleshooting/#app-or-extension-installation-issues)".

## Erros avançados {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
Este erro indica que a fonte selecionada está protegida pelo **Cloudflare**.

Consulte o [guia do Cloudflare](/docs/guides/troubleshooting/#cloudflare) para ver as soluções.
Se o problema continuar, a fonte pode ter uma proteção do **Cloudflare** muito forte.

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
Estes erros indicam problemas de conexão. As causas possíveis incluem:

* Conexão com a internet fraca.
* O app não tem acesso à internet.
* O seu provedor de internet bloqueou o site.
* O site está fora do ar.

Tente estas soluções:

* Ative o **DNS sobre HTTPS (DoH)** em <nav to="advanced">.
* Mude de rede (Wi-Fi, dados móveis, VPN).
* Reinicie o roteador.

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
Problema na validação do certificado da fonte.

Tente estas soluções:

* Verifique se o certificado expirou usando um verificador de SSL.
* Ajuste a data e a hora corretas no dispositivo.
* Em <nav to="advanced">, tente **Limpar o cache** e **Limpar os cookies**.
* Mude de rede (Wi-Fi, dados móveis, VPN).
* Reinicie o dispositivo.

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

Causas deste erro relacionado ao armazenamento:

* Armazenamento cheio: verifique o dispositivo/cartão SD.
* Conceda ao **Nekoyomi** acesso ao cartão SD nas configurações do Android.
* Problemas de acesso à pasta de downloads: confira os caminhos.
* Unidade de gravação corrompida ou inacessível: verifique usando um gerenciador de arquivos.

## Erros HTTP {#http-errors}
Está vendo erros HTTP? Veja o que eles significam e como resolvê-los.

### `HTTP Error: 403` - Proibido {#http-error-403-forbidden}
Possíveis motivos para este erro:
* A fonte selecionada tem proteção do Cloudflare. Confira o [guia do Cloudflare](/docs/guides/troubleshooting/#cloudflare) para ver as soluções.
* A fonte pode estar fora do ar, ter removido a série ou ter bloqueado o seu IP.
  > Abra a WebView para confirmar.

### `HTTP Error: 404` - Não encontrado {#http-error-404-not-found}
Este erro provavelmente indica uma fonte fora do ar ou uma série removida.
* Use a **WebView** para verificar.
  > Considere mudar para outra fonte para essa série.

### `HTTP Error: 429` - Requisições demais {#http-error-429-too-many-requests}
Este erro sugere que a fonte bloqueou temporariamente o seu IP por causa de downloads/leituras rápidos demais.

### `HTTP Error: 5xx` {#http-error-5xx}
Erros como `500`, `502` etc. indicam problemas no servidor da fonte.

[Verifique a fonte na WebView](/docs/guides/troubleshooting/#accessing-websites-via-webview) para confirmar se ela está fora do ar.

### `HTTP Error: 1006` {#http-error-1006}
Este erro significa um bloqueio temporário do IP pela fonte.

### `HTTP Error: 1020` {#http-error-1020}
Este erro indica a violação de uma regra de firewall definida pelo dono do site.
O dono pode ter aumentado a proteção do Cloudflare ou bloqueado IPs de fora do país dele.

::: warning
Para erros que não estão listados, ou se as instruções não ajudarem, consulte o [Diagnóstico](/docs/guides/troubleshooting/diagnosis).
:::
