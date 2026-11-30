---
title: সমস্যা সমাধান
titleTemplate: গাইড
description: উৎস বা এপত সমস্যাৰ সন্মুখীন হৈছে নেকি? সমস্যা কেনেকৈ সমাধান কৰিব, ইয়াত চাওক।
---

# সমস্যা সমাধান {#troubleshooting}

উৎস বা এপত সমস্যাৰ সন্মুখীন হৈছে নেকি? সমস্যা কেনেকৈ সমাধান কৰিব, ইয়াত চাওক।

সাধাৰণ সমস্যাবোৰ কেনেকৈ সমাধান কৰিব জানিবলৈ [সঘনাই সোধা প্ৰশ্ন](/docs/faq/general)-সমূহো নিশ্চয়কৈ চাওক।

## WebView {#webview}

### WebView-ৰ জৰিয়তে ৱেবছাইট খোলা {#accessing-websites-via-webview}
কোনো উৎস/ছিৰিজত সোমোৱাৰ পিছত, <nav to="webview">-লৈ যাওক, বা ছিৰিজৰ ভিতৰতে থকা <nav to="webview-single"> আইকনটো পোনপটীয়াকৈ টিপক।

::: tabs
== ব্ৰাউজৰ পৰা
1. তলৰ নেভিগেচন বাৰৰ পৰা **ব্ৰাউজ কৰক** খোলক।
2. বিচৰা উৎসটো টিপক।
3. ওপৰৰ টুলবাৰত থকা **WebView** আইকনটো টিপক।
4. কোনো **CAPTCHA** দেখুৱালে সেইটো সম্পূৰ্ণ কৰক।
5. ওপৰৰ বাওঁফালে থকা `X` টিপি বন্ধ কৰক।
== এটা ছিৰিজৰ পৰা
1. এটা ছিৰিজ খোলক।
2. **WebView** আইকন বাটনটো টিপক।
3. কোনো **CAPTCHA** দেখুৱালে সেইটো সম্পূৰ্ণ কৰক।
4. ওপৰৰ বাওঁফালে থকা `X` টিপি বন্ধ কৰক।
:::

### কুকি আৰু WebView ডাটা মচা {#clearing-cookies-and-webview-data}
ই আপোনাৰ **WebView**-ক যিকোনো লগইন অৱস্থাকে ধৰি এটা পৰিষ্কাৰ অৱস্থালৈ ৰিছেট কৰে।

1. প্ৰথমে <nav to="advanced">-লৈ যাওক।
1. **কুকি মচা** টিপক।
1. **WebView ডাটা মচা** টিপক।

### WebView আপডেট {#webview-update}
**WebView** আপডেট কৰিবলৈ, আপোনাৰ ডিভাইচত কোনটো **WebView** ইমপ্লিমেণ্টেচন ব্যৱহাৰ হৈছে সেয়া বিচাৰি উলিয়াব লাগিব।

সাধাৰণতে ডিফল্ট ইমপ্লিমেণ্টেচন Android সংস্কৰণৰ ওপৰত এনেদৰে নিৰ্ভৰ কৰে:

::: tabs
== Android 10 আৰু তাতকৈ ওপৰৰ
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
== Android 7 - 9
[Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome)
== Android 6 আৰু তাতকৈ তলৰ
[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)
:::

