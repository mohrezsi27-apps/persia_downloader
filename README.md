<div align="center">

# Persia Downloader

**Fast, lightweight, and reliable multi-segment download manager for Android**  
**مدیریت دانلود سریع، کم‌حجم و هوشمند برای اندروید**

[![Version](https://img.shields.io/badge/Version-27.0-0EA5E9?style=for-the-badge)](https://raw.githubusercontent.com/mohrezsi27-apps/persia_downloader/refs/heads/main/download/releases/PersiaDownloader_v27.0.apk)
[![Size](https://img.shields.io/badge/APK%20Size-~3.6%20MB-10B981?style=for-the-badge)](https://raw.githubusercontent.com/mohrezsi27-apps/persia_downloader/refs/heads/main/download/releases/PersiaDownloader_v27.0.apk)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9336)-22C55E?style=for-the-badge&logo=android&logoColor=white)](https://raw.githubusercontent.com/mohrezsi27-apps/persia_downloader/refs/heads/main/download/releases/PersiaDownloader_v27.0.apk)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#tech-stack)

<br />

[![Download APK](https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20Download%20PersiaDownloader__v27.0.apk-0284C7?style=for-the-badge)](https://raw.githubusercontent.com/mohrezsi27-apps/persia_downloader/refs/heads/main/download/releases/PersiaDownloader_v27.0.apk)

<br />

[🇺🇸 English](#english) • [پارسی](#persian) • [Repository](https://github.com/mohrezsi27-apps/persia_downloader)

</div>

---

<a id="english"></a>

## 🇺🇸 English

**Persia Downloader** is a compact (~3.6 MB), ad-free, offline-first Android download manager built with Kotlin and Jetpack Compose. It combines a multi-segment download engine, HLS stream merging, dual-layer background scheduling, a draggable floating Share panel, visual multi-slide selection, and on-device audio extraction in one streamlined interface.

### Key Features

* **Multi-Segment High-Speed Engine:** Splits downloads into up to **8 parallel segments** (up to **3 concurrent downloads**) with pause, resume, redownload, and automatic network recovery.
* **Real Server Resolutions & HLS Support:** Fetches actual server resolutions (`480p` to `4K`) and automatically downloads and merges `.m3u8` HLS streams.
* **Visual Multi-Slide Picker:** Displays image thumbnails for multi-slide posts so you can download individual, selected, or all slides in one batch.
* **Dual-Layer Background Scheduling (Works While Closed):** Set start and end times per file or via a daily schedule window. Powered by `AlarmManager` (`setAlarmClock`) + `JobScheduler` backup, with network-loss notifications and automatic resume upon reconnection.
* **Floating Share Panel:** Share any link from browsers or apps directly to Persia Downloader to inspect file size, type, quality, and thumbnails in a draggable floating window—or queue links for later.
* **Full Notification Controls:** Live progress notifications displaying file name, progress %, speed, and direct **Start**, **Pause**, **Cancel**, and **Exit** actions.
* **Visual File Manager:** Automatically organizes files in `Downloads/PersiaDownloader` by type (`video`, `audio`, `image`, `document`, `archive`, `apk`, `other`) with media thumbnails, metadata inspection (resolution, duration, bitrate), search, rename, batch share, and batch delete.
* **Video-to-Audio Extractor:** Extract audio from downloaded videos as **M4A** (`128`–`320 kbps`) or lossless **WAV** in Stereo/Mono with instant cancel support.
* **Customizable & Verified Updates:** Persian, English, and System language support; Day/Night/System themes; adjustable text scale; and built-in GitHub updates verified with **SHA-256**.

### Supported Sources

Direct file links, web pages, HLS (`.m3u8`) streams, Aparat, TikTok, X (Twitter), Reddit, Telegram, Pinterest, Facebook, SoundCloud, and Vimeo.  
> *Note: Instagram and YouTube links are intentionally not supported.*

### Download & Installation

1. Download **`PersiaDownloader_v27.0.apk`** directly:  
   [Download PersiaDownloader_v27.0.apk (v27.0)](https://raw.githubusercontent.com/mohrezsi27-apps/persia_downloader/refs/heads/main/download/releases/PersiaDownloader_v27.0.apk)
2. Install the APK on **Android 8.0 (API 26) or higher**.
3. To ensure **scheduled downloads run reliably when the app is completely closed**, enable the following permissions on first launch (or via **Settings → Storage & Schedule → Background & Schedule Permissions**):
   * **Notifications** (live progress & network alerts)
   * **Exact Alarms & Reminders**
   * **Unrestricted Battery Usage**
   * **Background AutoStart** *(on Xiaomi, Samsung, Huawei, Oppo, and Vivo devices)*

### Tech Stack

* **Language & UI:** Kotlin, Jetpack Compose (Material 3)
* **Data & Concurrency:** Room Database (KSP), Kotlin Coroutines, StateFlow
* **Network & Media:** OkHttp, Kotlinx Serialization, Android `MediaExtractor` / `MediaCodec` / `MediaMuxer`
* **Background Scheduling:** Foreground Service (`dataSync`), `AlarmManager`, `JobScheduler`

---

<a id="persian"></a>
<div dir="rtl">

<h2><img src="assets/flag-lion-and-sun.png" alt="پرچم شیر و خورشید" width="26" /> پارسی</h2>

**Persia Downloader** یک مدیریت دانلود سبک (حدود ۳٫۶ مگابایت)، بدون تبلیغات و مستقل برای اندروید است که با Kotlin و Jetpack Compose توسعه یافته است. این برنامه دانلود چندتکه‌ای پرسرعت، ادغام استریم‌های HLS، زمان‌بندی مطمئن در حالت بسته، پنل شناور اشتراک‌گذاری، انتخاب تصویری اسلایدها و استخراج صدا از ویدیو را در یک رابط کاربری ساده و منظم گرد هم می‌آورد.

### ویژگی‌های اصلی

* **موتور دانلود چندتکه‌ای و پرسرعت:** دریافت هم‌زمان تا **۸ قطعه** (و تا **۳ دانلود هم‌زمان**) با پشتیبانی از توقف، ادامه، دانلود مجدد و بازیابی خودکار هنگام قطع و وصل شدن شبکه.
* **کیفیت واقعی سرور و پشتیبانی از HLS:** واکشی رزولوشن‌های واقعی سرور (`480p` تا `4K`) و دانلود و ادغام خودکار استریم‌های `m3u8`.
* **انتخابگر تصویری اسلایدها:** نمایش تصویر پیش‌نمایش هر اسلاید در پست‌های چنداسلایدی برای انتخاب و دانلود تکی، دلخواه یا دسته‌جمعی.
* **زمان‌بندی دولایه (حتی در حالت کاملاً بسته):** تعیین ساعت شروع و پایان برای هر فایل یا به‌صورت بازه روزانه با ترکیب `AlarmManager` (`setAlarmClock`) و پشتیبان `JobScheduler`، همراه با هشدار قطع اینترنت و شروع خودکار پس از وصل شدن شبکه.
* **پنل شناور اشتراک‌گذاری (Share):** با اشتراک‌گذاری لینک از مرورگر یا سایر برنامه‌ها، حجم، نوع، کیفیت و پیش‌نمایش فایل را در پنل شناور قابل جابه‌جایی بررسی کنید یا آن را به صف انتظار بفرستید.
* **کنترل کامل اعلان‌ها:** نمایش نام فایل، درصد پیشرفت، سرعت دانلود و دکمه‌های مستقیم **شروع**، **توقف**، **لغو** و **خروج** در نوار اعلان.
* **مدیریت بصری فایل‌ها:** تفکیک خودکار فایل‌ها در مسیر `Downloads/PersiaDownloader` بر اساس نوع (`video`، `audio`، `image`، `document`، `archive`، `apk`، `other`) همراه با تصویر پیش‌نمایش، اطلاعات کامل (رزولوشن، مدت، بیت‌ریت)، جستجو، تغییر نام، ارسال و حذف دسته‌جمعی.
* **استخراج صدا از ویدیو:** استخراج صدای ویدیوهای دانلودشده با فرمت **M4A** (بیت‌ریت ۱۲۸ تا ۳۲۰ kbps) یا **WAV** بدون افت در حالت استریو/مونو با امکان لغو فوری.
* **شخصی‌سازی و بروزرسانی ایمن:** پشتیبانی از زبان پارسی، انگلیسی و پیش‌فرض سیستم، پوسته روز/شب/سیستم، تنظیم اندازه متن و بررسی بروزرسانی مستقیم از گیت‌هاب با راستی‌آزمایی **SHA-256**.

### منابع پشتیبانی‌شده

لینک‌های مستقیم فایل، صفحات وب، استریم‌های HLS (`.m3u8`)، آپارات، تیک‌تاک، ایکس (توییتر)، ردیت، تلگرام، پینترست، فیس‌بوک، ساندکلاد و ویمیو.  
> *توجه: لینک‌های اینستاگرام و یوتیوب پشتیبانی نمی‌شوند.*

### دانلود مستقیم و نصب

1. فایل **`PersiaDownloader_v27.0.apk`** را به‌صورت مستقیم دریافت کنید:  
   [دانلود مستقیم PersiaDownloader_v27.0.apk (نسخه ۲۷.۰)](https://raw.githubusercontent.com/mohrezsi27-apps/persia_downloader/refs/heads/main/download/releases/PersiaDownloader_v27.0.apk)
2. فایل APK را روی **اندروید ۸ (API 26) یا بالاتر** نصب کنید.
3. برای اجرای دقیق **دانلودهای زمان‌بندی‌شده در حالت بسته بودن کامل برنامه**، مجوزهای زیر را در اولین ورود (یا از مسیر **تنظیمات ← ذخیره‌سازی و زمان‌بندی ← مجوزهای پس‌زمینه و زمان‌بندی**) فعال کنید:
   * **اعلان‌ها (Notifications)**
   * **آلارم و یادآور دقیق**
   * **باتری بدون محدودیت (Unrestricted)**
   * **شروع خودکار پس‌زمینه (AutoStart)** *(در گوشی‌های شیائومی، سامسونگ، هواوی، اوپو و ویوو)*

### سازنده

توسعه‌یافته توسط **MohRez Si 27** — [مخزن گیت‌هاب](https://github.com/mohrezsi27-apps/persia_downloader)

</div>
