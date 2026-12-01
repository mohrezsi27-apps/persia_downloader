<div align="center">

# Persia Downloader

**Fast, clean, and reliable multi-segment download manager for Android**  
**مدیریت دانلود سریع، منظم و هوشمند برای اندروید**

[![Version](https://img.shields.io/badge/Version-27.0-0EA5E9?style=for-the-badge)](https://github.com/MohRezSi27/Persia-Downloader/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9336)-22C55E?style=for-the-badge&logo=android&logoColor=white)](https://github.com/MohRezSi27/Persia-Downloader/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#tech-stack)

[🇺🇸 English](#english) • [پارسی](#persian) • [Download APK](https://github.com/MohRezSi27/Persia-Downloader/releases/latest)

</div>

---

<a id="english"></a>

## 🇺🇸 English

**Persia Downloader** is a lightweight, offline-first Android download manager designed for high-speed multi-segment downloads, HLS stream merging, reliable background scheduling, visual slide selection, and built-in audio extraction—without accounts, ads, or visual clutter.

### Key Features

* **Multi-Segment High-Speed Engine:** Splits downloads into up to **8 parallel segments** (up to **3 concurrent downloads**) with pause, resume, redownload, and automatic network recovery.
* **Real Server Resolutions & HLS Support:** Fetches actual available server resolutions (480p to 4K) and automatically downloads and merges `.m3u8` HLS streams.
* **Visual Multi-Slide Picker:** Previews thumbnails for multi-slide posts so you can select single, multiple, or all slides to download at once.
* **Dual-Layer Background Scheduling (Works While Closed):** Schedule start and end times per file or via a daily auto window. Powered by `AlarmManager` (`setAlarmClock`) + `JobScheduler` backup, with network-loss alerts and automatic resume once reconnected.
* **Floating Share Panel:** Share any link from your browser or other apps directly to Persia Downloader to inspect file size, type, and thumbnails in a draggable floating panel—or send links to the waiting queue.
* **Full Notification Controls:** Live progress bar with file name, percentage, speed, and direct **Start**, **Pause**, **Cancel**, and **Exit** buttons.
* **Visual File Manager:** Automatically sorts downloads into `Downloads/PersiaDownloader` by category (`video`, `audio`, `image`, `document`, `archive`, `apk`, `other`) with media thumbnails, detailed metadata (resolution, duration, bitrate), search, rename, batch share, and batch delete.
* **Video-to-Audio Extractor:** Convert downloaded videos to **M4A** (128–320 kbps) or lossless **WAV** in Stereo or Mono with instant cancellation support.
* **Customizable & Verified Updates:** Persian/English/System language, Day/Night/System themes, adjustable text scale, and built-in GitHub updater with **SHA-256** integrity verification.

### Supported Sources

Direct file links, web pages, HLS (`.m3u8`) streams, Aparat, TikTok, X (Twitter), Reddit, Telegram, Pinterest, Facebook, SoundCloud, and Vimeo.  
> *Note: Instagram and YouTube links are intentionally not supported.*

### Installation & Setup

1. Download **`PersiaDownloader-v27.0.apk`** from the [Latest Release](https://github.com/MohRezSi27/Persia-Downloader/releases/latest).
2. Install the APK on Android 8.0 (API 26) or higher.
3. For reliable **background scheduled downloads** while the app is closed, enable the requested permissions on first launch (or via **Settings → Storage & Schedule → Background & Schedule Permissions**):
   * **Notifications** (live progress & network alerts)
   * **Exact Alarms & Reminders**
   * **Unrestricted Battery Usage**
   * **Background AutoStart** (on Xiaomi, Samsung, Huawei, Oppo, Vivo devices)

### Tech Stack

* **Language & UI:** Kotlin, Jetpack Compose (Material 3)
* **Architecture & Persistence:** Room Database (KSP), Coroutines, StateFlow
* **Networking & Media:** OkHttp, Kotlinx Serialization, Android `MediaExtractor` / `MediaCodec` / `MediaMuxer`
* **Background Execution:** Foreground Service (`dataSync`), `AlarmManager`, `JobScheduler`

---

<a id="persian"></a>
<div dir="rtl">

<h2><img src="assets/flag-lion-and-sun.png" alt="پرچم شیر و خورشید" width="26" /> پارسی</h2>

**Persia Downloader** یک مدیریت دانلود سبک، سریع و مستقل برای اندروید است که برای دانلود چندتکه‌ای پرسرعت، ادغام استریم‌های HLS، زمان‌بندی مطمئن در حالت بسته، انتخاب تصویری اسلایدها و استخراج صدا از ویدیو طراحی شده است—بدون نیاز به حساب کاربری، تبلیغات یا شلوغی اضافه.

### ویژگی‌های اصلی

* **موتور دانلود چندتکه‌ای و پرسرعت:** دریافت هم‌زمان تا **۸ قطعه** (و تا **۳ دانلود هم‌زمان**) با پشتیبانی از توقف، ادامه، دانلود مجدد و بازیابی خودکار هنگام قطع و وصل شدن اینترنت.
* **کیفیت واقعی سرور و پشتیبانی از HLS:** واکشی رزولوشن‌های واقعی سرور (480p تا 4K) و دانلود و ادغام خودکار استریم‌های `m3u8`.
* **انتخابگر تصویری اسلایدها:** نمایش تصویر پیش‌نمایش هر اسلاید در پست‌های چنداسلایدی برای انتخاب و دانلود تکی، دلخواه یا دسته‌جمعی.
* **زمان‌بندی دولایه (حتی در حالت کاملاً بسته):** تنظیم ساعت شروع و پایان برای هر فایل یا به‌صورت بازه روزانه با ترکیب `AlarmManager` (`setAlarmClock`) و پشتیبان `JobScheduler`، همراه با هشدار دقیق اختلال اینترنت و شروع خودکار پس از وصل شدن شبکه.
* **پنل شناور اشتراک‌گذاری (Share):** با اشتراک‌گذاری لینک از مرورگر یا سایر برنامه‌ها، حجم، نوع، کیفیت و پیش‌نمایش فایل را در پنل شناور قابل جابه‌جایی بررسی کنید یا آن را به صف انتظار بفرستید.
* **کنترل کامل اعلان‌ها:** نمایش نام فایل، درصد پیشرفت، سرعت دانلود و دکمه‌های مستقیم **شروع**، **توقف**، **لغو** و **خروج** در نوار اعلان.
* **مدیریت بصری فایل‌ها:** دسته‌بندی خودکار در مسیر `Downloads/PersiaDownloader` بر اساس نوع فایل (`video`، `audio`، `image`، `document`، `archive`، `apk`، `other`) همراه با تصویر پیش‌نمایش، اطلاعات کامل (رزولوشن، مدت، بیت‌ریت)، جستجو، تغییر نام، ارسال و حذف دسته‌جمعی.
* **استخراج صدا از ویدیو:** استخراج صدای ویدیوهای دانلودشده با فرمت **M4A** (بیت‌ریت ۱۲۸ تا ۳۲۰ kbps) یا **WAV** بدون افت در حالت استریو/مونو با امکان لغو فوری.
* **شخصی‌سازی و بروزرسانی ایمن:** پشتیبانی از زبان پارسی، انگلیسی و پیش‌فرض سیستم، پوسته روز/شب/سیستم، تنظیم اندازه متن و بررسی بروزرسانی مستقیم از گیت‌هاب با راستی‌آزمایی **SHA-256**.

### منابع پشتیبانی‌شده

لینک‌های مستقیم فایل، صفحات وب، استریم‌های HLS (`.m3u8`)، آپارات، تیک‌تاک، ایکس (توییتر)، ردیت، تلگرام، پینترست، فیس‌بوک، ساندکلاد و ویمیو.  
> *توجه: لینک‌های اینستاگرام و یوتیوب پشتیبانی نمی‌شوند.*

### نصب و راه‌اندازی

1. فایل **`PersiaDownloader-v27.0.apk`** را از بخش [آخرین انتشار (Latest Release)](https://github.com/MohRezSi27/Persia-Downloader/releases/latest) دریافت و نصب کنید (نیازمند اندروید ۸ به بالا).
2. برای اجرای دقیق **دانلودهای زمان‌بندی‌شده در حالت بسته بودن کامل برنامه**، مجوزهای نمایش‌داده‌شده در اولین ورود (یا از مسیر **تنظیمات ← ذخیره‌سازی و زمان‌بندی ← مجوزهای پس‌زمینه و زمان‌بندی**) را فعال کنید:
   * **اعلان‌ها (Notifications)**
   * **آلارم و یادآور دقیق**
   * **باتری بدون محدودیت (Unrestricted)**
   * **شروع خودکار پس‌زمینه (AutoStart)** در گوشی‌های شیائومی، سامسونگ، هواوی، اوپو و ویوو

### سازنده

توسعه‌یافته توسط **MohRez Si 27** — [GitHub](https://github.com/MohRezSi27/Persia-Downloader)

</div>
