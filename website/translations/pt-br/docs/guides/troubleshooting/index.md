---
title: Solução de problemas
titleTemplate: Guias
description: Está com problemas em uma fonte ou no app? Veja como resolvê-los.
---

# Solução de problemas {#troubleshooting}

Está com problemas em uma fonte ou no app? Veja como resolvê-los.

Confira também as [Perguntas frequentes](/docs/faq/general) para saber como resolver problemas comuns.

## WebView {#webview}

### Acessando sites pela WebView {#accessing-websites-via-webview}
Depois de entrar em uma fonte/série, vá para <nav to="webview"> ou simplesmente toque no ícone <nav to="webview-single"> dentro de uma série.

::: tabs
== Pelo Navegar
1. Abra **Navegar** na barra de navegação inferior.
2. Toque na fonte desejada.
3. Toque no ícone da **WebView** na barra de ferramentas superior.
4. Resolva o **CAPTCHA**, se aparecer um.
5. Feche tocando no `X` no canto superior esquerdo.
== Por uma série
1. Abra uma série.
2. Toque no botão com o ícone da **WebView**.
3. Resolva o **CAPTCHA**, se aparecer um.
4. Feche tocando no `X` no canto superior esquerdo.
:::

### Limpando os cookies e os dados da WebView {#clearing-cookies-and-webview-data}
Isso redefine a sua **WebView** para um estado limpo, incluindo qualquer login.

1. Vá para <nav to="advanced">.
1. Toque em **Limpar os cookies**.
1. Toque em **Limpar os dados da WebView**.

### Atualização da WebView {#webview-update}
Para atualizar a **WebView**, você precisa descobrir qual implementação da **WebView** é usada no seu dispositivo.

A implementação padrão costuma depender da versão do Android, da seguinte forma:

::: tabs
== Android 10 ou superior
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 ou inferior
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** ou superior
Quem usa versões mais recentes do Android pode verificar/trocar a WebView nas [Opções do desenvolvedor](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Cuidado com WebViews não padrão
Usar uma **WebView** não padrão (como a do **Firefox**) pode fazer o **Nekoyomi** funcionar mal ou travar.

O melhor é usar a [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) padrão ou o [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

O **Cloudflare**, um mecanismo antibot, é usado por algumas fontes.
Algumas fontes usam de propósito uma proteção do **Cloudflare** mais forte para dificultar o uso de apps como o **Nekoyomi**.

### Lidando com o loop do Cloudflare {#dealing-with-cloudflare-looping}
Algumas fontes podem usar uma proteção do **Cloudflare** mais avançada, fazendo a **WebView** recarregar sem parar ao tentar passar pela verificação com a solução acima.
Se isso acontecer, tente [acessar o site pela WebView](#accessing-websites-via-webview).

### Mudando o seu user agent {#changing-your-user-agent}
A string de user agent compartilha informações sobre quem faz a requisição com os sites, o que pode afetar a detecção de bots do **Cloudflare**.
Embora algumas fontes tenham strings de user agent específicas, a maioria usa a padrão do app.

::: info Mudando o seu user agent
1. Vá para <nav to="advanced">.
1. Substitua o **User Agent padrão** por outra string de user agent.
   >    [Aqui está um site de referência](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Você pode usar qualquer string de user agent disponível no site de referência ou que encontrar pesquisando na internet.
   * Talvez seja preciso testar user agents diferentes, de dispositivos, navegadores e/ou sistemas operacionais diferentes.
1. Depois de mudar a string de user agent, lembre-se de reiniciar o app e verificar na WebView se ela passa na verificação.
:::

::: tip Esses métodos não funcionaram?
Espere a fonte diminuir a proteção ou mude para outras fontes.
:::

## Geral {#general}

### Obtendo os registros de travamentos/erros {#obtaining-crash-error-logs}
Para investigar travamentos, vá para <nav to="advanced"> e toque em **Compartilhar os registros de travamentos**.

![Compartilhar os registros de travamentos](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Obtendo mais registros {#obtaining-more-logs}
Para diagnosticar um comportamento anormal do app, grave os registros do dispositivo usando um [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problemas ao instalar o app ou extensões {#app-or-extension-installation-issues}
Está com problemas ao tentar instalar os arquivos `.apk` do app ou de extensões?
Siga estes passos:

1. Instale o [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) pela Google Play Store.
1. Tente instalar o seu `.apk` pelo Split APK Installer.

::: warning
O Split APK Installer não é compatível com o Android 13 ou superior
:::

O **Split APK Installer** mostra mensagens de erro mais claras e pode até conseguir instalar o seu `.apk` sem problemas.
Os erros mais comuns incluem:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Ver esse erro ao instalar o `.apk` por cima de uma versão já instalada de outra origem (por exemplo, uma versão não oficial) indica que as assinaturas não correspondem.
É preciso fazer backup dos dados, desinstalar e fazer uma instalação limpa.
:::

::: details `DISPLAY_NAME column is null`
Esse erro indica um `.apk` corrompido.
Tente baixar o `.apk` novamente.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Esse erro sugere que o `.apk` não é compatível com a arquitetura da sua CPU.
Baixe a versão adequada ou um `.apk` universal (ou seja, a opção com o maior tamanho de arquivo no GitHub).
:::
