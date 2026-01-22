# Filament Schedule - Workforce Management System

A robust workforce management system built with [Laravel](https://laravel.com) and [Filament](https://filamentphp.com). This application is designed to streamline employee management, site allocations, time tracking, and compliance monitoring.

## 🚀 Features

### 👤 User & Role Management
- **User Administration:** Create and manage user profiles.
- **Role-Based Access Control (RBAC):** Define roles and assign permissions to control access to various parts of the system.
- **User Roles:** Assign multiple roles to users.

### 🏢 Client & Site Management
- **Client Database:** Maintain a record of clients.
- **Site Management:** Manage multiple sites under each client.
- **Site Settings:** Configure specific settings for each site.
- **Site Induction:** Track and manage which users are inducted into specific sites.

### 🕒 Time & Leave Management
- **Time Logs:** Track employee work hours and attendance.
- **Leave Management:**
  - Define Leave Types (e.g., Annual, Sick, Unpaid).
  - Manage Leave Statuses.
  - Process Time Off requests.

### ✅ Compliance & Banking
- **Compliance Tracking:** Manage compliance requirements and types for users to ensure they meet necessary standards.
- **Banking:** Manage banks and bank account details for users or entities.

## 🛠️ Tech Stack

- **Framework:** [Laravel 12](https://laravel.com)
- **Admin Panel:** [Filament 3.2](https://filamentphp.com)
- **Livewire:** [Livewire 3.6](https://livewire.laravel.com)
- **Database:** MySQL
- **Frontend/Styling:** Tailwind CSS

## ⚙️ Installation

Follow these steps to set up the project locally:

1.  **Clone the repository**
    ```bash
    git clone <repository-url>
    cd filament-schedule
    ```

2.  **Install PHP dependencies**
    ```bash
    composer install
    ```

3.  **Install Node.js dependencies & build assets**
    ```bash
    npm install
    npm run build
    ```

4.  **Environment Setup**
    ```bash
    cp .env.example .env
    ```
    Update the `.env` file with your database credentials and other configuration settings.

5.  **Generate Application Key**
    ```bash
    php artisan key:generate
    ```

6.  **Run Migrations & Seeders**
    ```bash
    php artisan migrate --seed
    ```

7.  **Run the Application**
    ```bash
    php artisan serve
    ```

    The application will be available at `http://localhost:8000`.

## 📖 Usage

- **Admin Panel:** Access the admin dashboard at `http://localhost:8000/admin`.
- Log in with the credentials created during seeding (check `database/seeders/DatabaseSeeder.php` for default user, usually `test@example.com` / `password` or similar).

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
