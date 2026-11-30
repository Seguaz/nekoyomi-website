---
title: স্থানীয় উৎস
titleTemplate: গাইড
description: নিজৰ মিডিয়া ডাউনলোড আৰু সংগঠিত কৰিব বিচৰা ব্যৱহাৰকাৰীসকলৰ বাবে।
---

# স্থানীয় উৎস {#local-source}

যদি আপুনি নিজৰ মিডিয়া ডাউনলোড আৰু সংগঠিত কৰি ভাল পায়, তেন্তে Nekoyomi-ত নিজৰ ছিৰিজ কেনেকৈ পৰিচালনা কৰিব সেয়া জানিব বিচাৰিব।

::: warning
এই পৃষ্ঠাত কিছুমান উন্নত সুবিধাৰ বিষয়ে আলোচনা কৰা হৈছে।
:::

## এপৰ পৰা আমদানি কৰা {#importing-from-the-app}

ছিৰিজ যোগ কৰাৰ আটাইতকৈ সহজ উপায় হ’ল ফাইল মেনেজাৰ অবিহনে **Nekoyomi**-ৰ পৰাই সেইবোৰ আমদানি কৰা।

1. <nav to="sources"> খুলি **স্থানীয় উৎস** টিপক।
1. টুলবাৰত থকা **আমদানি কৰক** বুটামটো টিপক।
1. ছিৰিজটোৰ বাবে এটা শিৰোনাম দিয়ক।
1. **ফাইল যোগ কৰক** বা **ফ’ল্ডাৰ যোগ কৰক** টিপক আৰু আপুনি আমদানি কৰিব বিচৰা বস্তু বাছনি কৰক। অধ্যায়ৰ উপ-ফ’ল্ডাৰসমূহ অধ্যায় হিচাপেই ৰখা হয়।
1. নিশ্চিত কৰক, আৰু ছিৰিজটো স্থানীয় উৎসত দেখা যাব।

**Nekoyomi**-এ ফাইলসমূহ ইয়াৰ `local` ফ’ল্ডাৰলৈ কপি কৰে, সেয়েহে আপোনাৰ মূল ফাইলসমূহত হাত দিয়া নহয়।

::: tip স্থানীয় ছিৰিজ মচা
স্থানীয় উৎসত কোনো ছিৰিজ হেঁচি ধৰি ৰাখক আৰু ইয়াক আৰু ইয়াৰ কপি কৰা ফাইলসমূহ আঁতৰাবলৈ **স্থানীয়ৰ পৰা মচক** বাছনি কৰক।
যদি আপুনি পিছত একেটা শিৰোনাম পুনৰ আমদানি কৰে, তেন্তে ই নতুনকৈ আৰম্ভ হয়।
:::

