<div align="center">
  <img src="images/checkno-logo-dark.png" alt="Checkno Logo" width="220" />
  <h1>Checkno (CheckSayadi) — Public Showcase</h1>
  <p><strong>Iranian Sayadi Cheque Operations, Batch Processing, QR/OCR & Mobile Platform</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-blue" />
    <img src="https://img.shields.io/badge/Backend-Node.js%2022%20%2F%20Express%204-339933?logo=nodedotjs&logoColor=white" />
    <img src="https://img.shields.io/badge/Mobile-Expo%20%2F%20React%20Native-000020?logo=expo&logoColor=white" />
    <img src="https://img.shields.io/badge/Web%20Version-7.6.3%20%2F%207.7.0-2EA44F" />
    <img src="https://img.shields.io/badge/Mobile%20Version-1.4.4-orange" />
  </p>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی</a></p>
</div>

> **Notice:** This repository is a **public showcase** containing only UI previews, branding assets, architecture overview, and technical documentation. **The production source code is kept in a private repository (`mohammas3983/Checkno`) and is intentionally NOT included here.**

---

## Visual Showcase

| Fintech UI Showcase | Smart Cheque Management Dashboard |
| :---: | :---: |
| ![Checkno Fintech UI](images/checkno-fintech-ui-showcase.png) | ![Checkno Dashboard](images/checkno-dashboard-showcase.png) |

| App Icon | Transparent Brand Mark |
| :---: | :---: |
| <img src="images/checkno-app-icon.png" width="140" /> | <img src="images/checkno-logo-transparent.png" width="220" /> |

---

## What Checkno Solves

Checkno streamlines operational workflows for Iranian **Sayadi cheques**—replacing scattered spreadsheets and manual verification with a unified web & mobile workspace for:
- Single and bulk transfer-chain inquiries
- Excel ingestion, validation, merging, and automated PDF/Excel reporting
- QR decoding and human-in-the-loop OCR / vision review sessions
- Commercial quotas, customer records, history tracking, and SMS notifications (MeliPayamak)
- User-scoped AI assistant configuration hooks

---

## Architecture Overview

```mermaid
flowchart LR
    WEB["Web Dashboard (RTL Persian)"] --> API["Node.js 22 / Express 4<br/>(15 Modular lib/ Services)"]
    MOB["Expo / React Native App<br/>(checkcloud-mobile v1.4.4)"] --> API
    API --> QUEUE["Batch Queue<br/>Excel / PDF / Merge"]
    API --> OCR["QR & Vision Review<br/>(qr-scanner / Sharp)"]
    API --> AUTH["Auth, Quotas & Security<br/>(CSRF/Origin, Helmet, bcryptjs)"]
    API --> SMS["MeliPayamak SMS"]
```

---

## Engineering Highlights

- **Modular Backend:** `server.js` + 15 domain libraries covering auth, credits/quotas, batch queuing, Excel/PDF reports, cheque merging, QR parsing, vision review, upload security, AI registry, and Persian RTL magazine cover generation.
- **Security Hardening:** Central CSRF/Origin guard, prototype-pollution stripping, `Permissions-Policy`, `helmet`, rate limiting, `bcryptjs`, and dependency upgrades (`express 4.22.3`, `multer 2.5.0`, `sharp 0.35.6`).
- **Mobile Companion (`v1.4.4`):** Full Expo Router app with inquiry, batch, history, QR scan, vision review, archive, customer management, and admin screens — backed by **16 automated test scripts** and compiled Android APKs (`v1.3.4`–`v1.4.2`).
- **Deployment Flexibility:** Docker Compose, Nginx, Caddy, and direct-upstream mode (plus legacy ArvanCloud edge worker scripts).

---

## Author

**MohammadSadegh Ghasemi** — Isfahan University of Technology (IUT)  
GitHub: [`@mohammas3983`](https://github.com/mohammas3983)
