# QLSV-KyNangNghe

A student management system foundation built with Laravel and React.

## Tech Stack

- Laravel 12
- React 19 with Inertia.js
- TypeScript
- Tailwind CSS
- SQLite/MySQL

## Current Features

- User authentication (login, register, password reset)
- Profile management
- Session handling
- Email verification

## Requirements

- PHP 8.2 or later
- Composer
- Node.js 18 or later
- npm or yarn

## Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/PhucTruong-ctrl/QLSV-KyNangNghe.git
   cd QLSV-KyNangNghe
   ```

2. Install PHP dependencies:
   ```sh
   composer install
   ```

3. Install JavaScript dependencies:
   ```sh
   npm install
   ```

4. Set up environment:
   ```sh
   cp .env.example .env
   php artisan key:generate
   ```

5. Run migrations:
   ```sh
   php artisan migrate
   ```

## Running the Application

Development mode:
```sh
composer run dev
```

Or run separately:
```sh
php artisan serve
npm run dev
```

Access at `http://localhost:8000`

## Project Structure

```
app/
  Http/Controllers/  - Request handlers
  Models/           - Eloquent models
resources/
  js/               - React components
  views/            - Blade templates
routes/
  web.php           - Web routes
  auth.php          - Authentication routes
```

## License

MIT License
