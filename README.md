# 🌟 HTML Developer Portfolio

A personal developer portfolio for **Iqbolshoh Ilhomjonov**, built as two single-page designs: a classic **Standard Edition** (`index.html`) and a minimal **v2 Edition** (`v2.html`). 💼 Each page walks a visitor through the hero, about, tech stack, projects and contact sections.

Plain **HTML + Tailwind CSS (CDN) + a few lines of JavaScript**. No build step, no dependencies to install. ⚡

<p align="left">
  <img src="https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/JavaScript-%23F7DF1C.svg?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Font_Awesome-%23528DD7.svg?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="MIT License">
</p>

## 📚 Table of Contents

- [✨ Features](#-features)
- [📸 Screenshots](#-screenshots)
- [🧭 The Two Editions](#-the-two-editions)
- [🚀 Getting Started](#-getting-started)
- [🗂 Structure](#-structure)
- [🛠 Tech Stack](#-tech-stack)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📬 Connect with Me](#-connect-with-me)

## ✨ Features

- 🧑‍💻 **Hero section** with name, role, call-to-action buttons and a profile photo card.
- 🙋 **About section**: a short bio with experience and project counters.
- 🧰 **Tech stack grid** with [Devicon](https://devicon.dev) logos.
- 💼 **Real project cards** (ALGOR, Templates.uz, Café Freddo) with tech tags and links to the live sites.
- 🛎 **Services section** (Standard Edition): what the developer offers.
- ✉️ **Contact form** that checks the name, email and message, then opens your email app with the message ready to send (no backend needed).
- 🌗 **Dark / light theme toggle**. The v2 Edition follows the system theme on first visit and remembers your choice in `localStorage`.
- 📱 **Responsive layout** with a hamburger menu on small screens; it closes when you pick a section.
- 🧊 **Glassy sticky navbar** (backdrop blur); in v2 it gains a border and shadow once you scroll.
- 🎞 **Subtle animations** in v2: fade-in hero, floating role badge, pulsing status dot.
- 📅 **Auto-updated copyright year** in the footer.

## 📸 Screenshots

### 📌 Standard Edition (`index.html`)

| Dark theme (default), top | Dark theme, bottom |
| :---: | :---: |
| ![Standard Edition, dark, top](./screenshots/index-desktop-dark-1.webp) | ![Standard Edition, dark, bottom](./screenshots/index-desktop-dark-2.webp) |

| Light theme |
| :---: |
| ![Standard Edition, light](./screenshots/index-desktop-light-1.webp) |

### 🚀 v2 Edition (`v2.html`)

| Light theme, top | Light theme, bottom |
| :---: | :---: |
| ![v2 Edition, light, top](./screenshots/v2-desktop-light-1.webp) | ![v2 Edition, light, bottom](./screenshots/v2-desktop-light-2.webp) |

| Dark theme |
| :---: |
| ![v2 Edition, dark](./screenshots/v2-desktop-dark-1.webp) |

### ✉️ Contact form

| Standard: missing fields | Standard: message ready |
| :---: | :---: |
| ![Standard contact form error](./screenshots/index-contact-error.webp) | ![Standard contact form sent](./screenshots/index-contact-sent.webp) |

| v2: invalid email | v2: message ready |
| :---: | :---: |
| ![v2 contact form error](./screenshots/v2-contact-error.webp) | ![v2 contact form sent](./screenshots/v2-contact-sent.webp) |

### 📱 Mobile (390 px)

| Standard, dark | Standard, menu open | v2, light | v2, menu open |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/index-mobile-dark-1.webp" alt="Standard Edition on mobile" width="200"> | <img src="./screenshots/index-mobile-menu.webp" alt="Standard Edition mobile menu" width="200"> | <img src="./screenshots/v2-mobile-light-1.webp" alt="v2 Edition on mobile" width="200"> | <img src="./screenshots/v2-mobile-menu.webp" alt="v2 Edition mobile menu" width="200"> |

## 🧭 The Two Editions

| | 📌 Standard (`index.html`) | 🚀 v2 (`v2.html`) |
| --- | --- | --- |
| Look | Soft shadows, gradient name, colourful project cards | Minimal, grid background, bento about block |
| Default theme | Dark | Follows the system (`prefers-color-scheme`) |
| Theme memory | No | Yes (`localStorage.theme`) |
| Sections | Home · About · Skills · Projects · Services · Contact | About · Expertise · Work · Contact |
| Footer | Brand, quick links, contact details | Brand and social links |

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Iqbolshoh/html-developer-portfolio.git
cd html-developer-portfolio
```

### 2️⃣ Run it

Open `index.html` or `v2.html` in a browser. It works straight from disk.

Or serve the folder with any static web server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/ or http://localhost:8000/v2.html
```

🌐 Tailwind CSS, Font Awesome, Devicon and the Inter font load from CDNs, so the first load needs an internet connection.

## 🗂 Structure

```
html-developer-portfolio/
├── index.html        # Standard Edition (Tailwind config, markup and script in one file)
├── v2.html           # v2 Edition
├── favicon.ico
├── images/
│   ├── logo.png      # Navbar and footer logo
│   └── profile.png   # Profile photo
├── screenshots/      # Pictures used in this README
├── LICENSE
└── README.md
```

## 🛠 Tech Stack

- 🧱 **HTML5**: semantic sections, one file per edition.
- 🎨 **Tailwind CSS** (Play CDN) with a small inline `tailwind.config` and `darkMode: 'class'`.
- ⚙️ **Vanilla JavaScript**: theme toggle, mobile menu, footer year, navbar scroll state.
- 🔣 **Font Awesome 6** and **Devicon** icons, **Inter** font from Google Fonts.

## 🤝 Contributing

Contributions are welcome! 💡 A few ideas:

- 🏗 swap the Tailwind Play CDN for a built, purged stylesheet;
- 🖼 add real project screenshots to the project cards;
- 🌍 add an Uzbek / Russian version of the page.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/my-idea`.
3. Commit, push and open a pull request.

## 📄 License

[MIT](LICENSE) © 2026 Iqbolshoh Ilhomjonov.

## 📬 Connect with Me

💬 I love meeting new people and discussing tech, business, and creative ideas. Let's connect! You can reach me on these platforms:

<div align="center">

[![Website](https://img.shields.io/badge/Website-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://iqbolshoh.uz)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iilhomjonov777@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/iqbolshoh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/iqbolshoh)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+998997799333)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/998997799333)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/iqbolshoh.dev)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/iqbolshoh_dev)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@iqbolshoh_dev)

</div>
