# راهنمای کامل آپلود پروژه Ferrite Launcher در گیت‌هاب و ساخت APK

این راهنما به صورت قدم‌به‌قدم توضیح می‌دهد چطور سورس پروژه **Ferrite Launcher** را روی GitHub قرار بدهی و بدون نیاز به کامپیوتر یا Android Studio، فایل **APK** را با **GitHub Actions** بسازی و دانلود کنی.

---

## ۱. پیش‌نیازها
- یک حساب کاربری در [GitHub](https://github.com)
- مرورگر موبایل یا کامپیوتر (یا اپلیکیشن Git روی کامپیوتر)
- **نکته مهم درباره فایل‌های مخفی:** پوشه `.github/workflows/build-apk.yml` با نقطه (`.`) شروع می‌شود. در گوشی یا ویندوز ممکن است این پوشه مخفی باشد؛ هنگام آپلود مطمئن شو حتماً آپلود شده است.

---

## ۲. ساخت ریپوزیتوری (Repository) جدید در گیت‌هاب
1. وارد حساب GitHub شو و روی **New** (یا آیکون `+` → **New repository**) بزن.
2. یک نام مثل `ferrite-launcher` وارد کن.
3. نوع ریپوزیتوری را روی **Public** بگذار (برای استفاده رایگان و نامحدود از GitHub Actions؛ البته روی Private هم مقدار مشخصی دقیقه رایگان دارد).
4. گزینه‌های *Add a README* یا *.gitignore* را **تیک نزن** (چون این فایل‌ها داخل پروژه هستند).
5. روی **Create repository** بزن.

---

## ۳. آپلود فایل‌های پروژه

### روش A: آپلود با Git از کامپیوتر یا Termux (پیشنهادی — مطمئن‌ترین روش)
این روش پوشه مخفی `.github` را هم به‌صورت خودکار و بدون دردسر آپلود می‌کند.

در ترمینال، داخل پوشه `ferrite-launcher` برو و این دستورات را اجرا کن (به‌جای `USERNAME` نام کاربری گیت‌هاب خودت را بگذار):

```bash
cd ferrite-launcher
git init
git add .
git commit -m "Initial commit: Ferrite Launcher"
git branch -M main
git remote add origin https://github.com/USERNAME/ferrite-launcher.git
git push -u origin main
```

### روش B: آپلود مستقیم از داخل مرورگر (بدون ترمینال)
1. داخل صفحه ریپوزیتوری جدید، روی **uploading an existing file** بزن.
2. همه فایل‌ها و پوشه‌های **داخل** `ferrite-launcher` را انتخاب و آپلود کن (مراقب باش خود پوشه بیرونی `ferrite-launcher` یک لایه اضافه درست نکند؛ یعنی فایل `build.gradle.kts` و پوشه `app/` باید مستقیم در ریشه ریپوزیتوری باشند).
3. **چک کردن پوشه `.github`:** اگر بعد از آپلود، پوشه `.github` را در ریشه ریپوزیتوری ندیدی:
   - روی **Add file → Create new file** بزن.
   - در کادر نام فایل دقیقاً این را تایپ کن:
     ```text
     .github/workflows/build-apk.yml
     ```
   - محتوای فایل `.github/workflows/build-apk.yml` را از داخل آرشیو کپی و پیست کن.
   - روی **Commit changes** بزن (روی شاخه `main`).

> **ساختار درست ریشه ریپوزیتوری باید این‌طوری باشد:**
> ```text
> .github/workflows/build-apk.yml
> .gitignore
> GITHUB_GUIDE_FA.md
> README.md
> build.gradle.kts
> gradle.properties
> gradle/libs.versions.toml
> settings.gradle.kts
> app/...
> ```

---

## ۴. ساخت خودکار APK با GitHub Actions
1. بعد از Push/Upload روی شاخه `main`، وارد تب **Actions** در بالای صفحه ریپوزیتوری شو.
2. باید یک اجرا با نام **Build Ferrite Launcher APK** ببینی (رنگ زرد یعنی در حال اجرا، سبز یعنی موفق، قرمز یعنی خطا).
3. معمولاً بیلد اول حدود **۳ تا ۷ دقیقه** طول می‌کشد.
4. اگر خواستی دستی هم اجرا کنی: در تب **Actions** روی **Build Ferrite Launcher APK** بزن → **Run workflow** → **Run workflow**.

---

## ۵. دانلود و نصب APK
1. بعد از اینکه تیک سبز شد، روی اسم اجرای موفق کلیک کن.
2. صفحه را به پایین اسکرول کن تا به بخش **Artifacts** برسی.
3. روی **`ferrite-launcher-debug-apk`** بزن تا دانلود شود.
4. فایل دانلودشده یک فایل ZIP است؛ آن را استخراج (Extract) کن تا **`app-debug.apk`** بیرون بیاید.
5. روی `app-debug.apk` بزن و نصب کن (در صورت نیاز اجازه *Install unknown apps* را بده).

---

## ۶. بررسی سریع مشکلات احتمالی در بیلد

- **خطای `Actions tab is empty` یا شروع نشدن بیلد:**
  مطمئن شو فایل `.github/workflows/build-apk.yml` دقیقاً در همین مسیر و روی شاخه `main` (یا `master`) است.
- **خطای قرمز در مرحله `Build Debug APK`:**
  روی مرحله قرمز کلیک کن تا لاگ خطا باز شود. آخر لاگ را کپی کن و برایم بفرست تا دقیقاً خطا را برطرف کنم و فایل اصلاح‌شده را جایگزین کنی.
- **خطای امضا هنگام نصب نسخه جدید روی نسخه قبلی:**
  چون از `debug APK` ساخته شده توسط سرورهای گیت‌هاب استفاده می‌شود، اگر در آینده کلید امضا تغییر کرد کافیست نسخه قبلی را حذف و نسخه جدید را نصب کنی.

---

## ۷. نحوه استفاده از لانچر بعد از نصب
1. در تب **Home** پروفایل پیش‌فرض `Horizon Rust (Primary)` یا `Java Edition (Classic)` را انتخاب کن.
2. در تب **Versions** روی **Fetch** بزن تا لیست رسمی نسخه‌های Minecraft از سرورهای Mojang بارگذاری شود؛ سپس می‌توانی **JAR + Index** یا **Full Assets** را با بررسی خودکار هش `SHA-1` دانلود کنی.
3. در تب **`.hmod`** می‌توانی مادهای `.hmod` را از حافظه گوشی (SAF) یا لینک `https://` وارد کنی؛ فایل `horizon-mod.toml` و هش `SHA-256` به‌صورت خودکار خوانده می‌شود.
4. در تب **Engines** وضعیت شناسایی موتورها (مثل `com.starling.client` یا `dev.horizon.android` یا کتابخانه `.so` محلی در `runtimes/horizon`) نمایش داده می‌شود.
5. در تب **Settings** می‌توانی نام بازیکن، Override پکیج همراه، یا مسیر کتابخانه Native دلخواه را تنظیم کنی.

---

## ۸. نکته مهم درباره ادغام کامل ماینکرفت راست (Native JNI)
نسخه فعلی لانچر کامل، واقعی و بدون فایل‌های کپی‌رایت‌دار ماینکرفت است و اجرا را از طریق **Companion App Intent** (مثل Starling/Horizon Android یا PojavLauncher/Zalith) مدیریت می‌کند و محل قرارگیری کتابخانه‌های `.so` را هم آماده دارد.
اگر بخواهی خود هسته **Rust** (`horizon-rust/horizon`) را مستقیم داخل همین APK کامپایل و جاسازی کنی، در مرحله بعد باید:
1. کتابخانه‌های `.so` را با `cargo-ndk` برای `arm64-v8a` (و در صورت نیاز `x86_64`) بیلد بگیری.
2. آن‌ها را در `app/src/main/jniLibs/<abi>/` قرار بدهی.
3. یک `NativeActivity` / `SurfaceView` برای اتصال JNI اضافه کنی.
