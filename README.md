# commerce — Laravel + Vue.js E-commerce Platform

A full-stack e-commerce application built with **Laravel 10** and **Vue.js 3**:
product catalog, a persistent shopping cart, **Stripe** checkout, order
management, and an admin back office.

> Personal project (2023) — built to learn full-stack development across the
> Laravel + Vue ecosystem (payments, SPA components, admin tooling).

## Features

- 🛍️ Product catalog with categories
- 🛒 Persistent shopping cart (add / update quantities / remove)
- 💳 Checkout & payments via **Stripe**
- 📦 Order creation and persistence
- 🔐 Authentication (Laravel Breeze) + API auth (Sanctum)
- 🧑‍💼 Admin back office (Orchid Platform)
- 🔔 Toast notifications

## Tech stack

| Layer | Tools |
|---|---|
| Back-end | PHP 8.1, **Laravel 10**, Sanctum, Breeze, Orchid Platform |
| Payments | Stripe (`stripe/stripe-php`) |
| Front-end | **Vue.js 3**, Blade, SCSS / CSS |
| Cart | `darryldecode/cart` |
| Database | MySQL (Eloquent ORM) |

## Getting started

```bash
# 1. Dependencies
composer install
npm install

# 2. Environment
cp .env.example .env
php artisan key:generate
# set DB_* and STRIPE_* keys in .env

# 3. Database
php artisan migrate

# 4. Run
npm run dev          # build front-end assets
php artisan serve    # http://localhost:8000
```

## Author

**Rhamone Komi Nyavedji** — [Portfolio](https://rhamone-dev.vercel.app) · [GitHub](https://github.com/RhamonK)
