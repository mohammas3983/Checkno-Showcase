<div dir="rtl">

<div align="center">
  <img src="images/checkno-logo-dark.png" alt="لوگوی چکنو" width="220" />
  <h1>چکنو (CheckSayadi) — نمایش عمومی پروژه</h1>
  <p><strong>پلتفرم وب و موبایل مدیریت، استعلام زنجیره انتقال و پردازش گروهی چک صیادی</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-blue" />
    <img src="https://img.shields.io/badge/Backend-Node.js%2022%20%2F%20Express%204-339933?logo=nodedotjs&logoColor=white" />
    <img src="https://img.shields.io/badge/Mobile-Expo%20%2F%20React%20Native-000020?logo=expo&logoColor=white" />
  </p>
  <p><strong>فارسی</strong> | <a href="README.md">English Version</a></p>
</div>

> **توجه:** این مخزن یک **معرفی عمومی (Showcase)** است و فقط شامل تصاویر پیش‌نمایش، هویت بصری، معماری و توضیحات فنی پروژه است. **سورس‌کد اصلی در مخزن خصوصی نگهداری می‌شود و عمداً در این مخزن قرار داده نشده است.**

---

## پیش‌نمایش تصاویر

| نمایش رابط کاربری فین‌تک | داشبورد مدیریت هوشمند چک |
| :---: | :---: |
| ![چکنو فین‌تک](images/checkno-fintech-ui-showcase.png) | ![داشبورد چکنو](images/checkno-dashboard-showcase.png) |

| آیکون اپلیکیشن | لوگوی شفاف |
| :---: | :---: |
| <img src="images/checkno-app-icon.png" width="140" /> | <img src="images/checkno-logo-transparent.png" width="220" /> |

---

## مسئله و راهکار

چکنو گردش کار عملیاتی چک‌های صیادی را از ورود داده تا استعلام و پیگیری نتیجه یکپارچه می‌کند:
- استعلام تکی و گروهی زنجیره انتقال چک
- ورود و اعتبارسنجی فایل‌های Excel، ادغام دسته‌ها و تولید خروجی Excel/PDF
- خواندن QR و بازبینی تصویر/OCR با تأیید انسانی
- مدیریت حساب، سهمیه/پلن تجاری، تاریخچه و اطلاع‌رسانی پیامکی (ملی‌پیامک)

---

## نکات برجسته فنی

- **بک‌اند ماژولار (`Node.js 22 / Express 4`):** شامل ۱۵ ماژول تخصصی در `lib/` برای احراز هویت، صف پردازش گروهی، تولید گزارش، امنیت آپلود، QR/Vision و پیکربندی دستیار هوش مصنوعی.
- **مقاوم‌سازی امنیتی:** محافظ مرکزی CSRF/Origin، جلوگیری از Prototype Pollution، هدرهای `Permissions-Policy` و `helmet`، محدودسازی نرخ درخواست و ارتقای وابستگی‌ها (`express 4.22.3`, `multer 2.5.0`, `sharp 0.35.6`).
- **اپ موبایل (`checkcloud-mobile v1.4.4`):** مبتنی بر Expo Router با صفحات استعلام، پردازش گروهی، اسکن QR، تاریخچه، مشتریان و پنل مدیریت، به همراه **۱۶ اسکریپت تست خودکار** و بیلدهای APK (`v1.3.4` تا `v1.4.2`).
- **استقرار:** پشتیبانی از Docker Compose، Nginx، Caddy و حالت اجرای مستقیم (`direct`).

---

## توسعه‌دهنده

**محمدصادق قاسمی** — دانشگاه صنعتی اصفهان | گیت‌هاب: [`@mohammas3983`](https://github.com/mohammas3983)

</div>
