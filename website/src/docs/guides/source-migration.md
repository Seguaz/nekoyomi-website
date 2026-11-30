---
title: Source migration
titleTemplate: Guides
description: Migration is the process of moving series between sources without losing progress.
---

# Source migration {#source-migration}
Migration is the process of moving series between sources without losing progress. This is most often used when a source is no longer accessible or another source is more up-to-date.

::: warning
Always make sure to have a backup in case anything unexpected occurs.
:::

::: danger
Downloaded episode(s)/chapter(s) do not transfer with migrations.

Migrations with downloaded episode(s)/chapter(s) may leave the download behind.
You will need to remove these manually with a file manager.
:::

## Migration guide {#migration-guide}

::::tabs
==Nekoyomi
### Migrating from Series {#migrating-from-series}

1. Tap into a **Series** in your Library.
1. Tap **Overflow** -> **Migrate**.
    > **Nekoyomi** will do a global search of all the sources you have installed and enabled.
1. Select the **Sources** you'd like to search and migrate _to_ and hit the arrow at the bottom right.
1. Wait until it is found and select _done_ in the top right and you're done.

    > If a series is not found, or is wrong you can manually search it by pressing Overflow -> **Search manually**

### Migrating from Source {#migrating-from-source}

1. Tap into Browse on the bottom navbar.
1. Open the **Migrate Anime**, **Migrate Manga** or **Migrate Novels** tab at the top.
1. Select the **Source** that you'd like to migrate _from_.
1. Tap the **Series** you'd like to migrate _from_ the **Source**.

    > **Nekoyomi** will do a global search of all the sources you have installed and enabled.
1. Select the **Source** you'd like to migrate _to_ by tapping the **Series** thumbnail.
1. Choose which data you want to transfer over, and you're done.

### Migrating several series at once {#migrating-several-series-at-once}

1. Tap into Browse on the bottom navbar and open the **Migrate Anime**, **Migrate Manga** or **Migrate Novels** tab.
1. Select the **Source** that you'd like to migrate _from_.
1. Long-press a **Series** to start selecting, then tap the other series you want to migrate (or use **Select all**).
1. Tap the **Migrate** arrow in the toolbar. **Nekoyomi** searches your sources for each series and shows the best match it finds.
1. Review the results. Tap the <nav to="overflow"> menu on any card to pick a different match by hand or to skip that series.
1. Tap **Migrate all**.
1. In **Select data to include**, choose what to bring over (such as **Chapters** or **Episodes**, **Categories** and **Custom cover**) and whether to **Delete downloaded** files of the old series.
1. Tap **Migrate** to replace the old series, or **Copy** to keep both.

::::

## Source priority {#source-priority}

You can choose the order in which sources are searched when migrating.

1. On a migration screen, open **Source priority**.
1. Drag your preferred sources to the top. Matches are searched there first, then in the rest.
1. Uncheck a source to skip it, and use the language chips to show only the sources in a given language.

The same order is used by the [automatic source fallback](/docs/guides/player-settings/internal-player-settings#automatic-source-fallback) in the video player.

::: tip
Migration respects content types: novels are only matched with novel sources, and manga only with manga sources.
:::
