---
title: সাধাৰণ সমস্যা
titleTemplate: সমস্যা সমাধান - গাইড
description: কোনো উৎস বা এপটোত সমস্যাৰ সন্মুখীন হৈছে নেকি? সাধাৰণ সমস্যাবোৰ কেনেকৈ সমাধান কৰিব, ইয়াত চাওক।
---

# সাধাৰণ সমস্যা {#common-issues}

কোনো উৎস বা এপটোত সমস্যাৰ সন্মুখীন হৈছে নেকি?
সাধাৰণ সমস্যাবোৰ কেনেকৈ সমাধান কৰিব, ইয়াত চাওক।

## মৌলিক সমস্যা {#basic-issues}

### `Cannot Access SD Card` {#cannot-access-sd-card}
* ডাউনলোডৰ স্থান SD কাৰ্ডৰ পৰা অস্থায়ীভাৱে সলনি কৰক, তাৰ পিছত আগৰ দৰে কৰি এপটো পুনৰ আৰম্ভ কৰক।
* দীঘল ফাইলৰ নামৰ বাবে এনে হয়। Android ফাইল মেনেজাৰে **>255** টা আখৰ সমৰ্থন নকৰে।
  * জনা থাকিলে, SD কাৰ্ডটো কম্পিউটাৰত সংযোগ কৰি ফাইল/ফ’ল্ডাৰৰ নাম চুটি কৰক।
* নহ’লে, SD কাৰ্ডত থকা **Nekoyomi**-ৰ ডাউনলোড ফ’ল্ডাৰটো মচি পেলাওক।

### Android 11+ ত সংৰক্ষণৰ সমস্যা {#storage-issues-with-android-11}
Scoped Storage-এ **Android 11+** ত **Nekoyomi**-ক কেনেদৰে প্ৰভাৱিত কৰে আৰু তাক কেনেকৈ সমাধান কৰিব জানিবলৈ সঘনাই সোধা প্ৰশ্নৰ [এই](/docs/faq/storage) অংশটো চাওক।

### লেহেমীয়া ল’ডিং {#slow-loading}
উৎসবোৰ লেহেমীয়া হোৱাৰ কাৰণ ৱেবছাইটটো লেহেমীয়া হোৱা, আপোনাৰ ইণ্টাৰনেট, বা উৎসই আৰোপ কৰা ৰেট লিমিট/IP নিষেধাজ্ঞা হ’ব পাৰে।

### পঢ়োঁতে লেগ হয় {#reading-is-laggy}
* অধ্যায়ত থকা অতি ডাঙৰ ছবিৰ বাবে হয়।
* RAM খালী কৰক।
* সৰু ছবি থকা উৎস ব্যৱহাৰ কৰক।

### এপ ইনষ্টল হোৱা নাই {#app-not-installed}
"[এপ বা এক্সটেনশ্বন ইনষ্টল কৰিব পৰা নাই](/docs/guides/troubleshooting/#app-or-extension-installation-issues)" অংশটো চাওক।

## উন্নত ত্ৰুটি {#advanced-errors}

### `Java.lang Exception: Failed to bypass Cloudflare` {#java-lang-exception-failed-to-bypass-cloudflare}
এই ত্ৰুটিয়ে বুজায় যে বাছনি কৰা উৎসটো **Cloudflare**-এ সুৰক্ষিত কৰি ৰাখিছে।

