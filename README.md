# SmartTap – Restaurant Management SaaS

SmartTap is a multi-interface restaurant management platform designed to simplify restaurant operations through digital menus, QR-based ordering, order management, and kitchen workflow coordination.

The platform provides dedicated interfaces for platform administrators, restaurant owners, kitchen staff, and customers.

## Project Overview

SmartTap brings the main restaurant operations together in one system, allowing restaurant owners to manage their menus and tables, customers to access digital menus through QR codes, and kitchen staff to follow incoming orders.

The project includes five main frontend interfaces and a Laravel backend.

## Main Interfaces

### 1. Platform Admin Dashboard

The platform administration interface allows the administrator to manage restaurant registration and subscription requests.

Key capabilities include:
- Reviewing restaurant owner requests.
- Accepting or rejecting requests.
- Reviewing submitted CCP payment proofs.
- Managing platform-level administration.

### 2. Restaurant Owner Dashboard

A dedicated dashboard that allows restaurant owners to manage their restaurant operations.

Key capabilities include:
- Managing menu categories and items.
- Updating menu prices.
- Managing restaurant tables and QR codes.
- Monitoring customer orders.

### 3. Kitchen Display System (KDS)

A dedicated interface for kitchen staff to follow and manage incoming restaurant orders.

### 4. Customer QR Menu

A customer-facing digital menu that can be accessed by scanning a restaurant table's QR code.

Customers can browse the menu and interact with the ordering system.

### 5. Landing Page

A public-facing landing page presenting the SmartTap platform, its main features, and subscription plans.

## Screenshots

### Platform Admin Dashboard

<!-- Add Platform Admin screenshots here -->

### Restaurant Owner Dashboard

<!-- Add Restaurant Owner screenshots here -->

## Technology Stack

### Backend
- PHP
- Laravel

### Frontend
- React 19
- Vite 8
- Tailwind CSS 4 (selected interfaces)
- React Router DOM

### Real-Time Communication
- Laravel Echo
- Pusher JS

## Project Structure

```text
smarttap-restaurant-saas/
│
├── backend/        # Laravel backend
│
├── admin/          # Platform Admin Dashboard
│
├── dashboard/      # Restaurant Owner Dashboard
│
├── client-menu/    # Customer QR Menu
│
├── kds/            # Kitchen Display System
│
├── landing/        # Landing Page
│
└── README.md
```

## Running Locally

SmartTap is currently maintained as a local development project.

### Prerequisites

Make sure the following tools are installed:

- PHP
- Composer
- Node.js
- npm

### 1. Backend Setup

```bash
cd backend
composer install
```

Configure the backend environment variables according to your local setup.

If this is a fresh installation, configure the database before running the application.

Generate the application key if needed:

```bash
php artisan key:generate
```

Start the Laravel development server:

```bash
php artisan serve
```

### 2. Frontend Setup

Each frontend interface is maintained in its own directory.

For each interface, run:

```bash
npm install
npm run dev
```

Available frontend directories:

- `admin`
- `dashboard`
- `client-menu`
- `kds`
- `landing`

Configure the backend API connection according to your local environment.

## Project Status

The main application interfaces and backend have been implemented and tested locally.

The project is not currently deployed publicly. It is presented here as a software development project and portfolio showcase.

## Author

**Abdelkader Mokhtari**

GitHub: [AbdelkaderMokhtari](https://github.com/AbdelkaderMokhtari)
