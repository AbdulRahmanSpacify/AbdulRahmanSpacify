<div align="center">
 
# 🛒 Ration Express
### Royal Punjab Ration, Rider & Admin Suite
 
**A full-stack grocery delivery platform built for Punjab, Pakistan — order your monthly ration online, track it live, and get it delivered by a rider to your doorstep.**
 
![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Region](https://img.shields.io/badge/region-Punjab%2C%20Pakistan-green)
![License](https://img.shields.io/badge/license-MIT-blue)
![Made with](https://img.shields.io/badge/made%20with-HTML%2FCSS%2FJS-orange)
 
</div>
 
---
 
## 📖 Table of Contents
 
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [System Roles](#-system-roles)
- [Project Roadmap](#-project-roadmap)
- [Screenshots](#-screenshots)
- [Getting Started](#-getting-started)
- [Folder Structure](#-folder-structure)
- [Future Scope](#-future-scope)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)
 
---
 
## 📌 About the Project
 
**Ration Express** is a city-wise grocery delivery web application designed for households across **Punjab, Pakistan**, starting with core cities and expanding to smaller towns. Customers can create an account, build a **monthly ration list**, place an order, and have it delivered by an assigned rider — with full order tracking from checkout to doorstep.
 
The idea behind Ration Express is simple: in most Pakistani households, monthly grocery (ration) shopping is repetitive — the same list, the same items, every month. Instead of re-shopping from scratch each time, Ration Express lets a customer save their ration list once and reorder it in a couple of taps, while a rider takes care of getting it to their door.
 
This project is being built as a **full-stack learning project** — a hands-on way to apply web development skills to a real, practical problem instead of a toy example. It started as a front-end prototype (`Ration Express — Royal Punjab Ration, Rider & Admin Suite`) and is now being rebuilt into a proper full-stack system (`v2.5`) with a real backend, database, and three connected roles: **Customer**, **Rider**, and **Super Admin**.
 
The platform is being built in **phases**: the current version is a working prototype covering the shopping flow, saved ration lists, rider/order tracking, and a super admin dashboard. It is being upgraded toward a production-grade system with a real backend, database, payments, and live GPS tracking.
 
> 🎯 **Mission:** Make monthly grocery shopping effortless for Pakistani households by combining a simple ordering experience with reliable, trackable delivery.
 
---
 
## ✨ Key Features
 
### Current (Prototype)
- 🔐 **User Accounts** — signup, login, and profile management with OTP verification
- 🛍️ **Shop** — browse and add grocery items to cart
- 📋 **Saved Lists** — create and reuse a **monthly ration list** instead of reordering from scratch
- 🚴 **Rider & Orders Tracking** — view assigned rider and order status
- 🛠️ **Super Admin Dashboard** — manage products, orders, and users from a central panel
 
### Planned (Advanced Build)
- 🗄️ Real backend with a persistent database (orders, users, inventory)
- 💳 Real payment gateway integration
- 📍 Live GPS order tracking for riders
- 📊 Admin analytics dashboard (sales, demand trends, top products)
- 👥 Multi-admin roles (super admin, city admin, inventory manager)
- 📱 Dedicated rider app/interface
- ⭐ Customer reviews & ratings for products and riders
- 🔁 Auto-reorder / subscription-based monthly ration
- 📲 Progressive Web App (PWA) support — installable, works offline-ready
 
---
 
## 🧰 Tech Stack
 
| Layer | Technology |
|---|---|
| **Frontend** | HTML5, CSS3, JavaScript, Bootstrap |
| **Backend** | Node.js, Python, PHP *(phase-dependent)* |
| **Database** | MySQL / MariaDB *(planned)* |
| **Hosting (Free Tier)** | GitHub Pages / Netlify / Vercel *(frontend)*, free Node.js / PHP hosting *(backend)* |
| **Other** | OTP verification, GPS APIs, Payment Gateway *(planned)* |
 
---
 
## 👤 System Roles
 
| Role | Capabilities |
|---|---|
| **Customer** | Sign up/login, browse shop, build monthly ration list, place orders, track delivery |
| **Rider** | View assigned orders, update delivery status |
| **Super Admin** | Manage products, users, orders, and (planned) city-wise operations and analytics |
 
---
 
## 🗺️ Project Roadmap
 
- [x] **Phase 1:** Prototype UI — Shop, Saved Lists, Rider/Order Tracking, Super Admin Dashboard, Profile/OTP
- [ ] **Phase 2:** Real backend + database integration
- [ ] **Phase 3:** Real OTP, payment gateway, and GPS tracking
- [ ] **Phase 4:** Admin analytics + multi-admin roles
- [ ] **Phase 5:** Rider app, reviews/ratings, auto-reorder & subscriptions
- [ ] **Phase 6:** PWA conversion + full city-wise rollout across Punjab
 
---
 
## 🖼️ Screenshots
 
<div align="center">
 
### 📱 Mobile Experience
<img src="./screenshots/mobile-mockup.jpg" alt="Ration Express — mobile app mockup" width="380" />
 
### 💻 Desktop / Admin Experience
<img src="./screenshots/desktop-mockup.jpg" alt="Ration Express — desktop dashboard mockup" width="700" />
 
</div>
 
> _Mockups generated to showcase the Android and desktop experience. Save your actual images at the paths below (file names matter — the embeds above point to these exact paths):_
 
```
/screenshots
  ├── mobile-mockup.jpg
  └── desktop-mockup.jpg
```
 
---
 
## 🚀 Getting Started
 
### Prerequisites
- A modern web browser
- [Git](https://git-scm.com/) installed
- *(For backend phases)* Node.js LTS or PHP + a local server (e.g. XAMPP)
 
### Installation
 
```bash
# Clone the repository
git clone https://github.com/AbdulRahmanSpacify/ration-express.git
 
# Move into the project folder
cd ration-express
 
# Open index.html in your browser (prototype phase)
# or run the backend server once added (phase-dependent)
```
 
---
 
## 📁 Folder Structure
 
```
ration-express/
├── index.html
├── /css
├── /js
├── /assets
├── /screenshots
└── README.md
```
 
> _Structure will expand as backend, database, and rider-app modules are added in later phases._
 
---
 
## 🔭 Future Scope
 
Ration Express aims to grow beyond a single-city prototype into a **province-wide grocery delivery network**, with scalable backend architecture, real-time logistics, and a sustainable business model for local grocery partners and riders across Punjab.
 
---
 
## 🤝 Contributing
 
This is currently a personal solo project under active development. Suggestions and feedback are welcome via [Issues](https://github.com/AbdulRahmanSpacify/ration-express/issues).
 
---
 
## 📄 License
 
This project is licensed under the **MIT License** — see the `LICENSE` file for details.
 
---
 
## 👨‍💻 Author
 
**Abdul Rahman**
Full-Stack Web Developer | AIOU FA Student | Punjab, Pakistan
🔗 [GitHub](https://github.com/AbdulRahmanSpacify)
 
</div>
 
