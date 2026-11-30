---
title: Resolução de problemas
titleTemplate: Guias
description: Está com problemas numa fonte ou na aplicação? Saiba como resolvê-los.
---

# Resolução de problemas {#troubleshooting}

Está com problemas numa fonte ou na aplicação? Saiba como resolvê-los.

Não se esqueça de consultar também as [Perguntas frequentes](/docs/faq/general) para saber como resolver problemas comuns.

## WebView {#webview}

### Aceder a sites através do WebView {#accessing-websites-via-webview}
Depois de entrar numa fonte/série, vá a <nav to="webview">, ou simplesmente prima o ícone <nav to="webview-single"> diretamente dentro de uma série.

::: tabs
== A partir de Navegar
1. Abra **Navegar** na barra de navegação inferior.
2. Toque na fonte pretendida.
3. Toque no ícone **WebView** na barra de ferramentas superior.
4. Resolva o **CAPTCHA**, se aparecer algum.
5. Feche tocando no `X` no canto superior esquerdo.
== A partir de uma série
1. Abra uma série.
2. Toque no botão com o ícone **WebView**.
3. Resolva o **CAPTCHA**, se aparecer algum.
4. Feche tocando no `X` no canto superior esquerdo.
:::

### Limpar os cookies e os dados do WebView {#clearing-cookies-and-webview-data}
Isto repõe o seu **WebView** num estado limpo, incluindo quaisquer sessões iniciadas.

1. Vá a <nav to="advanced">.
1. Toque em **Limpar cookies**.
1. Toque em **Limpar dados do WebView**.

### Atualização do WebView {#webview-update}
Para atualizar o **WebView**, tem de descobrir que implementação do **WebView** é usada no seu dispositivo.

A implementação predefinida habitual depende da versão do Android, da seguinte forma:

::: tabs
== Android 10 e superior
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 e inferior
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** e superior
Os utilizadores de versões mais recentes do Android podem verificar/alterar o WebView nas [Opções de programador](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Cuidado com WebViews não padrão
Usar um **WebView** não padrão (como o **Firefox**) pode fazer com que o **Nekoyomi** funcione mal ou falhe.

O melhor é usar o [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) padrão ou o [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

O **Cloudflare**, um mecanismo anti-bots, é usado por algumas fontes.
Algumas fontes têm intencionalmente uma proteção **Cloudflare** mais elevada para dissuadir aplicações como o **Nekoyomi**.

### Lidar com ciclos do Cloudflare {#dealing-with-cloudflare-looping}
Algumas fontes podem usar uma proteção **Cloudflare** mais avançada, o que faz com que o **WebView** recarregue continuamente ao tentar contorná-la com a solução acima.
Se isto acontecer, experimente [Aceder ao site através do WebView](#accessing-websites-via-webview).

### Alterar o seu agente de utilizador {#changing-your-user-agent}
Uma cadeia de agente de utilizador partilha informações sobre quem faz o pedido com os sites, o que pode afetar a deteção de bots do **Cloudflare**.
Embora algumas fontes tenham cadeias de agente de utilizador específicas, a maioria usa a predefinida da aplicação.

::: info Alterar o seu agente de utilizador
1. Vá a <nav to="advanced">.
1. Substitua a **Cadeia de agente de utilizador padrão** por outra cadeia de agente de utilizador.
   >    [Eis um site de referência](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Pode usar qualquer cadeia de agente de utilizador disponível no site de referência ou que encontre ao pesquisar online.
   * Poderá ter de experimentar diferentes agentes de utilizador de diferentes dispositivos, navegadores e/ou sistemas operativos.
1. Depois de alterar a cadeia de agente de utilizador, não se esqueça de reiniciar a aplicação e de verificar no WebView se passa a verificação.
:::

::: tip Estes métodos não resultaram?
Aguarde que a fonte reduza a proteção ou mude para outras fontes.
:::

## Geral {#general}

### Obter registos de falhas/erros {#obtaining-crash-error-logs}
Para investigar falhas, vá a <nav to="advanced"> e toque em **Compartilhar registros de falha**.

![Exportar registos de falhas](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Obter mais registos {#obtaining-more-logs}
Para diagnosticar um comportamento anormal da aplicação, grave os registos do dispositivo com um [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Problemas na instalação da aplicação ou de extensões {#app-or-extension-installation-issues}
Está a ter problemas ao tentar instalar ficheiros `.apk` da aplicação ou de extensões?
Siga estes passos:

1. Instale o [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) a partir da Google Play Store.
1. Experimente instalar o seu `.apk` a partir do Split APK Installer.

::: warning
O Split APK Installer não é suportado no Android 13 ou superior
:::

O **Split APK Installer** ajuda a mostrar mensagens de erro mais claras ou pode até instalar o seu `.apk` sem problemas.
Os erros mais comuns incluem:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Se vir este erro ao instalar o `.apk` por cima de uma versão existente obtida noutro lado (por exemplo, uma versão não oficial), significa que as assinaturas não coincidem.
É necessário fazer uma cópia de segurança dos dados, desinstalar e fazer uma instalação limpa.
:::

::: details `DISPLAY_NAME column is null`
Este erro indica que o `.apk` está corrompido.
Experimente transferir o `.apk` novamente.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Este erro sugere que o `.apk` não é compatível com a arquitetura do seu CPU.
Obtenha a versão adequada ou um `.apk` universal (ou seja, a opção com o maior tamanho de ficheiro no GitHub).
:::
