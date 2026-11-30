---
title: Getting started
titleTemplate: Guides
description: Essential information to help you get set up with Nekoyomi.
---

<script setup lang="ts">
import { data as release } from "@theme/data/release.data"
</script>

# Getting started {#getting-started}

Essential information to help you get set up with Nekoyomi.

## Installation guide {#installation-guide}

### Downloading Nekoyomi {#downloading-nekoyomi}

1. Visit our [download](/download/) page to get the latest version of **Nekoyomi**.
2. After the download is complete, open the `.apk` file.
3. Proceed with the installation process.

### Adding sources {#adding-sources}

Once **Nekoyomi** is installed on your device, you can bring your own content to read from various sources:

:::: tabs
== Local source
Read or watch content stored locally on your device.

See the local source guides for instructions:
- [Manga](/docs/guides/local-manga-source/)
- [Anime](/docs/guides/local-anime-source/)
- [Novels](/docs/guides/local-novel-source/)

== External repositories
External repositories add additional sources to **Nekoyomi**. You can add external repositories by going to <nav to="browse"> and tapping **Anime extension repos** or **Manga extension repos**.

Once there, you can add a repository by entering its URL (it usually ends with `index.min.json`).
Novel repositories are added in **Novel extension repos**, as explained in the [light novels guide](/docs/guides/novels#add-novel-sources).

::: danger Caution
Nekoyomi will not provide resources for any unofficial repositories. Beware that any third-party repositories or extensions will have full access to the app and may contain malware.
:::

Once you've added a repository, go to <nav to="extensions"> and refresh the extensions list.

You can now tap the download button next to extensions to install them.

> You may need to [enable third-party installations](/docs/faq/browse/extensions#enabling-third-party-installations).

== Manual extensions
Extensions can be manually installed through `.apk` files.

::: danger Caution
Nekoyomi will not provide resources for any unofficial extensions. Beware that any third-party repositories or extensions will have full access to the app and may contain malware.
:::
::::

### Adding series to your library {#adding-series-to-your-library}

After installing the desired extension, you'll find it in the **Anime Sources**, **Manga Sources** or **Novel sources** tab.

Here's how you can add series to your library:

1. Select the source you'd like to browse.
2. You can use the **Popular**/**Latest** listings to browse, or you can search for the series name.
3. Once you've found the series that you want to add, tap on it for more details.
4. Press the "**Add to library**" button, and the series will be added to your Library, ready to be read/watched!

## Additional setup {#additional-setup}

### Series search options {#series-search-options}

If you want to search for series across all your sources, you can use the Global Search feature.

Follow these steps:

1. Go to the "**Browse**" section.
2. Open the **Anime Sources**, **Manga Sources** or **Novel sources** tab. The search covers the sources of that tab.
3. Use the Search icon in the toolbar to find series from all available sources.

In the results, choose **Pinned** to search only your pinned sources, or **All**. **Nekoyomi** remembers your choice.

### Trouble finding a specific series? {#trouble-finding-a-specific-series}

If you encounter difficulties while searching for a specific series, consider the following points:

<!-- markdownlint-disable MD004 -->
* Double-check your spelling and try again, as some sources might use **Japanese romanized** titles instead of **English** ones.
  > Example: **Boku no Hero Academia** instead of **My Hero Academia**.

* Some sources may use different spellings or wordings for titles.
  > Example: **Bungo Stray Dogs** instead of **Bungou Stray Dogs**

  > Example: **3-gatsu no Lion** instead of **Sangatsu no Lion**.
<!-- markdownlint-enable MD004 -->
