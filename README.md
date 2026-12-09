<div align="center">
  <img src="Preview.jpg" alt="PGClock Pro Preview" width="900">
</div>

<h1 align="center">PGClock Pro</h1>

<p align="center">
  نسخهٔ حرفه‌ای — قالب اشتراک با برند، زیرعنوان و لوگوی سفارشی
</p>

<p align="center">
  <a href="#نصب-خودکار">نصب خودکار</a> ·
  <a href="#نصب-دستی">نصب دستی</a> ·
  <a href="#سفارشی‌سازی-برند">سفارشی‌سازی برند</a> ·
  <a href="#تنظیمات-پنل">تنظیمات پنل</a> ·
  <a href="#نسخه‌های-دیگر">نسخه‌های دیگر</a>
</p>

---

## ویژگی‌ها

- همهٔ امکانات نسخهٔ استاندارد
- نام برند، زیرعنوان و لوگوی سفارشی
- اعمال خودکار برندینگ با اسکریپت نصب
- رابط شیشه‌ای برای موبایل، تبلت و دسکتاپ
- یک فایل HTML — بدون Node.js و build

---

## نصب خودکار

روی سرور **Ubuntu** با Pasarguard نصب‌شده:

```bash
curl -fsSL https://raw.githubusercontent.com/Mrclocks/PGClockPRO/main/install.sh -o /tmp/pgclock-install.sh && sudo bash /tmp/pgclock-install.sh
```

یا:

```bash
wget -qO /tmp/pgclock-install.sh https://raw.githubusercontent.com/Mrclocks/PGClockPRO/main/install.sh && sudo bash /tmp/pgclock-install.sh
```


در منو گزینه **۴) PGClock Pro** را انتخاب کنید. سپس از شما پرسیده می‌شود:

- **نام برند**
- **زیرعنوان / توضیح کوتاه** (برای FA و EN)
- **آدرس لوگو** (`https://` — قبل از نصب اعتبارسنجی می‌شود)

### اسکریپت چه کار می‌کند؟

1. منوی انتخاب نسخه (`Lite` / `PGClock` / `Plus` / `Pro`) و محل نصب (سرور پنل یا هاست)
2. برای Pro: دریافت اطلاعات برند و patch خودکار روی `index.html`
3. ذخیره در:

```text
/var/lib/pasarguard/templates/subscription/index.html
```

4. به‌روزرسانی `/opt/pasarguard/.env`:

```env
CUSTOM_TEMPLATES_DIRECTORY="/var/lib/pasarguard/templates/"
SUBSCRIPTION_PAGE_TEMPLATE="subscription/index.html"
```

5. اجرای `pasarguard restart`

**قرارداد قالب (این کلیدها را ثابت نگه دارید):**

```javascript
var DEFAULT_BRAND = {
  name: "...",
  subtitle: { fa: "...", en: "..." },
  logoUrl: "..."
};
```

شناسه‌های HTML اختیاری: `brand-title`، `brand-subtitle`، `brand-img`

> **پیش‌نیازها:** `curl` یا `wget` — و `python3` برای Pro و ساخت پکیج هاست
>
> قالب قبلی قبل از جایگزینی در `index.html.bak` ذخیره می‌شود.

---

## نصب دستی

### ۱. دانلود قالب

```bash
sudo mkdir -p /var/lib/pasarguard/templates/subscription/
sudo wget -N -O /var/lib/pasarguard/templates/subscription/index.html \
  https://raw.githubusercontent.com/Mrclocks/PGClockPRO/main/index.html
```

### ۲. ویرایش برند (اختیاری)

فایل را باز کنید و بلوک `DEFAULT_BRAND` را ویرایش کنید:

```javascript
var DEFAULT_BRAND = {
  name: "نام برند شما",
  subtitle: {
    fa: "پنل اشتراک",
    en: "Subscription panel"
  },
  logoUrl: "https://example.com/logo.png"
};
```

### ۳. تنظیم Pasarguard

```bash
sudo nano /opt/pasarguard/.env
```

اضافه یا به‌روز کنید:

