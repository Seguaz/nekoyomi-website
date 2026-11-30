---
title: Усунення несправностей
titleTemplate: Посібники
description: Виникли проблеми з джерелом чи застосунком? Ось як їх усунути.
---

# Усунення несправностей {#troubleshooting}

Виникли проблеми з джерелом чи застосунком? Ось як їх усунути.

Також обов’язково загляньте в [Часті запитання](/docs/faq/general), щоб дізнатися, як розв’язати поширені проблеми.

## WebView {#webview}

### Доступ до сайтів через WebView {#accessing-websites-via-webview}
Відкривши джерело чи тайтл, перейдіть до <nav to="webview"> або просто натисніть значок <nav to="webview-single"> прямо на сторінці тайтлу.

::: tabs
== З розділу «Огляд»
1. Відкрийте **Огляд** на нижній панелі навігації.
2. Натисніть потрібне джерело.
3. Натисніть значок **WebView** на верхній панелі інструментів.
4. Пройдіть **CAPTCHA**, якщо вона з’явиться.
5. Закрийте, натиснувши `X` у верхньому лівому куті.
== Із тайтлу
1. Відкрийте тайтл.
2. Натисніть кнопку зі значком **WebView**.
3. Пройдіть **CAPTCHA**, якщо вона з’явиться.
4. Закрийте, натиснувши `X` у верхньому лівому куті.
:::

### Очищення куки та даних WebView {#clearing-cookies-and-webview-data}
Це скидає **WebView** до початкового стану, зокрема всі входи в облікові записи.

1. Перейдіть до <nav to="advanced">.
1. Натисніть **Очистити куки**.
1. Натисніть **Очистити дані WebView**.

### Оновлення WebView {#webview-update}
Щоб оновити **WebView**, потрібно з’ясувати, яка реалізація **WebView** використовується на вашому пристрої.

Типова реалізація за замовчуванням залежить від версії Android:

::: tabs
== Android 10 і новіші
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 і старіші
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** і новіші
У новіших версіях Android перевірити чи змінити WebView можна в [параметрах розробника](https://developer.android.com/studio/debug/dev-options).
:::

::: warning Обережно з нестандартним WebView
Використання нестандартного **WebView** (наприклад, **Firefox**) може спричинити збої в роботі **Nekoyomi** або його аварійне закриття.

Найкраще використовувати стандартний [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) або [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome).
:::

## Cloudflare {#cloudflare}

**Cloudflare** — це механізм захисту від ботів, який використовують деякі джерела.
Деякі джерела навмисно вмикають посилений захист **Cloudflare**, щоб відлякати застосунки на кшталт **Nekoyomi**.

### Що робити із зацикленням Cloudflare {#dealing-with-cloudflare-looping}
Деякі джерела можуть використовувати складніший захист **Cloudflare**, через що **WebView** постійно перезавантажується, коли ви намагаєтеся обійти його способом, описаним вище.
У такому разі спробуйте [доступ до сайту через WebView](#accessing-websites-via-webview).

### Зміна user agent {#changing-your-user-agent}
Рядок user agent передає сайтам інформацію про того, хто надсилає запит, і може впливати на виявлення ботів **Cloudflare**.
Хоча деякі джерела мають власні рядки user agent, більшість використовує типовий рядок застосунку.

::: info Зміна user agent
1. Перейдіть до <nav to="advanced">.
1. Замініть **Типовий user agent** на інший рядок user agent.
   >    [Ось довідковий сайт](https://www.whatismybrowser.com/guides/the-latest-user-agent/).
   * Ви можете використати будь-який рядок user agent із довідкового сайту або знайдений в інтернеті.
   * Можливо, доведеться спробувати різні user agent з різних пристроїв, браузерів і/або операційних систем.
1. Після зміни рядка user agent не забудьте перезапустити застосунок і перевірити у WebView, чи проходить перевірка.
:::

::: tip Ці способи не допомогли?
Зачекайте, поки джерело послабить захист, або перейдіть на інші джерела.
:::

## Загальне {#general}

### Отримання журналів збоїв і помилок {#obtaining-crash-error-logs}
Щоб дослідити збій, перейдіть до <nav to="advanced"> і натисніть **Поділіться журналами збоїв**.

![Журнали збоїв](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### Отримання додаткових журналів {#obtaining-more-logs}
Щоб діагностувати незвичну поведінку застосунку, запишіть журнали пристрою за допомогою [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp).

### Проблеми зі встановленням застосунку або розширень {#app-or-extension-installation-issues}
Виникають проблеми під час встановлення файлів `.apk` застосунку чи розширень?
Виконайте такі кроки:

1. Встановіть [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) із Google Play.
1. Спробуйте встановити свій `.apk` через Split APK Installer.

::: warning
Split APK Installer не підтримується на Android 13+
:::

**Split APK Installer** показує зрозуміліші повідомлення про помилки, а іноді навіть успішно встановлює ваш `.apk` без жодних проблем.
Поширені помилки:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
Якщо ця помилка з’являється, коли ви встановлюєте `.apk` поверх наявної збірки з іншого місця (наприклад, неофіційної), це означає, що підписи не збігаються.
Потрібно створити резервну копію даних, видалити застосунок і встановити його заново.
:::

::: details `DISPLAY_NAME column is null`
Ця помилка вказує на пошкоджений `.apk`.
Спробуйте завантажити `.apk` ще раз.
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
Ця помилка означає, що `.apk` несумісний з архітектурою вашого процесора.
Завантажте відповідну версію або універсальний `.apk` (тобто варіант із найбільшим розміром файлу на GitHub).
:::
