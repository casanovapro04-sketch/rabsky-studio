# Rabsky Studio

A Laravel 10 barbershop booking application with normal and quick booking flows, a five-minute reservation hold, artist shift management, and an admin dashboard.

## Requirements

- PHP 8.1+
- Composer
- MySQL 8+ or MariaDB

## Setup on Laragon (Windows)

1. Start MySQL in Laragon and create a database named `hairnerds_studio` (utf8mb4).
2. Copy `.env.example` to `.env` if `.env` does not already exist. Set `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` for your MySQL account. The defaults use `root` with an empty password.
3. From the project directory, run:

   ```powershell
   composer install
   php artisan key:generate
   php artisan migrate:fresh --seed
   php -d memory_limit=512M artisan serve --host=0.0.0.0 --port=8000
   ```

4. Open `http://localhost:8000`. For another device on your local network, open `http://<computer-local-ip>:8000`.

The `migrate:fresh` command deletes and recreates tables in the configured database. Verify the database name before running it.
If port 8000 is already occupied, use `php artisan serve --host=0.0.0.0 --port=8001` and open port 8001 instead.

## Demo accounts

- Admin: `admin@rabsky.test` / `password`
- Customer: `customer@rabsky.test` / `password`

You can sign in using either the email address or the seeded `+62` phone number.

## Booking behavior

- Normal booking collects customer details, store, service, artist, and an available 30-minute start slot.
- Quick booking searches artists available for the selected date and exact time.
- Slots are checked against the artist's weekly shift and overlapping pending (unexpired) or confirmed reservations. Reservation creation locks the selected artist row in a database transaction to prevent concurrent double-booking on MySQL.
- New reservations are pending for five minutes. Expired holds no longer block a slot and are cancelled when their ticket is opened.
- The admin panel at `/admin` manages stores, services, artists and weekly shifts, reservation statuses, and completed-booking revenue.

Bootstrap, font, stock photography and QR rendering use CDN-hosted resources; an internet connection is required for those assets.
