---
title: Устранение неполадок
titleTemplate: Руководства
description: Проблемы с источником или приложением? Вот как их устранить.
---

# Устранение неполадок {#troubleshooting}

Проблемы с источником или приложением? Вот как их устранить.

Обязательно загляните и в [Часто задаваемые вопросы](/docs/faq/general), где описано, как решать распространённые проблемы.

## WebView {#webview}

### Открытие сайтов через WebView {#accessing-websites-via-webview}
Открыв источник или серию, перейдите в <nav to="webview"> или просто нажмите значок <nav to="webview-single"> прямо на странице серии.

::: tabs
== Из «Поисковика»
1. Откройте **Поисковик** на нижней панели навигации.
2. Нажмите на нужный источник.
3. Нажмите значок **WebView** на верхней панели инструментов.
4. Пройдите **CAPTCHA**, если она появится.
5. Закройте, нажав `X` в левом верхнем углу.
== Из серии
1. Откройте серию.
2. Нажмите кнопку со значком **WebView**.
3. Пройдите **CAPTCHA**, если она появится.
4. Закройте, нажав `X` в левом верхнем углу.
:::

### Очистка cookies и данных WebView {#clearing-cookies-and-webview-data}
Это возвращает **WebView** в исходное состояние, включая сброс всех входов в аккаунты.

1. Перейдите в <nav to="advanced">.
1. Нажмите **Очистить cookies**.
1. Нажмите **Очистить данные WebView**.

### Обновление WebView {#webview-update}
Чтобы обновить **WebView**, нужно узнать, какая реализация **WebView** используется на вашем устройстве.

Реализация по умолчанию обычно зависит от версии Android:

::: tabs
== Android 10 и выше
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 и ниже
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** и выше
На более новых версиях Android можно проверить или сменить WebView в [параметрах разработчика](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Осторожно с нестандартным WebView
Использование нестандартного **WebView** (например, **Firefox**) может привести к сбоям или вылетам **Nekoyomi**.

Лучше всего использовать стандартный [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) или [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

Некоторые источники используют **Cloudflare** — механизм защиты от ботов.
Некоторые источники намеренно усиливают защиту **Cloudflare**, чтобы препятствовать работе приложений вроде **Nekoyomi**.

### Если Cloudflare зацикливается {#dealing-with-cloudflare-looping}
Некоторые источники могут использовать более продвинутую защиту **Cloudflare**, из-за которой **WebView** постоянно перезагружается при попытке обойти её способом, описанным выше.
В этом случае попробуйте [открыть сайт через WebView](#accessing-websites-via-webview).

### Смена user agent {#changing-your-user-agent}
Строка user agent передаёт сайтам сведения о том, кто отправляет запрос, и это может влиять на обнаружение ботов в **Cloudflare**.
Хотя у некоторых источников есть собственные строки user agent, большинство использует строку приложения по умолчанию.

::: info Смена user agent
1. Перейдите в <nav to="advanced">.
1. Замените **User agent по умолчанию** другой строкой user agent.
   >    [Вот сайт-справочник](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Можно использовать любую строку user agent с этого сайта или найденную в интернете.
   * Возможно, придётся перепробовать разные user agent с разных устройств, браузеров и/или операционных систем.
1. Сменив строку user agent, не забудьте перезапустить приложение и проверить в WebView, проходит ли проверка.
:::

::: tip Эти способы не помогли?
Подождите, пока источник ослабит защиту, или перейдите на другие источники.
:::

## Общее {#general}

### Получение журналов сбоев и ошибок {#obtaining-crash-error-logs}
Чтобы расследовать сбой, перейдите в <nav to="advanced"> и нажмите **Поделиться журналом сбоев**.

![Сохранение журнала сбоев](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Получение дополнительных журналов {#obtaining-more-logs}
Чтобы выяснить причину необычного поведения приложения, запишите журналы устройства с помощью [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Проблемы с установкой приложения или расширений {#app-or-extension-installation-issues}
Возникают проблемы при установке файлов `.apk` приложения или расширений?
Выполните следующие шаги:

1. Установите [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) из Google Play.
1. Попробуйте установить свой `.apk` через Split APK Installer.

::: warning
Split APK Installer не поддерживается на Android 13+
:::

**Split APK Installer** показывает более понятные сообщения об ошибках, а может и успешно установить ваш `.apk` без проблем.
Частые ошибки:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Если эта ошибка появляется при установке `.apk` поверх сборки из другого места (например, неофициальной сборки), значит, подписи не совпадают.
Нужно сделать резервную копию данных, удалить приложение и установить его заново.
:::

::: details `DISPLAY_NAME column is null`
Эта ошибка указывает на повреждённый `.apk`.
Попробуйте скачать `.apk` заново.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Эта ошибка означает, что `.apk` несовместим с архитектурой процессора вашего устройства.
Скачайте подходящую версию или универсальный `.apk` (то есть вариант с самым большим размером файла на GitHub).
:::
