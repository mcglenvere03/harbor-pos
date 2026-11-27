# Harbor POS

A complete CodeIgniter 4 point-of-sale application for products, customers, staff, and single-product sales. Each sale records the price at the time of purchase and atomically reduces stock. The interface is responsive and self-contained; it does not depend on a CSS or JavaScript CDN.

## Features

- Product management with stock counts, image uploads, image resizing, and archive action
- Customer and staff management with delete actions that preserve sales history
- Staff sign-in with hashed passwords, protected routes, session regeneration, and CSRF protection
- Sales that reject unavailable quantities and update stock in a database transaction
- Sales history with product, optional customer, staff member, quantity, price, and date
- Dashboard with daily revenue, recent sales, a seven-day chart, and low-stock alerts

Products are archived so sales can retain their foreign keys. Deleting a customer or staff member removes the database row when it has no sales; if sales reference the row, the account is archived instead. Archived records disappear from management lists and sale selectors, while older transactions remain readable.

## Requirements

- PHP 8.2 or newer with `intl`, `mbstring`, `mysqli`, `fileinfo`, and `gd`
- Composer 2
- MySQL 8 or MariaDB 10.4+ with InnoDB
- A web server whose document root can point to `public/`

## Local setup

1. Clone the repository and run `composer install` in its root.
2. Create an empty MySQL database, for example `harbor_pos`.
3. Copy `.env.example` to `.env`. Set `app.baseURL`, database credentials, and a **unique** `seed.adminPassword` of at least 12 characters before running the account seeder.
4. Run `php spark migrate`.
5. Run `php spark db:seed SetupSeeder` to create the first staff account. This seeder refuses to run if a staff account already exists.
6. Optionally run `php spark db:seed DemoSeeder` to add example products and customers to empty tables.
7. Run `php spark serve` and open `http://localhost:8080/`. Sign in with the username and password from `.env`.

Uploaded images are saved below `public/uploads/`. PHP needs write access to that directory and to `writable/`, and PHP's upload temporary directory must be writable. The app creates the image subdirectories when needed. Product images are cropped to 800 × 800 pixels; staff avatars are cropped to 256 × 256 pixels. JPG, PNG, and WebP files up to 2 MB and 3000 × 3000 pixels are accepted.

## Deploying

1. Push these source files to a GitHub repository. Keep `.env`, `vendor/`, `writable/` runtime contents, and uploaded images out of Git; `.gitignore` covers them.
2. On the server, run `composer install --no-dev --prefer-dist --optimize-autoloader`.
3. Create a production `.env` with `CI_ENVIRONMENT = production`, the public HTTPS `app.baseURL`, and production database credentials. Use a fresh strong seed password for first setup.
4. Point the web server document root to the repository's **`public/` directory**. Enable URL rewriting for Apache, or configure equivalent routing in Nginx. Never expose the project root as the document root.
5. Give the web server write access to `writable/` and `public/uploads/`. Run `php spark migrate` and, on a fresh installation only, `php spark db:seed SetupSeeder`.
6. Visit the public URL and verify login, a product add/edit, a test sale, and sales history. Update `app.baseURL` if links point to the wrong host.

For Apache, `public/.htaccess` is already included. On Nginx, use a `try_files $uri $uri/ /index.php?$query_string` rule inside the `public/` site root. Use HTTPS for a real deployment.

## Data model

The migration in `app/Database/Migrations/` creates the four required tables: `products`, `customers`, `users`, and `sales`. The `sales` table has foreign keys to the other three tables. It also stores `unit_price` so a price change does not alter historical revenue. `archived_at` fields preserve relationships when records are removed from active use.

The initial account seeder is in `app/Database/Seeds/SetupSeeder.php`. `DemoSeeder.php` is optional sample data. No credentials or customer data are committed to the repository.

## Sales consistency

The sale operation runs a conditional SQL update inside a transaction: stock decreases only when the product is active and enough units remain. If no row is updated, the sale is rejected. The sales row and stock update commit together; a failed insert rolls back the stock change. Product price is read from the database and the total is calculated on the server, not trusted from the browser.

## Security notes

All management routes use the authentication filter, auto-routing is disabled, and state-changing routes require POST with a CSRF token. Passwords use PHP's `password_hash()` and `password_verify()`. Uploads are checked for MIME type, file size, and image dimensions, then saved with random names after resizing. The first staff account is created from environment values and no default password is embedded in source.

## Project structure

```text
app/Controllers/          Dashboard, CRUD, login, and sales actions
app/Models/               Database models and sales history query
app/Services/             Image processing and atomic sale workflow
app/Database/Migrations/  Schema
app/Database/Seeds/       First account and optional examples
app/Views/               Server-rendered screens and layout
public/assets/            Responsive CSS and lightweight JavaScript
```

## Submission checklist

- GitHub repository: publish this folder and use its URL for the course submission.
- Hosted application: deploy the same commit and use its live URL for the course submission.
- Do not publish `.env` or a database containing real customer information.
