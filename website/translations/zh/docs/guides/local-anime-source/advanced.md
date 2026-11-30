---
title: 高级编辑
titleTemplate: 本地动画源 - 指南
description: 高级的本地动画元数据编辑，让书架整理得更好。
---

# 高级编辑 {#advanced-editing}
高级的本地动画元数据编辑，让书架整理得更好。

## 编辑本地动画详情 {#editing-local-anime-details}

你可以为本地动画添加详情。
与来自其他图源的动画一样，你可以添加作品的相关信息，例如 `author`、`artist`、`description` 和 `genre` 标签。

要在导入本地动画的同时导入详情，你需要创建一个名为 `details.json` 的 JSON 文件。
该文件必须放在**动画**文件夹中。
此文件将以 `JSON` 格式包含作品的扩展详情。
你可以参考下面的示例来编写该文件。
文件放好后，应用会在你首次打开该动画时加载这些数据，你也可以下拉刷新详情。

你可以复制以下示例，并根据需要编辑详情：

```json
{
  "title": "Example Title",
  "author": "Example Author",
  "artist": "Example Artist",
  "description": "Example Description",
  "genre": ["genre 1", "genre 2", "etc"],
  "status": "0",
  "_status values": ["0 = Unknown", "1 = Ongoing", "2 = Completed", "3 = Licensed", "4 = Publishing finished", "5 = Cancelled", "6 = On hiatus"]
}
```
::: tip
如果你不想手动创建 `details.json` 文件，可以使用[这个网站](https://aniyomi-local.netlify.app)
:::

## 编辑剧集详情 {#editing-episode-details}

同样，每一集的详情也可以通过 JSON 文件进行自定义。

要自定义详情，请创建一个名为 `episodes.json` 的 JSON 文件。
该文件必须放在**动画**文件夹中。
此 JSON 文件的结构是一个由 JSON 对象组成的列表。
每个 JSON 对象都必须包含 `episode_number` 键，并可选择包含 `name`、`date_upload` 或 `scanlator` 键。

示例如下：

```json
[
  {
    "episode_number": 1,
    "name": "Ep 1 - Good vs. Evil",
    "date_upload": "2023-01-26T00:00:00"
  },
  {
    "episode_number": 1.5,
    "name": "Ep 1.5 - Inori",
    "scanlator": "Ending"
  }
]
```
::: warning 须知
由于 Nekoyomi 会使用 `episode_number` 键来匹配剧集，因此列表中 JSON 对象的顺序并不重要。
:::

## 使用自定义封面图片 {#using-a-custom-cover-image}

你还可以为每部本地作品使用自定义图片作为封面。

为此，只需将图片文件（必须命名为 `cover.jpg`）放在该动画文件夹的根目录中。
之后，应用就会在本地动画源列表中使用你的自定义图片。

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