::: tip লাইট নভেল
`.epub` ফৰ্মেটৰ টেক্সট নভেলৰ বাবে, ইয়াৰ সলনি **স্থানীয় নভেল উৎস** ব্যৱহাৰ কৰক। [লাইট নভেল গাইড](/docs/guides/novels#local-novels) চাওক।
:::

## স্থানীয় ছিৰিজ সৃষ্টি কৰা {#creating-local-series}

1. আপুনি সংৰক্ষণ স্থান হিচাপে নিৰ্দিষ্ট কৰা স্থানত (যেনে, `/Nekoyomi/`), এটা `local` ফ’ল্ডাৰ থাকিব লাগে। শুদ্ধকৈ গঠিত ছিৰিজসমূহ তাৰ ভিতৰত ৰাখক (যেনে `/Nekoyomi/local/`)।

    > ফ’ল্ডাৰত ছিৰিজ যোগ কৰিলে, স্থানীয় ফ’ল্ডাৰটোত `.nomedia` নামৰ এটা ফাইল যোগ কৰাৰ পৰামৰ্শ দিয়া হয়, যাতে ছবিসমূহ গেলেৰীত দেখা নাযায়।

1. এতিয়া আপুনি <nav to="sources">-ত **স্থানীয় উৎস**-ৰ তলত ছিৰিজসমূহ চাব পাৰিব লাগে।

যদি আপুনি আৰু অধ্যায় যোগ কৰে, তেন্তে আপুনি অধ্যায়ৰ তালিকাখন মেনুৱেলি ৰিফ্ৰেশ্ব কৰিব লাগিব (তালিকাখন তললৈ টানি)।

সমৰ্থিত অধ্যায়ৰ ফৰ্মেটসমূহ হ’ল ভিতৰত ছবি থকা ফ’ল্ডাৰ (যেনে `.jpg`, `.png`, ইত্যাদি) বা আৰ্কাইভ ফাইল (`ZIP`/`CBZ`, `RAR`/`CBR`, `7Z`/`CB7`, `TAR`/`CBT`, আৰু `EPUB`)।
`.epub` লাইট নভেল টেক্সট হিচাপে পঢ়িবলৈ, ইয়াৰ সলনি [স্থানীয় নভেল উৎস](/docs/guides/local-novel-source/) ব্যৱহাৰ কৰক।
কিন্তু ডিৰেক্টৰী আৰু `ZIP`/`CBZ`-ৰ সৈতে ভাল কাৰ্যক্ষমতা আশা কৰিব পাৰে।

মনত ৰাখিব যে এটা ফ’ল্ডাৰ বা আৰ্কাইভ ফাইলক এটা অধ্যায় হিচাপে গণ্য কৰা হয়। উদাহৰণস্বৰূপে, একাধিক অধ্যায় থকা এটা `EPUB` ফাইলক Nekoyomi-এ এপৰ ভিতৰত স্বয়ংক্ৰিয়ভাৱে বেলেগ বেলেগ অধ্যায়ত ভাগ নকৰে।

### ফ’ল্ডাৰৰ গঠন {#folder-structure}

স্থানীয় ছিৰিজসমূহ শুদ্ধকৈ প্ৰক্ৰিয়াকৰণ কৰিবলৈ Nekoyomi-ক এটা নিৰ্দিষ্ট ফ’ল্ডাৰ গঠনৰ প্ৰয়োজন।
স্থানীয় ছিৰিজ `local` ফ’ল্ডাৰৰ পৰা পঢ়া হ’ব।
প্ৰতিটো ছিৰিজৰ এটা `Series` ফ’ল্ডাৰ আৰু এটা `Chapter` ফ’ল্ডাৰ থাকিব লাগিব।
তাৰ পিছত ছবিসমূহ অধ্যায়ৰ ফ’ল্ডাৰটোত যাব।
আৰ্কাইভ ফাইলৰ বিষয়ে অধিক তথ্যৰ বাবে তলত চাওক।
আপুনি তলৰ উদাহৰণটো চাব পাৰে:

:::info উদাহৰণ
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
    <span class="folder root">[আপোনাৰ সংৰক্ষণ স্থান]/local</span>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">[ছিৰিজৰ শিৰোনাম]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder">chapter_1</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder">chapter_2</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder">chapter_n</span>
          <ul>
            <li><span class="file">image_1<span class="file-extension">.ext</span></span></li>
            <li><span class="file">image_n<span class="file-extension">.ext</span></span></li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

Nekoyomi-এ এটা ছিৰিজত তিনিটা অধ্যায় দেখিব।
ছবি থকা ফ’ল্ডাৰটোৰ পথত ছিৰিজৰ শিৰোনাম আৰু অধ্যায়ৰ নাম দুয়োটা থাকিব লাগিব (ওপৰত দেখুওৱাৰ দৰে)।

### আৰ্কাইভ ফাইল {#archive-files}

`ZIP`/`CBZ`-ৰ দৰে আৰ্কাইভ ফাইল সমৰ্থিত, কিন্তু ইয়াৰ ভিতৰৰ ফ’ল্ডাৰ গঠন সমৰ্থিত নহয়।
আৰ্কাইভ ফাইলৰ ভিতৰৰ যিকোনো ফ’ল্ডাৰ উপেক্ষা কৰা হয়।
আপুনি আৰ্কাইভটো `Series` ফ’ল্ডাৰৰ ভিতৰত ৰাখিব লাগিব, য’ত ইয়াৰ নামটো `Chapter`-ৰ শিৰোনাম হ’ব।
ফ’ল্ডাৰ গঠন যিয়েই নহওক, আৰ্কাইভৰ ভিতৰৰ সকলো ছবি সেই অধ্যায়ৰ পৃষ্ঠা হ’ব।

#### উদাহৰণ {#example-archives}

:::tabs
== .ZIP
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
    <span class="folder root">[আপোনাৰ সংৰক্ষণ স্থান]/local</span>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">[ছিৰিজৰ শিৰোনাম]</span>
      <ul>
        <li>
          <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
          <span class="file jpg">cover<span class="file-extension">.jpg</span></span>
        </li>
        <li>
          <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-zip">
          <span class="file zip">chapter_1<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-zip">
          <span class="file zip">chapter_2<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-zip">
          <span class="file zip">chapter_n<span class="file-extension">.zip</span></span>
          <ul>
            <li>
              <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
              <span class="file jpg">image_1<span class="file-extension">.jpg</span></span>
            </li>
            <li>
              <img src="/img/jpeg.svg" alt="ফাইল" class="tree-icon icon-jpeg">
              <span class="file jpg">image_n<span class="file-extension">.jpg</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

<style scoped>
  @import "../../../.vitepress/theme/styles/tree.styl"
</style>