সমাধানৰ বাবে [Cloudflare গাইড](/docs/guides/troubleshooting/#cloudflare) চাওক।
সমস্যা থাকি গ’লে, উৎসটোত উচ্চ মাত্ৰাৰ **Cloudflare** সুৰক্ষা থাকিব পাৰে।

### `Unable to resolve host` / `Connection failed` / `Failed to connect to` / `timeout` / `connection reset` {#unable-to-resolve-host-connection-failed-failed-to-connect-to-timeout-connection-reset}
এই ত্ৰুটিবোৰে সংযোগৰ সমস্যা বুজায়। সম্ভাব্য কাৰণসমূহ:

* দুৰ্বল ইণ্টাৰনেট সংযোগ।
* এপটোৰ ইণ্টাৰনেট প্ৰৱেশাধিকাৰ নাই।
* আপোনাৰ ISP-য়ে ৱেবছাইটটো ব্লক কৰিছে।
* ৱেবছাইটটো বন্ধ হৈ আছে।

এই সমাধানবোৰ চেষ্টা কৰক:

* **DNS HTTPSৰ ওপৰত** <nav to="advanced">-ৰ অধীনত সক্ৰিয় কৰক।
* নেটৱৰ্ক সলনি কৰক (Wi-Fi, ম’বাইল ডাটা, VPN)।
* ৰাউটাৰ পুনৰ আৰম্ভ কৰক।

### `java.security.cert.CertPathValidatorException` / `Chain validation failed` {#java-security-cert-certpathvalidatorexception-chain-validation-failed}
উৎসৰ চাৰ্টিফিকেটৰ বৈধতা পৰীক্ষাত সমস্যা।

এই সমাধানবোৰ চেষ্টা কৰক:

* চাৰ্টিফিকেটৰ ম্যাদ উকলিছে নেকি পৰীক্ষা কৰক, SSL চেকাৰ ব্যৱহাৰ কৰক।
* ডিভাইচৰ তাৰিখ আৰু সময় শুদ্ধকৈ ছেট কৰক।
* **কেছ ক্লিয়াৰ কৰক** আৰু **কুকি মচা** <nav to="advanced">-ত চেষ্টা কৰক।
* নেটৱৰ্ক সলনি কৰক (Wi-Fi, ম’বাইল ডাটা, VPN)।
* ডিভাইচ পুনৰ আৰম্ভ কৰক।

### `Attempt to invoke virtual method 'com.hippo.unifile...'` {#attempt-to-invoke-virtual-method-com-hippo-unifile}

সংৰক্ষণৰ সৈতে জড়িত ত্ৰুটিৰ কাৰণসমূহ:

* সংৰক্ষণ ভৰ্তি হৈছে, ডিভাইচ/SD কাৰ্ড পৰীক্ষা কৰক।
* Android ছেটিংছত **Nekoyomi**-ক SD কাৰ্ডৰ প্ৰৱেশাধিকাৰ দিয়ক।
* ডাউনলোড ফ’ল্ডাৰৰ প্ৰৱেশাধিকাৰৰ সমস্যা, পাথবোৰ পৰীক্ষা কৰক।
* লিখা ড্ৰাইভটো ক্ষতিগ্ৰস্ত বা প্ৰৱেশযোগ্য নহয়, এটা ফাইল মেনেজাৰেৰে পৰীক্ষা কৰক।

## HTTP ত্ৰুটি {#http-errors}
HTTP ত্ৰুটিৰ সন্মুখীন হৈছে নেকি? সেইবোৰৰ অৰ্থ কি আৰু কেনেকৈ সমাধান কৰিব, ইয়াত চাওক।

### `HTTP Error: 403` - নিষিদ্ধ {#http-error-403-forbidden}
এই ত্ৰুটিৰ সম্ভাব্য কাৰণসমূহ:
* বাছনি কৰা উৎসটোত Cloudflare সুৰক্ষা আছে। সমাধানৰ বাবে [Cloudflare গাইড](/docs/guides/troubleshooting/#cloudflare) চাওক।
* উৎসটো বন্ধ হৈ থাকিব পাৰে, ছিৰিজটো আঁতৰাই দিব পাৰে, বা আপোনাৰ IP নিষিদ্ধ কৰিব পাৰে।
  > নিশ্চিত হ’বলৈ WebView খোলক।

### `HTTP Error: 404` - পোৱা নগ’ল {#http-error-404-not-found}
এই ত্ৰুটিয়ে সম্ভৱতঃ উৎসটো বন্ধ হৈ থকা বা ছিৰিজটো আঁতৰোৱা হোৱা বুজায়।
* পৰীক্ষা কৰিবলৈ **WebView** ব্যৱহাৰ কৰক।
  > ছিৰিজটোৰ বাবে বেলেগ উৎসলৈ সলনি কৰাৰ কথা বিবেচনা কৰক।

### `HTTP Error: 429` - অত্যধিক অনুৰোধ {#http-error-429-too-many-requests}
এই ত্ৰুটিয়ে বুজায় যে দ্ৰুতভাৱে ডাউনলোড/পঢ়াৰ বাবে উৎসটোৱে আপোনাৰ IP অস্থায়ীভাৱে নিষিদ্ধ কৰিছে।

### `HTTP Error: 5xx` {#http-error-5xx}
`500`, `502` আদিৰ দৰে ত্ৰুটিয়ে উৎসৰ ছাৰ্ভাৰৰ ফালৰ সমস্যা বুজায়।

উৎসটো বন্ধ হৈ আছে নেকি নিশ্চিত কৰিবলৈ [WebView-ত উৎসটো পৰীক্ষা কৰক](/docs/guides/troubleshooting/#accessing-websites-via-webview)।

### `HTTP Error: 1006` {#http-error-1006}
এই ত্ৰুটিৰ অৰ্থ হৈছে উৎসটোৱে আপোনাৰ IP অস্থায়ীভাৱে নিষিদ্ধ কৰিছে।

### `HTTP Error: 1020` {#http-error-1020}
এই ত্ৰুটিয়ে ৱেবছাইটৰ গৰাকীয়ে ছেট কৰা এটা ফায়াৰৱাল নিয়ম ভংগ কৰাৰ ইংগিত দিয়ে।
গৰাকীয়ে Cloudflare সুৰক্ষা বঢ়াব পাৰে বা তেওঁলোকৰ দেশৰ বাহিৰৰ IP ব্লক কৰিব পাৰে।

::: warning
তালিকাত নথকা ত্ৰুটিৰ বাবে বা নিৰ্দেশনাবোৰে সহায় নকৰিলে, [নিৰ্ণয়](/docs/guides/troubleshooting/diagnosis) চাওক।
:::
