# UCC IT Department — Progressive Web App

**uccit_php_pwa_duo1_S2026**

A Progressive Web App (PWA) built with **Laravel PHP**, **HTML**, **CSS**, and **JavaScript** for the University of the Commonwealth Caribbean Department of Information Technology.

---

## 👥 Group Members

| Name | Email | Phone | Role |
|------|-------|-------|------|
| E. Wright  | ewright10@stu.ucc.jm  | 876-546-3243 | Frontend & PWA Integration |
| J. Dawkins | jdawkins12@stu.ucc.jm | 876-334-2389 | Backend & Database |

---

## 📱 Features

| Feature | Description |
|---------|-------------|
| **Faculty/Staff Directory** | View department staff with phone & email; tap to call or email directly |
| **Courses** | Browse all 10 IT courses with searchable accordion cards backed by SQLite/MySQL |
| **Admissions** | Admission requirements with a live link to UCC's application page |
| **Social Media** | In-app Facebook, X (Twitter), and Instagram viewer with external links |
| **Email FAB** | Floating Action Button that pre-addresses an email to the HOD (`ithod@ucc.edu.jm`) |
| **PWA** | Installable, offline-capable app with service worker, manifest, and app icons |

---

## 🚀 Installation & Setup

### Prerequisites

- PHP 8.1+
- Composer
- Node.js & npm (optional, for frontend tooling)
- SQLite (default) or MySQL

### 1. Clone the Repository

```bash
git clone https://github.com/elviswright0/uccit_php_pwa_duo1_S2026.git
cd uccit_php_pwa_duo1_S2026
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Edit `.env` and set your database connection:

```env
# For SQLite (simplest – default)
DB_CONNECTION=sqlite
# DB_DATABASE is auto-set to database/database.sqlite

# For MySQL
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ucc_it_pwa
DB_USERNAME=root
DB_PASSWORD=your_password
```

### 4. Run Database Migrations & Seeder

```bash
# Create SQLite file (if using SQLite)
touch database/database.sqlite

# Run migrations
php artisan migrate

# Seed the courses table
php artisan db:seed --class=CourseSeeder
```

### 5. Install the PWA Package

```bash
composer require erag/laravel-pwa
php artisan vendor:publish --provider="Erag\LaravelPwa\LaravelPwaServiceProvider"
```

### 6. Generate PWA Icons

Place a 512×512 PNG source icon at `public/icons/icon-source.png`, then generate all sizes:

```bash
# Using ImageMagick
for size in 72 96 128 144 152 192 384 512; do
    convert public/icons/icon-source.png -resize ${size}x${size} public/icons/icon-${size}.png
done
```

### 7. Serve the Application

```bash
php artisan serve
```

Visit `http://localhost:8000` in your browser.

---

## 🗂️ Project Structure

```
uccit_php_pwa_duo1_S2026/
├── app/
│   ├── Http/Controllers/
│   │   ├── HomeController.php       # Home, Directory, Admissions, Social
│   │   └── CourseController.php     # Courses (DB-backed)
│   └── Models/
│       └── Course.php
├── config/
│   ├── database.php
│   └── pwa.php                      # erag/laravel-pwa config
├── database/
│   ├── migrations/
│   │   └── ..._create_courses_table.php
│   └── seeders/
│       ├── DatabaseSeeder.php
│       └── CourseSeeder.php         # All 10 IT courses
├── public/
│   ├── css/app.css                  # Main stylesheet (CSS variables, responsive)
│   ├── js/app.js                    # PWA install, accordion, tabs, search
│   ├── sw.js                        # Service Worker (cache-first + offline)
│   ├── manifest.json                # PWA Web App Manifest
│   ├── offline.html                 # Offline fallback page
│   └── icons/                       # PWA icons (72–512px)
├── resources/views/
│   ├── layouts/
│   │   └── app.blade.php            # Master layout (nav, FAB, SW registration)
│   └── pages/
│       ├── home.blade.php
│       ├── directory.blade.php
│       ├── courses.blade.php
│       ├── admissions.blade.php
│       └── social.blade.php
├── routes/
│   └── web.php
├── .env.example
├── composer.json
└── README.md
```

---

## 🏗️ PWA Implementation Details

### Package Used
[`erag/laravel-pwa`](https://github.com/EragGjini/laravel-pwa) — provides manifest generation, service worker scaffolding, and meta tag helpers for Laravel.

### Service Worker Strategy
- **Network-first** with **cache fallback**
- Pre-caches all main pages on install
- Serves `/offline.html` when the network is unavailable
- Cleans up old caches on activation

### Manifest Features
- `display: standalone` — runs like a native app
- App shortcuts for Directory, Courses, and Admissions
- Full icon set (72px → 512px) with maskable support
- Theme colour matches the navy brand palette

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--navy` | `#0a2342` | Primary brand, backgrounds |
| `--teal` | `#00c6a2` | Accent, CTAs, icons |
| `--gold` | `#f5c842` | Highlights (available) |
| Font Display | **Syne** | Headings, labels, badges |
| Font Body | **DM Sans** | Body text, descriptions |

---

## 📋 Courses in Database

| Code | Course Name | Credits | Pre-requisite |
|------|-------------|---------|---------------|
| ITT101 | Computer Information Systems | 3 | None |
| ITT103 | Programming Techniques | 3 | None |
| ITT104 | Database Management Systems I | 3 | ITT103 |
| ITT201 | Data Communication & Networks I | 3 | ITT101 |
| ITT203 | Data Structure and File Management I | 3 | ITT103 |
| ITT205 | System Analysis & Design I | 3 | ITT104 |
| ITT208 | Internet Authoring I | 3 | ITT103 |
| ITT209 | Building Applications Using C# | 3 | ITT208, ITT203 |
| ITT304 | Database Management Systems II | 3 | ITT104 |
| ITT408 | Information Assurance & Security | 3 | ITT304, ITT403, ITT208 |

---

## 🔗 External Links

- **Apply to UCC:** https://ucc.edu.jm/apply/undergraduate
- **UCC Facebook:** https://www.facebook.com/UCCJamaica
- **UCC Twitter/X:** https://twitter.com/UCCJamaica
- **UCC Instagram:** https://www.instagram.com/uccjamaica

---

## 📦 Submission

- **GitHub URL:** `https://github.com/elviswright0/uccit_php_pwa_duo1_S2026`
- **Moodle zip:** `uccit_php_pwa_duo1_S2026.zip`
- **Naming Convention:** `uccit_php_pwa_duo#_S2026`

---

## 📄 License

Academic project — University of the Commonwealth Caribbean, S2026.
