<div align="center">

# Persia Downloader

**Fast, lightweight, and reliable multi-segment download manager for Android**  
**مدیریت دانلود سریع، سبک و هوشمند برای اندروید**

[![Latest Release](https://img.shields.io/github/v/release/mohrezsi27-apps/persia_downloader?style=for-the-badge&color=0EA5E9&label=Release)](https://github.com/mohrezsi27-apps/persia_downloader/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/mohrezsi27-apps/persia_downloader/total?style=for-the-badge&color=10B981&label=Downloads)](https://github.com/mohrezsi27-apps/persia_downloader/releases)
[![APK Size](https://img.shields.io/badge/APK%20Size-~3.6%20MB-F59E0B?style=for-the-badge)](https://github.com/mohrezsi27-apps/persia_downloader/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%E2%80%9336)-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/mohrezsi27-apps/persia_downloader/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#tech-stack)

[🇺🇸 English](#english) • [پارسی](#persian) • [Download APK](https://github.com/mohrezsi27-apps/persia_downloader/releases/latest) • [Report Issue](https://github.com/mohrezsi27-apps/persia_downloader/issues)

</div>

---

<a id="english"></a>

## 🇺🇸 English

**Persia Downloader** is a compact (~3.6 MB), offline-first Android download manager built with Kotlin and Jetpack Compose. It combines a high-speed multi-segment engine, HLS stream merging, dual-layer background scheduling that works even when the app is completely closed, a visual multi-slide picker, a draggable floating Share panel, and an offline video-to-audio extractor—with zero ads, trackers, or account requirements.

### Core Capabilities

| Feature | Details |
| :--- | :--- |
| **Multi-Segment Engine** | Splits files into up to **8 parallel segments** (up to **3 concurrent downloads**) with pause, resume, redownload, and automatic network recovery. |
| **Real Qualities & HLS** | Fetches real server resolutions (**480p to 4K**) and automatically downloads and merges `.m3u8` HLS streams. |
| **Visual Slide Picker** | Previews thumbnails for multi-slide posts so you can download single, selected, or all slides at once. |
| **Background Scheduling** | Dual-layer scheduling (`AlarmManager.setAlarmClock` + `JobScheduler`) for per-item start/end times or a daily window—even while the app is closed—with network-loss alerts and auto-resume. |
| **Floating Share Panel** | Share any URL from your browser or apps to inspect size, format, quality, and previews in a draggable floating card, or send items to the waiting queue. |
| **Live Notification Controls** | Displays file name, percentage, speed, and direct **Start**, **Pause**, **Cancel**, and **Exit** actions right from the notification shade. |
| **Visual File Manager** | Auto-sorts files under `Downloads/PersiaDownloader` (`video`, `audio`, `image`, `document`, `archive`, `apk`, `other`) with media thumbnails, metadata (resolution, duration, bitrate), search, rename, batch share, and batch delete. |
| **Audio Extraction** | Extracts audio from downloaded videos into **M4A** (128–320 kbps) or lossless **WAV** in Stereo or Mono, with instant cancellation. |
| **Verified In-App Updates** | Checks official GitHub releases and verifies downloaded APKs using **SHA-256** before installation. |
| **Personalization** | Persian, English, and System language support; Day, Night, and System themes; adjustable text scaling. |

### Supported Sources

Direct download links, web pages, HLS (`.m3u8`) streams, **Aparat**, **TikTok**, **X (Twitter)**, **Reddit**, **Telegram**, **Pinterest**, **Facebook**, **SoundCloud**, and **Vimeo**.  
> *Instagram and YouTube links are intentionally not supported.*

### Installation & Background Setup

1. Download the latest APK from the [Releases page](https://github.com/mohrezsi27-apps/persia_downloader/releases/latest).
2. Install on Android **8.0 (API 26)** or newer.
3. To ensure **scheduled downloads run reliably while the app is closed**, grant the guided permissions on first launch (or later via **Settings → Storage & Schedule → Background & Schedule Permissions**):
   * **Notifications** — live progress bar and scheduled network-issue alerts
   * **Exact Alarms & Reminders** — wakes the scheduler at exact start/end times
   * **Unrestricted Battery Usage** — prevents system battery savers from stopping active downloads
   * **Background AutoStart** — required on Xiaomi (MIUI/HyperOS), Samsung, Huawei, Oppo, and Vivo devices

### Tech Stack

* **Language & UI:** Kotlin, Jetpack Compose (Material 3)
* **Database & Async:** Room (KSP), Kotlin Coroutines, StateFlow
* **Networking & Parsing:** OkHttp, Kotlinx Serialization
* **Media Processing:** Android `MediaExtractor`, `MediaCodec`, `MediaMuxer`
* **Background Services:** Foreground Service (`dataSync`), `AlarmManager`, `JobScheduler`
* **Optimization:** R8 Minification & Resource Shrinking (~3.6 MB release APK)

---

<a id="persian"></a>
<div dir="rtl">

<h2><img src="assets/flag-lion-and-sun.png" alt="پرچم شیر و خورشید" width="26" /> پارسی</h2>

**Persia Downloader** یک مدیریت دانلود کم‌حجم (حدود ۳٫۶ مگابایت)، سریع و مستقل برای اندروید است که با Kotlin و Jetpack Compose توسعه داده شده است. این برنامه دانلود چندتکه‌ای پرسرعت، ادغام استریم‌های HLS، زمان‌بندی دولایه در حالت کاملاً بسته، انتخاب تصویری اسلایدها، پنل شناور اشتراک‌گذاری و استخراج آفلاین صدا از ویدیو را بدون تبلیغات، ردیاب یا نیاز به حساب کاربری در اختیار شما می‌گذارد.

### امکانات کلیدی

| قابلیت | توضیحات |
| :--- | :--- |
| **موتور دانلود چندتکه‌ای** | دریافت هم‌زمان تا **۸ قطعه** (و تا **۳ دانلود هم‌زمان**) با پشتیبانی از توقف، ادامه، دانلود مجدد و بازیابی خودکار هنگام قطع و وصل اینترنت. |
| **کیفیت واقعی و استریم HLS** | واکشی رزولوشن‌های واقعی سرور (**480p تا 4K**) و دانلود و ادغام خودکار استریم‌های `m3u8`. |
| **انتخابگر تصویری اسلایدها** | نمایش پیش‌نمایش تصویر هر اسلاید در پست‌های چنداسلایدی با امکان انتخاب و دانلود تکی، دلخواه یا دسته‌جمعی. |
| **زمان‌بندی در حالت بسته** | زمان‌بندی دولایه (`AlarmClock` + پشتیبان `JobScheduler`) برای تعیین ساعت شروع/پایان هر فایل یا بازه روزانه، همراه با هشدار قطع اینترنت و ادامه خودکار پس از اتصال. |
| **پنل شناور اشتراک‌گذاری** | اشتراک‌گذاری لینک از مرورگر یا سایر برنامه‌ها برای مشاهده حجم، نوع، کیفیت و پیش‌نمایش در پنجره شناور قابل جابه‌جایی یا ارسال به صف انتظار. |
| **کنترل کامل در اعلان‌ها** | نمایش نام فایل، درصد پیشرفت، سرعت دریافت و دکمه‌های مستقیم **شروع**، **توقف**، **لغو** و **خروج** در نوار اعلان. |
| **مدیریت بصری فایل‌ها** | تفکیک خودکار در مسیر `Downloads/PersiaDownloader` (`video`، `audio`، `image`، `document`، `archive`، `apk`، `other`) همراه با پیش‌نمایش، اطلاعات دقیق (رزولوشن، مدت، بیت‌ریت)، جستجو، تغییر نام، ارسال و حذف دسته‌جمعی. |
| **استخراج صدا از ویدیو** | استخراج صدای ویدیوهای دانلودشده به فرمت **M4A** (۱۲۸ تا ۳۲۰ kbps) یا **WAV** بدون افت در حالت استریو/مونو با امکان لغو فوری. |
| **بروزرسانی امن داخلی** | بررسی مستقیم انتشارهای رسمی گیت‌هاب و راستی‌آزمایی سلامت فایل APK با هش **SHA-256** پیش از نصب. |
| **شخصی‌سازی کامل** | پشتیبانی از زبان پارسی، انگلیسی و پیش‌فرض سیستم؛ پوسته روز، شب و سیستم؛ و تنظیم اندازه متن. |

### منابع پشتیبانی‌شده

لینک‌های مستقیم فایل، صفحات وب، استریم‌های HLS (`.m3u8`)، **آپارات**، **تیک‌تاک**، **ایکس (توییتر)**، **ردیت**، **تلگرام**، **پینترست**، **فیس‌بوک**، **ساندکلاد** و **ویمیو**.  
> *لینک‌های اینستاگرام و یوتیوب پشتیبانی نمی‌شوند.*

### نصب و راه‌اندازی

1. آخرین نسخه APK را از بخش [انتشارها (Releases)](https://github.com/mohrezsi27-apps/persia_downloader/releases/latest) دریافت و نصب کنید (نیازمند اندروید **۸.۰** به بالا).
2. برای اجرای مطمئن **دانلودهای زمان‌بندی‌شده در حالت کاملاً بسته**، مجوزهای نمایش‌داده‌شده در اولین ورود (یا از مسیر **تنظیمات ← ذخیره‌سازی و زمان‌بندی ← مجوزهای پس‌زمینه و زمان‌بندی**) را فعال کنید:
   * **اعلان‌ها (Notifications)** — نمایش نوار پیشرفت زنده و هشدار اختلال اینترنت
   * **آلارم و یادآور دقیق** — بیدار کردن برنامه دقیقاً سر ساعت شروع و پایان
   * **باتری بدون محدودیت (Unrestricted)** — جلوگیری از توقف دانلود توسط بهینه‌ساز باتری گوشی
   * **شروع خودکار پس‌زمینه (AutoStart)** — ضروری در گوشی‌های شیائومی، سامسونگ، هواوی، اوپو و ویوو

### گزارش مشکل و توسعه

* **سازنده:** MohRez Si 27
* **مخزن پروژه:** [github.com/mohrezsi27-apps/persia_downloader](https://github.com/mohrezsi27-apps/persia_downloader)
* **گزارش خطا و پیشنهادها:** [بخش Issues](https://github.com/mohrezsi27-apps/persia_downloader/issues)

</div>