::: tip **Android 7** আৰু তাতকৈ ওপৰৰ
নতুন Android ব্যৱহাৰকাৰীসকলে [ডেভেলপাৰ বিকল্পসমূহ](https://developer.android.com/studio/debug/dev-options)-ত WebView পৰীক্ষা/সলনি কৰিব পাৰে।
:::

::: warning অমানক WebView-ৰ সৈতে সাৱধান
অমানক **WebView** (যেনে **Firefox**) ব্যৱহাৰ কৰিলে **Nekoyomi**-এ ভালদৰে কাম নকৰিব পাৰে বা ক্ৰেশ্ব হ’ব পাৰে।

মানক [Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview) বা [Google Chrome](https://play.google.com/store/apps/details?id=com.android.chrome) ব্যৱহাৰ কৰাটোৱেই উত্তম।
:::

## Cloudflare {#cloudflare}

**Cloudflare** হৈছে এটা এণ্টি-বট ব্যৱস্থা, যিটো কিছুমান উৎসই ব্যৱহাৰ কৰে।
**Nekoyomi**-ৰ দৰে এপক বাধা দিবলৈ কিছুমান উৎসই ইচ্ছাকৃতভাৱে উচ্চ মাত্ৰাৰ **Cloudflare** সুৰক্ষা ৰাখে।

### Cloudflare লুপৰ সমাধান {#dealing-with-cloudflare-looping}
কিছুমান উৎসই অধিক উন্নত **Cloudflare** সুৰক্ষা ব্যৱহাৰ কৰিব পাৰে, যাৰ ফলত ওপৰৰ সমাধানেৰে বাইপাছ কৰোঁতে **WebView** অবিৰতভাৱে পুনৰ ল’ড হৈ থাকে।
এনে হ’লে, [WebView-ৰ জৰিয়তে ৱেবছাইটটো খোলা](#accessing-websites-via-webview) চেষ্টা কৰক।

### আপোনাৰ ইউজাৰ এজেন্ট সলনি কৰা {#changing-your-user-agent}
এটা ইউজাৰ এজেন্ট ষ্ট্ৰিঙে অনুৰোধকাৰীৰ তথ্য ৱেবছাইটৰ সৈতে শ্বেয়াৰ কৰে, যিয়ে **Cloudflare**-ৰ বট চিনাক্তকৰণত প্ৰভাৱ পেলাব পাৰে।
কিছুমান উৎসৰ নিজা ইউজাৰ এজেন্ট ষ্ট্ৰিং থাকিলেও, বেছিভাগেই এপৰ ডিফল্টটোৰ ওপৰত নিৰ্ভৰ কৰে।

::: info আপোনাৰ ইউজাৰ এজেন্ট সলনি কৰা
1. প্ৰথমে <nav to="advanced">-লৈ যাওক।
1. **ডিফল্ট ইউজাৰ এজেন্ট ষ্ট্ৰিং**-ৰ ঠাইত বেলেগ এটা ইউজাৰ এজেন্ট ষ্ট্ৰিং দিয়ক।
   >    [ইয়াত এটা প্ৰসংগ ৱেবছাইট আছে](https://www.whatismybrowser.com/guides/the-latest-user-agent/)।
   * আপুনি প্ৰসংগ ৱেবছাইটত বা অনলাইনত সন্ধান কৰি পোৱা যিকোনো ইউজাৰ এজেন্ট ষ্ট্ৰিং ব্যৱহাৰ কৰিব পাৰে।
   * আপুনি বেলেগ বেলেগ ডিভাইচ, ব্ৰাউজাৰ, আৰু/বা অপাৰেটিং ছিষ্টেমৰ বেলেগ বেলেগ ইউজাৰ এজেন্ট চেষ্টা কৰিব লগা হ’ব পাৰে।
1. ইউজাৰ এজেন্ট ষ্ট্ৰিং সলনি কৰাৰ পিছত, এপটো পুনৰ আৰম্ভ কৰিবলৈ আৰু পৰীক্ষাত উত্তীৰ্ণ হয় নেকি চাবলৈ WebView পৰীক্ষা কৰিবলৈ মনত ৰাখিব।
:::

::: tip এই পদ্ধতিবোৰে কাম নকৰিলে?
উৎসটোৱে ইয়াৰ সুৰক্ষা কমোৱালৈকে অপেক্ষা কৰক বা বেলেগ উৎসলৈ সলনি কৰক।
:::

## সাধাৰণ {#general}

### ক্ৰেশ্ব/ত্ৰুটি লগ সংগ্ৰহ কৰা {#obtaining-crash-error-logs}
ক্ৰেশ্বৰ অনুসন্ধানৰ বাবে, <nav to="advanced">-লৈ যাওক আৰু **ক্ৰাশ লগসমূহ ভাগ কৰক** টিপক।

![ক্ৰাশ লগসমূহ ভাগ কৰক](/docs/guides/troubleshooting/dump-crash-logs.dark.webp =512x386)

### অধিক লগ সংগ্ৰহ কৰা {#obtaining-more-logs}
এপৰ অস্বাভাৱিক আচৰণ নিৰ্ণয় কৰিবলৈ, এটা [Logcat Reader](https://play.google.com/store/apps/details?id=com.dp.logcatapp) ব্যৱহাৰ কৰি ডিভাইচৰ লগ ৰেকৰ্ড কৰক।

### এপ বা এক্সটেনশ্বন ইনষ্টলেচনৰ সমস্যা {#app-or-extension-installation-issues}
এপ বা এক্সটেনশ্বনৰ `.apk` ফাইল ইনষ্টল কৰিবলৈ চেষ্টা কৰোঁতে সমস্যাৰ সন্মুখীন হৈছে নেকি?
এই পদক্ষেপসমূহ অনুসৰণ কৰক:

1. Google Play Store-ৰ পৰা [Split APK Installer](https://play.google.com/store/apps/details?id=com.aefyr.sai) ইনষ্টল কৰক।
1. Split APK Installer-ৰ পৰা আপোনাৰ `.apk` ইনষ্টল কৰিবলৈ চেষ্টা কৰক।

::: warning
Split APK Installer Android 13+ ত সমৰ্থিত নহয়
:::

**Split APK Installer**-এ উন্নত ত্ৰুটি বাৰ্তা দেখুওৱাত সহায় কৰে, বা আনকি কোনো সমস্যা নোহোৱাকৈ আপোনাৰ `.apk` সফলভাৱে ইনষ্টলো কৰিব পাৰে।
সাধাৰণ ত্ৰুটিবোৰৰ ভিতৰত আছে:

::: details `INSTALL_FAILED_UPDATE_INCOMPATIBLE: Package app.nekoyomi signatures do not match the previously installed version; ignoring!`
আন ক’ৰবাৰ পৰা (উদাহৰণস্বৰূপে এটা অনানুষ্ঠানিক বিল্ড) ইনষ্টল কৰা বিল্ডৰ ওপৰত `.apk` ইনষ্টল কৰোঁতে এই ত্ৰুটি দেখা পোৱাটোৱে চিগনেচাৰ নিমিলাৰ ইংগিত দিয়ে।
ডাটা বেকআপ, আনইনষ্টল, আৰু নতুনকৈ ইনষ্টলেচনৰ প্ৰয়োজন।
:::

::: details `DISPLAY_NAME column is null`
এই ত্ৰুটি দেখা পোৱাটোৱে এটা ক্ষতিগ্ৰস্ত `.apk`-ৰ ইংগিত দিয়ে।
`.apk`-টো পুনৰ ডাউনলোড কৰি চাওক।
:::

::: details `INSTALL_FAILED_NO_MATCHING_ABIS`
এই ত্ৰুটি দেখা পোৱাটোৱে বুজায় যে `.apk`-টো আপোনাৰ CPU আৰ্কিটেকচাৰৰ সৈতে খাপ নাখায়।
উপযুক্ত সংস্কৰণটো বা এটা ইউনিভাৰ্চেল `.apk` (অৰ্থাৎ GitHub-ত আটাইতকৈ ডাঙৰ ফাইল আকাৰৰ বিকল্পটো) লাভ কৰক।
:::
