# Khadamat Backend

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A Laravel backend and admin panel for a mobile app where users publish listings in a three-level category tree and can promote them as sponsored. It also serves a films and series section to the app.

## Tech stack
- PHP 7.3+/8.0, Laravel 8
- MySQL
- Laravel UI (admin authentication), Blade templates

## Features
- Versioned REST API (`/api/v1`) for the mobile app
- Registration and login by email/password, phone, Google and Facebook
- Listings (items) with up to five images, contact details, archive and unarchive
- Categories, subcategories and sub-subcategories, with search across listings
- Sponsored listings paid for with user points, and coin packs
- Films and series with categories and episodes, plus view counts
- Admin panel to manage categories, items, coin packs, content pages, films, series, episodes and users, including banning users

## Getting started
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
php artisan serve
```
