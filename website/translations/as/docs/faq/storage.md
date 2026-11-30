---
title: সংৰক্ষণ
titleTemplate: সঘনাই সোধা প্ৰশ্ন
description: সংৰক্ষণৰ অনুমতিসমূহ বুজি পোৱা।
---

# সংৰক্ষণ স্থান {#storage-location}

Nekoyomi-এ বাছনি কৰা এটা সংৰক্ষণ স্থানত কেইবাটাও বস্তু পৰিচালনা কৰে, স্বয়ংক্ৰিয় ব্যাকআপ, অধ্যায়ৰ ডাউনলোড আৰু স্থানীয় উৎসকে ধৰি।

তলত ফ’ল্ডাৰৰ গঠনটো দেখুওৱা হৈছে:

:::info উদাহৰণ
<div class="tree">
  <ul>
    <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
    <span class="folder root">[আপুনি বাছনি কৰা সংৰক্ষণ স্থান]</span>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">autobackup</span>
      <ul>
        <li>
          <img src="/img/tachiyomi-book.png" alt="ফাইল" class="tree-icon icon-tachiyomi">
          <span class="file jpg">app.nekoyomi_yyyy-mm-dd_hh-mm<span class="file-extension">.tachibk</span></span>
        </li>
        <li>
          <img src="/img/tachiyomi-book.png" alt="ফাইল" class="tree-icon icon-tachiyomi">
          <span>...</span>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">downloads</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder dynamic">উৎসৰ নাম (ভাষা)</span>
            <ul>
              <li>
                <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
                <span class="folder dynamic">এনিমেৰ শিৰোনাম</span>
                <ul>
                  <li>
                    <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
                    <span class="file mp4">Episode_1</span>
                    <ul>
                      <li>
                        <img src="/img/video.svg" alt="ভিডিঅ’" class="tree-icon icon-video">
                        <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
                      </li>
                      <li>
                        <img src="/img/video.svg" alt="ভিডিঅ’" class="tree-icon icon-cbz">
                        <span class="file mp4">...</span>
                      </li>
                    </ul>
                  </li>
                </ul>
                <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
                <span class="folder dynamic">ছিৰিজৰ শিৰোনাম</span>
                <ul>
                  <li>
                    <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-cbz">
                    <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
                  </li>
                  <li>
                    <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-cbz">
                    <span class="file cbz">...</span>
                  </li>
                </ul>
              </li>
            </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">localanime</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder dynamic">এনিমেৰ শিৰোনাম</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="ভিডিঅ’" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
            <li>
              <img src="/img/video.svg" alt="ভিডিঅ’" class="tree-icon icon-mp4">
              <span class="file mp4">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder dynamic">আন এটা এনিমেৰ শিৰোনাম</span>
          <ul>
            <li>
              <img src="/img/video.svg" alt="ভিডিঅ’" class="tree-icon icon-video">
              <span class="file mp4">Episode_1<span class="file-extension">.mp4</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">local</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder dynamic">ছিৰিজৰ শিৰোনাম</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-cbz">
              <span class="file cbz">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder dynamic">আন এটা ছিৰিজৰ শিৰোনাম</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="সংকুচিত ফাইল" class="tree-icon icon-cbz">
              <span class="file cbz">Chapter01<span class="file-extension">.cbz</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">localnovel</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder dynamic">নভেলৰ শিৰোনাম</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="ফাইল" class="tree-icon icon-epub">
              <span class="file epub">Volume01<span class="file-extension">.epub</span></span>
            </li>
            <li>
              <img src="/img/file.svg" alt="ফাইল" class="tree-icon icon-epub">
              <span class="file epub">...</span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
    <li>
      <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
      <span class="folder main">mpv-config</span>
      <ul>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder main">fonts</span>
          <ul>
            <li>
              <img src="/img/zip.svg" alt="ফন্ট ফাইল" class="tree-icon icon-ttf">
              <span class="file ttf">Font<span class="file-extension">.ttf</span></span>
            </li>
            <li>
              <img src="/img/zip.svg" alt="ফন্ট ফাইল" class="tree-icon icon-ttf">
              <span class="file ttf">...</span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder main">scripts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="স্ক্ৰিপ্ট ফাইল" class="tree-icon icon-script">
              <span class="file lua">script<span class="file-extension">.lua</span></span>
            </li>
          </ul>
        </li>
        <li>
          <img src="/img/folder.svg" alt="ফ’ল্ডাৰ" class="tree-icon icon-folder">
          <span class="folder main">script-opts</span>
          <ul>
            <li>
              <img src="/img/file.svg" alt="স্ক্ৰিপ্ট কনফিগ ফাইল" class="tree-icon icon-conf">
              <span class="file conf">opts<span class="file-extension">.conf</span></span>
            </li>
          </ul>
        </li>
      </ul>
    </li>
  </ul>
