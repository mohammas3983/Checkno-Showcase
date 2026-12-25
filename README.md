<div align="center">
  <img src="docs/banner.svg" alt="Checkno (CheckSayadi) — Iranian Sayadi Cheque Operations Platform" width="100%" />
  <br/><br/>
  <a href="#privacy--source-code-notice"><img alt="Access" src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-0ea5e9?style=for-the-badge" /></a>
  <a href="#complete-visual-gallery"><img alt="Assets" src="https://img.shields.io/badge/Visual%20Assets-7-34d399?style=for-the-badge" /></a>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
</div>

---

## Privacy & Source Code Notice

> This repository is a **public visual showcase** containing **zero source code**, **zero secrets**, and **zero customer/user PII**. Production source code is maintained privately.

---

## Executive Overview

Operational web and mobile platform for Iranian Sayadi cheques covering single & batch transfer-chain inquiries, Excel ingestion/export, QR/OCR review workflows, commercial quotas, customer history, and automated PDF reporting. Private/canonical source: `Checkno` (`v7.6.3` / `v7.7.0` web, `v1.4.4` mobile).

## Verified Technology Stack

`Node.js 22 • Express 4.22 • JavaScript • TypeScript • Expo / React Native (v1.4.4) • ExcelJS • Sharp • JSZip • Helmet • bcryptjs • Docker Compose • Nginx • Caddy • MeliPayamak SMS`

---

## Engineering Highlights & Capabilities

### Modular Express Backend

`server.js` (2,430 lines) + 15 domain libraries under `lib/` covering auth, credits/quotas, batch queue, Excel/PDF reports, cheque merging, QR parsing, vision review, upload security, AI registry, and SMS.

### Security Hardening

Central CSRF/Origin guard, prototype-pollution stripping, `Permissions-Policy`, `helmet`, rate limiting, `bcryptjs`, and dependency upgrades (`express 4.22.3`, `multer 2.5.0`, `sharp 0.35.6`) cutting npm audit findings from 10 to 3.

### Mobile Companion (`v1.4.4`)

Expo Router app with inquiry, batch, history, scan, vision, archive, customers, admin controls, AI, and support screens backed by **16 automated test scripts** and compiled Android APKs (`v1.3.4`–`v1.4.2`).

### Editorial Magazine Generator

Automated RTL Persian editorial CSS & 1200×720 Vazirmatn cover/article bundle generator.

### Flexible Deployment

Docker Compose, Nginx, Caddy, direct-upstream mode, plus legacy ArvanCloud edge worker history (`v7.3`–`v7.6.2`).

---

## Complete Visual Gallery

### 1. `Checkno App Icon`
- **File:** `images/checkno-app-icon.png` | **Size:** `298.1 KB` | **SHA-256:** `d2762d5f`

![checkno-app-icon](images/checkno-app-icon.png)

### 2. `Checkno Dashboard Showcase`
- **File:** `images/checkno-dashboard-showcase.png` | **Size:** `1827.5 KB` | **SHA-256:** `4b1b6206`

![checkno-dashboard-showcase](images/checkno-dashboard-showcase.png)

### 3. `Checkno Fintech Ui Showcase`
- **File:** `images/checkno-fintech-ui-showcase.png` | **Size:** `1673.0 KB` | **SHA-256:** `19aca867`

![checkno-fintech-ui-showcase](images/checkno-fintech-ui-showcase.png)

### 4. `Checkno Logo Dark`
- **File:** `images/checkno-logo-dark.png` | **Size:** `94.3 KB` | **SHA-256:** `b14df323`

![checkno-logo-dark](images/checkno-logo-dark.png)

### 5. `Checkno Logo Light`
- **File:** `images/checkno-logo-light.png` | **Size:** `94.3 KB` | **SHA-256:** `b14df323`

![checkno-logo-light](images/checkno-logo-light.png)

### 6. `Checkno Logo Transparent`
- **File:** `images/checkno-logo-transparent.png` | **Size:** `427.4 KB` | **SHA-256:** `df830f6d`

![checkno-logo-transparent](images/checkno-logo-transparent.png)

### 7. `Checkno Mark`
- **File:** `images/checkno-mark.svg` | **Size:** `21.7 KB` | **SHA-256:** `2a9ff2e0`

![checkno-mark](images/checkno-mark.svg)

---

## Asset Manifest (with SHA-256)

| # | File | Format | Size | SHA-256 (8) |
| :---: | --- | :---: | :---: | :---: |
| 1 | `images/checkno-app-icon.png` | `.png` | `298.1 KB` | `d2762d5f` |
| 2 | `images/checkno-dashboard-showcase.png` | `.png` | `1827.5 KB` | `4b1b6206` |
| 3 | `images/checkno-fintech-ui-showcase.png` | `.png` | `1673.0 KB` | `19aca867` |
| 4 | `images/checkno-logo-dark.png` | `.png` | `94.3 KB` | `b14df323` |
| 5 | `images/checkno-logo-light.png` | `.png` | `94.3 KB` | `b14df323` |
| 6 | `images/checkno-logo-transparent.png` | `.png` | `427.4 KB` | `df830f6d` |
| 7 | `images/checkno-mark.svg` | `.svg` | `21.7 KB` | `2a9ff2e0` |

---

<div align="center"><strong>MohammadSadegh Ghasemi</strong> — Isfahan University of Technology (IUT) • GitHub: <a href="https://github.com/mohammas3983">@mohammas3983</a></div>