[Français](README.md)

# Online Climbing Gear Store (Laravel) (team project)

An climbing gear online store: product catalogue, product view page, registration and login (Laravel Breeze), migrations, seeders and tests.

## Context

- **Course** : Transactional Web Applications
- **Semester** : Fall 2026
- **Institution** : Collège Ahuntsic (AEC Web Programming)

## Team Work

Team project with another student. 19 commits from the teammate and 5 from William in the initial Git history. Auth code comes from Laravel Breeze.


## Features

- Product catalogue (display, details)
- Registration and login (Laravel Breeze)
- Database migrations and seeders (SQLite)
- Product view with Tailwind CSS design
- Shopping cart system

## Technologies

- Laravel (PHP)
- Blade
- Tailwind CSS
- Vite
- SQLite

## How to run

```bash
composer install
npm install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run dev
php artisan serve
```

The code is at the root of the repository.

## Structure

- `app/Models/` — Models (Product, Order, User, Cart, Coupon, Refund, Status)
- `app/Providers/` — Providers (AppServiceProvider)
- `app/View/Components/` — Components (AppLayout, GuestLayout)
- `app/Http/Controllers/` — Controllers (AuthController, OrderController, CartController, ProductController, ProfileController, RefundController)
- `app/Http/Requests/` — Form requests (LoginRequest, ProfileUpdateRequest)
- `database/factories/` — Factory (UserFactory)
- `database/seeders/` — Seeders (DatabaseSeeder, ProductSeeder, CartSeeder, OrderSeeder, CouponSeeder, RefundSeeder, StatusSeeder)

## License

MIT (see LICENSE)

## Author

William Duplessis