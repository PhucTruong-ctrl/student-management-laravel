# Student Management System

Foundation for a student management system built with Laravel and React. Currently provides authentication and profile management with a clean architecture for extension.

## Features

- User authentication (login, register, password reset)
- Profile management
- Session handling
- Email verification
- Role-based structure ready for extension

## Tech Stack

- **Backend:** Laravel 12, PHP 8.2+
- **Frontend:** React 19, TypeScript, Inertia.js
- **Styling:** Tailwind CSS
- **Database:** SQLite or MySQL

## Requirements

- PHP 8.2 or higher
- Composer 2.x
- Node.js 18+

## Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/PhucTruong-ctrl/student-management-laravel.git
   cd student-management-laravel
   ```

2. Install dependencies:
   ```sh
   composer install
   npm install
   ```

3. Configure environment:
   ```sh
   cp .env.example .env
   php artisan key:generate
   php artisan migrate
   ```

## Usage

Start the development server:
```sh
composer run dev
```

Access at `http://localhost:8000`

## Project Structure

```
app/
  Http/Controllers/   - Request handlers
  Models/             - Eloquent models
resources/
  js/                 - React components
routes/
  web.php             - Web routes
  auth.php            - Auth routes
```

## License

MIT License
