# Laravel Admin Dashboard

A clean Laravel-based admin dashboard with authentication and database integration.

## Features
- Admin authentication
- Dashboard analytics
- User management
- Secure database connection
- Laravel best practices

## Installation
```bash
git clone https://github.com/YOUR_USERNAME/laravel-admin-dashboard.git
cd laravel-admin-dashboard
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
 Admin Panel:
`/admin`

Filament

Admin credentials are created via:

php artisan make:filament-user