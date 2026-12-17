# ShutterX

Static brand assets for **ShutterX**: logos, icons, social cover and short promo videos.
This repository holds media files only. There is no HTML/CSS/JS page in this archive.

## Contents

| Path | File |
| --- | --- |
| `assets/logo-horizontal.png` | Horizontal logo, 757×102 |
| `assets/logo-stacked.png` | Stacked logo, 480×206 |
| `assets/og-cover.png` | Social share cover, 1200×630 |
| `assets/favicon-32.png` | Favicon, 32×32 |
| `assets/favicon-192.png` | Favicon, 192×192 |
| `assets/apple-touch-icon-180.png` | Apple touch icon, 192×192 |
| `assets/video/solvex-identity.mp4` | Promo video, 30s (1080×1920) |
| `assets/video/solvex-identity-poster.jpg` | Poster for the video above |
| `assets/video/solvex-mobile.mp4` | Promo video, 28s (portrait) |
| `assets/video/solvex-mobile-poster.jpg` | Poster for the video above |
| `assets/video/kitchen-products.mp4` | Promo video, 57s (720×1280) |
| `assets/video/kitchen-products-poster.jpg` | Poster for the video above |

## Run it locally

There is nothing to build. To browse the files over HTTP:

```bash
git clone https://github.com/AMDEV-2000/shutterx-site.git
cd shutterx-site
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

To use the assets in your own page, reference them by relative path:

```html
<link rel="icon" href="assets/favicon-32.png">
<img src="assets/logo-horizontal.png" alt="ShutterX">
<video src="assets/video/solvex-identity.mp4" poster="assets/video/solvex-identity-poster.jpg" controls></video>
```

Each video has a matching poster image so it shows a frame before it plays.

---

# ShutterX (بالعربي)

أصول الهوية البصرية لمشروع **ShutterX**: الشعارات، الأيقونات، صورة المشاركة على السوشيال، وفيديوهات ترويجية قصيرة.
الريبو ده فيه ملفات ميديا بس، مفيش صفحات HTML أو CSS أو JS في الأرشيف.

## المحتويات

| المسار | الملف |
| --- | --- |
| `assets/logo-horizontal.png` | الشعار الأفقي، 757×102 |
| `assets/logo-stacked.png` | الشعار الرأسي، 480×206 |
| `assets/og-cover.png` | صورة المشاركة، 1200×630 |
| `assets/favicon-32.png` | أيقونة الموقع، 32×32 |
| `assets/favicon-192.png` | أيقونة الموقع، 192×192 |
| `assets/apple-touch-icon-180.png` | أيقونة آيفون، 192×192 |
| `assets/video/solvex-identity.mp4` | فيديو ترويجي، 30 ثانية |
| `assets/video/solvex-identity-poster.jpg` | صورة الغلاف للفيديو |
| `assets/video/solvex-mobile.mp4` | فيديو ترويجي، 28 ثانية |
| `assets/video/solvex-mobile-poster.jpg` | صورة الغلاف للفيديو |
| `assets/video/kitchen-products.mp4` | فيديو ترويجي، 57 ثانية |
| `assets/video/kitchen-products-poster.jpg` | صورة الغلاف للفيديو |

## إزاي تشغّله عندك

مفيش حاجة تتـ build. عشان تتصفح الملفات من خلال سيرفر محلي:

```bash
git clone https://github.com/AMDEV-2000/shutterx-site.git
cd shutterx-site
python3 -m http.server 8000
```

وبعدين افتح http://localhost:8000 في المتصفح.

عشان تستخدم الملفات في صفحتك، نادي عليها بالمسار النسبي:

```html
<link rel="icon" href="assets/favicon-32.png">
<img src="assets/logo-horizontal.png" alt="ShutterX">
<video src="assets/video/solvex-identity.mp4" poster="assets/video/solvex-identity-poster.jpg" controls></video>
```

كل فيديو معاه صورة poster بنفس الاسم، عشان تبان صورة قبل ما الفيديو يشتغل.
