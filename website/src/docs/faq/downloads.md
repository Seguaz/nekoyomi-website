---
title: Downloads
titleTemplate: Frequently Asked Questions
description: Frequently Asked Question about Downloads.
---

# Downloads {#downloads}
Frequently Asked Question about Downloads.

## How do I download multiple chapters/episodes or series at the same time? {#how-do-i-download-multiple-chapters-episodes-or-series-at-the-same-time}
The app does not support parallel downloads from a single source to prevent potential IP bans due to excessive requests.
While this might impact speed, it's preferable over rendering a source inaccessible.

Note that Nekoyomi will download from up to five different sources in parallel.

## Why did my downloads stop midway? {#why-did-my-downloads-stop-midway}
Downloads stopping midway may be related to network connection issues or source problems.
**Nekoyomi** will provide notifications regarding encountered errors during download attempts.

If you lose connection, downloads pause and resume on their own when the connection comes back.

## How can I see how much space my downloads use? {#how-can-i-see-how-much-space-my-downloads-use}
Turn on **Show download size** in <nav to="appearance"> to see the on-disk size of each downloaded chapter or episode in its list.

## Why can't I see my downloads? {#why-can-t-i-see-my-downloads}
Downloads might not be detected due to multiple factors:

* Inaccessibility of the download location.
  > Ensure the SD card is properly detected if in use.
* Source name changes.
  > Rename the source's folder to match the new name.
* Series title modified by the source.
  > Adjust the folder title to the updated name.
* The app hasn't noticed files you moved yourself.
  > Go to <nav to="data-and-storage"> and tap **Reindex downloads**.

## Can I download novels? {#can-i-download-novels}
Yes. Novel chapters from extensions can be downloaded and read offline in the text reader.
They show up in the **Manga** tab of the download queue. They're saved as text, so **Save as CBZ archive** doesn't apply to them.

## How do I manage what's downloading? {#how-do-i-manage-what-s-downloading}
Navigate to <nav to="download-queue"> to interact with queued downloads.

Cancel all items by clicking the **Overflow** button beside a series chapter or the top right corner.

To reorder the queue, long-press and drag the `=` icon next to a queue item.

## Can I use both internal storage and external SD card storage? {#can-i-use-both-internal-storage-and-external-sd-card-storage}
No, you must choose a single location. Internal storage performs better than external SD cards.

## Why does my device photo gallery contain series thumbnails and episodes? {#why-does-my-device-photo-gallery-contain-series-thumbnails-and-episodes}
**Nekoyomi** typically prevents series images/videos in downloads from appearing in your device's photo gallery by default through a `.nomedia` file.
However, in some cases, this might not function as intended.

A quick solution is to create the `.nomedia` file yourself, name it as such, and place it in your downloads folder. If the issue pertains to local source, put the `.nomedia` file in the respective local folder.