```env
CUSTOM_TEMPLATES_DIRECTORY="/var/lib/pasarguard/templates/"
SUBSCRIPTION_PAGE_TEMPLATE="subscription/index.html"
```

### ۴. راه‌اندازی مجدد

```bash
sudo pasarguard restart
```

> برای اعمال خودکار برندینگ، از **اسکریپت نصب** استفاده کنید.

---

## سفارشی‌سازی برند

### در کد (`index.html`)

```javascript
var DEFAULT_BRAND = {
  name: "MrClock Template",
  subtitle: {
    fa: "پنل اشتراک",
    en: "Subscription panel"
  },
  logoUrl: ""
};
```

### Inject قبل از لود صفحه

```html
<script>
  window.MRCLOCK_BRAND = {
    name: "نام برند شما",
    subtitle: { fa: "زیرعنوان", en: "Your tagline" },
    logoUrl: "https://example.com/logo.png"
  };
</script>
```

---

## نصب روی هاست

این قالب روی هاست اشتراکی (cPanel / DirectAdmin و ...) هم قابل نصب است. هاست صفحهٔ اشتراک را نمایش می‌دهد و بقیهٔ درخواست‌ها (اطلاعات کاربر، کانفیگ‌ها، اپلیکیشن‌ها، نمودار مصرف و لینک اشتراک برای اپ‌ها) را به پنل می‌فرستد.

**پیش‌نیاز هاست:** PHP 7 یا بالاتر با افزونهٔ cURL و وب‌سرور Apache یا LiteSpeed (پشتیبانی از `.htaccess`).

### روش ۱ — با اسکریپت

اسکریپت نصب خودکار را اجرا کنید، نسخه را انتخاب کنید و در مرحلهٔ «محل نصب» گزینهٔ **۲) Shared hosting** را بزنید. آدرس پنل پرسیده می‌شود و یک فایل zip آماده در پوشهٔ home ساخته می‌شود؛ آن را در هاست آپلود و Extract کنید.

### روش ۲ — دستی

1. سه فایل پوشهٔ [`Host Version`](Host%20Version) را دانلود کنید: `index.html`، `index.php` و `.htaccess`
2. در `index.php` آدرس پنل را وارد کنید:

```php
const BASE_URL = 'https://panel.domain.com:8443';
```

3. فایل‌ها را در ریشهٔ یک دامنه یا ساب‌دامنه (مثلاً `public_html` مربوط به `sub.domain.com`) آپلود کنید. (`.htaccess` فایل مخفی است؛ مطمئن شوید آپلود شده.)
4. آدرس `https://sub.domain.com/sub/<token>` را باز کنید.

> برای Pro: اگر از اسکریپت استفاده کنید برند روی پکیج هاست هم اعمال می‌شود؛ در نصب دستی، برند را در `index.html` پوشهٔ `Host Version` ویرایش کنید.

> **نکته‌ها:**
> - لینک‌های «افزودن اشتراک» در بخش اپلیکیشن‌ها خودکار به آدرس هاست تبدیل می‌شوند. اگر می‌خواهید لینک اشتراکی که پنل به کاربر می‌دهد هم آدرس هاست باشد، پیشوند آدرس اشتراک را در تنظیمات پنل روی آدرس هاست بگذارید.
> - IP کاربر و هدرهای دستگاه (HWID) به پنل منتقل می‌شوند.
> - اگر پنل گواهی SSL معتبر دارد، در `index.php` مقدار `VERIFY_SSL` را `true` کنید.

برای وب‌سرور nginx به‌جای `.htaccess`:

```nginx
location / {
    rewrite ^ /index.php last;
}
location = /index.php {
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root/index.php;
    fastcgi_pass unix:/run/php/php-fpm.sock;
}
```

---

## تنظیمات پنل

1. پنل Pasarguard → **Settings → Subscription**
2. ویرایش **announcement** و **announcement link**
3. افزودن/ویرایش اپ‌ها در بخش apps

---


## نسخه‌های دیگر

- [PGClock Lite](https://github.com/Mrclocks/PGClockLite) — سبک‌تر و سریع‌تر
- [PGClock](https://github.com/Mrclocks/PGClock) — نسخهٔ استاندارد
