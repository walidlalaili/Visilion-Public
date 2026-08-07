<p align="center">
  <img src="src/assets/Visilion Logo/visilion Logo.png" alt="Visilion" width="120" />
</p>

<h1 align="center">Visilion</h1>

<p align="center">
  <em>Optical Shop Management Software</em>
</p>

<p align="center">
  <a href="https://github.com/walidlalaili/Visilion/releases"><img alt="Release" src="https://img.shields.io/github/v/release/walidlalaili/Visilion?style=for-the-badge" /></a>
  <a href="https://github.com/walidlalaili/Visilion/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/walidlalaili/Visilion/total?style=for-the-badge" /></a>
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.67-blue?style=for-the-badge" />
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge" />
  <img alt="License" src="https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge" />
</p>

<p align="center">
  <b>English</b> · <a href="#readme">Français</a> · <a href="#readme">العربية</a>
</p>

---

**Visilion** is a premium, all-in-one management suite built for opticians and optical shop owners. It digitizes the entire optical workflow — from patient consultations, prescriptions, and billing to inventory, appointments, and financial analytics — inside a stunning, high-performance **Electron desktop application**.

---

## ✨ Features

- **📊 Dashboard & Analytics** — Real-time sales charts, revenue growth indicators, and cashflow cards.
- **🧾 Invoice & Receipt Management** — Generate beautiful invoices with **5 built-in templates** (Minimal, Elegant, Modern, Classic, Professional), native printing, PDF export, and print preview.
- **👤 Patient Records** — Detailed prescription histories with a **Smart Prescription Scanner** (Gemini AI extraction + OCR fallback).
- **📦 Inventory Tracking** — Stock management for frames, lenses, and accessories.
- **📅 Appointment Scheduling** — Calendar-based scheduling with bookings overview.
- **🔐 User Roles & Permissions** — Secure authentication with granular, role-based access control.
- **🎨 Customization & Branding** — Template, header, logo, watermark, accent color, and typography controls.
- **🌍 Multi-Language** — Full support for **English, French, and Arabic** with localized currencies and tax settings.
- **🛡️ Data Sovereignty** — Local **SQLite** storage keeps your data on your machine; SQL-native backup & restore.

---

## 🖥️ Tech Stack

| Layer           | Technology                                            |
|-----------------|-------------------------------------------------------|
| Framework       | Electron + React 18 + Vite                           |
| Styling         | Tailwind CSS (Glassmorphism)                         |
| Data            | SQLite (`sql.js`) via IPC                            |
| Charts          | Recharts                                             |
| PDF / Printing  | jsPDF + HTML/canvas-free native printing             |
| OCR             | Tesseract.js                                         |
| Packaging       | electron-builder (NSIS, DMG, AppImage)               |

---

## 🚀 Getting Started

### Prerequisites
- Node.js **18+** and npm

### Develop
```bash
npm install
npm run dev          # Vite dev server
npm run electron:dev # Electron + renderer in dev mode
```

### Build
```bash
npm run electron:build:win    # Windows installer (NSIS)
npm run electron:build:mac    # macOS (DMG)
npm run electron:build:linux  # Linux (AppImage)
```

### Tests
```bash
npm test
```

### Releases
```bash
npm run electron:release:win   # Build + publish to GitHub Releases
```

---

## 📚 Documentation

- [📖 User Manual](Documentation.md)
- [🧾 Invoice Templates](README_InvoiceBody.md)
- [📄 PDF Generation](README_PDF_Usage.md)
- [🔄 Changelog](CHANGELOG.md)

---

## 📄 License

Proprietary. All rights reserved. No part of this software may be copied, modified, or distributed without explicit written permission from the author.

---

<p align="center">
  Made with ❤️ for optical professionals
</p>