</div>
:::

ফৰ্কসমূহৰ মাজত সম্ভাব্য সংঘাত এৰাবলৈ ব্যাকআপ ফাইলৰ নামৰ উপসৰ্গবোৰ এপটোৰ বাবে অনন্য।

## v0.14.x বা তাতকৈ পুৰণি সংস্কৰণৰ পৰা স্থানান্তৰ {#migrating-from-v0-14-x-or-earlier}

যদি আপুনি আগতে ডিফল্ট স্থানসমূহ ব্যৱহাৰ কৰি আছিল, তেন্তে কেৱল আগৰে পৰা থকা `Nekoyomi` ফ’ল্ডাৰটো বাছনি কৰক।

::: warning
যদি আপোনাৰ এটা `downloads` ফ’ল্ডাৰ আগৰে পৰা আছে, তেন্তে আপুনি ইয়াক ৰখা ওপৰৰ ফ’ল্ডাৰটো বাছনি কৰিব লাগে (যদি প্ৰযোজ্য হয়; আপোনাৰ সংৰক্ষণৰ ৰুট বাছনি নকৰিব) বা আপোনাৰ ডাউনলোডসমূহ এটা নতুন স্থানলৈ স্থানান্তৰ কৰিব লাগে।

ওপৰৰ উদাহৰণটো মন কৰক, য’ত `downloads` হৈছে ছেট কৰা স্থানটোৰ _ভিতৰত_ থকা এটা ফ’ল্ডাৰ, আৰু প্ৰতিটো উৎসৰ ফ’ল্ডাৰ সেই `downloads` ফ’ল্ডাৰৰ _ভিতৰত_ থাকে।
:::

যদি আপুনি আপোনাৰ সংৰক্ষণ স্থান সলনি কৰিব লগা হয় বা এপৰ বাহিৰৰ পৰা ফাইলসমূহ স্থানান্তৰ কৰিছে, তেন্তে <nav to="data-and-storage"> (বা <nav to="advanced">) খুলি **ডাউনলোডসমূহ পুনৰ সূচীভুক্ত কৰক** টিপি এপটোক ফাইলসমূহ পুনৰ পৰীক্ষা কৰিবলৈ বাধ্য কৰিব লাগিব পাৰে।

# স্ক’পড ষ্ট’ৰেজ {#scoped-storage}

Android 11-ৰ পৰা, ব্যৱহাৰকাৰীৰ বাবে উন্নত সুৰক্ষাৰ অৰ্থে বেছিভাগ এপক [স্ক’পড ষ্ট’ৰেজ](https://developer.android.com/about/versions/11/privacy/storage) ব্যৱহাৰ কৰিবলৈ বাধ্য কৰা হয়, যাতে এপসমূহে ডিভাইচৰ সকলোবোৰ পঢ়িব নোৱাৰে।

**স্ক’পড ষ্ট’ৰেজ**-ৰ প্ৰৱৰ্তনে **Nekoyomi**-ৰ সংৰক্ষণ সম্পৰ্কীয় বিভিন্ন কাৰ্যক প্ৰভাৱিত কৰে।
**স্ক’পড ষ্ট’ৰেজ**-ৰ নিজস্ব বিলম্বৰ বাবে এই কাৰ্যসমূহ লেহেমীয়া হ’ব পাৰে, যাৰ বিষয়ে [ইয়াত](https://www.xda-developers.com/android-q-storage-access-framework-scoped-storage/) বিস্তাৰিতভাৱে আলোচনা কৰা হৈছে।

ই অধ্যায় মচা, পুথিভঁৰাল ল’ড হোৱাৰ সময়, ডাউনলোড বা স্থানীয় উৎসৰ দৰে স্থানীয় ফাইলত প্ৰৱেশ কৰা আদি কামত প্ৰভাৱ পেলাব পাৰে। সদায়ৰ দৰে, বিলম্ব চিন্তাৰ বিষয় হ’লে SD কাৰ্ডতকৈ আভ্যন্তৰীণ সংৰক্ষণ ব্যৱহাৰ কৰাটো পৰামৰ্শযোগ্য।

<style scoped>
  @import "../../.vitepress/theme/styles/tree.styl"
</style>
