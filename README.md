<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Task Solution 

# 🎨 Task 08 – Layout & Dashboard (App Shell)

## 📋 Project Overview
Enhanced the Product Management System with a **unified layout, protected dashboard, and complete app shell**. Implements **shared layout across all pages, dashboard statistics cards, and global flash messages** for a cohesive user experience.

---

## ✨ Key Features

### 🏗️ **Unified Layout**
- ✅ **Shared App Shell** – Consistent layout across all pages
- ✅ **Complete Navigation** – Dashboard, Products, Categories, Suppliers, Logout
- ✅ **Active Link Highlighting** – Visual feedback for current page
- ✅ **User Display** – Shows logged-in user in navbar

### 📊 **Protected Dashboard**
- ✅ **Authentication Required** – Middleware protects `/dashboard` route
- ✅ **Statistics Cards** – Total Products, Categories, Suppliers with counts
- ✅ **Latest Products Table** – Last 5 products with eager loading
- ✅ **Owner Visibility** – Shows product owners (admin view only)
- ✅ **Quick Links** – Cards link to respective pages

### 🔔 **System-Wide Features**
- ✅ **Global Flash Messages** – Success/error alerts after CRUD operations
- ✅ **Validation Error Display** – Field-level and summary blocks
- ✅ **Form Error Handling** – Clear visual feedback for invalid inputs
- ✅ **Consistent Styling** – Unified design language throughout

---

## 🛠️ Technologies Enhanced

- **Laravel 12** – Blade templating with layout inheritance
- **Bootstrap 5** – Grid system for responsive layout
- **CSS3** – Custom styling for active states and animations
- **JavaScript** – Dynamic navbar and alert handling
- **FontAwesome** – Consistent icon usage

---

## 🗂️ Project Structure Updates

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── CategoryController.php        # NEW: Categories index page
│   │   ├── SupplierController.php        # NEW: Suppliers index page
│   │   └── DashboardController.php       # UPDATED: Added system-wide stats
│ 
├── Models/                               # No changes
└── Providers/                            # No changes

database/
└── migrations/                           # No new migrations

resources/views/
├── layouts/
│   └── app.blade.php                     # MAJOR UPDATE: Complete unified layout
├── categories/
│   └── index.blade.php                   # NEW: Categories index page
├── suppliers/
│   └── index.blade.php                   # NEW: Suppliers index page
├── dashboard.blade.php                   # UPDATED: Added required cards
└── welcome.blade.php                     # UPDATED: New version for Task 08

routes/
└── web.php                               # UPDATED: Added category/supplier routes
```

---

## 🚀 Installation & Setup

```bash
# 1. Clone and navigate to project
git clone https://github.com/HasanSammour/IUG-Training-Task-08.git
cd IUG-Training-Task-08

# 2. Install dependencies
composer install

# 3. Setup environment
cp .env.example .env
php artisan key:generate

# 4. Configure database (update .env)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=task08
DB_USERNAME=root
DB_PASSWORD=

# 5. Run migrations (in correct order)
php artisan migrate

# 6. Seed the database
php artisan db:seed

# 7. Start development server
php artisan serve

```
---
## 🔗 Related Tasks

| Task | Description | Repository |
|------|-------------|------------|
| **Task 03 – Part 1** | Basic Database Operations | [![GitHub](https://img.shields.io/badge/GitHub-Task_03_Part_1-blue)](https://github.com/HasanSammour/IUG-Training-Task-03) |
| **Task 03 – Part 2** | Product CRUD Operations | [![GitHub](https://img.shields.io/badge/GitHub-Task_03_Part_2-blue)](https://github.com/HasanSammour/IUG-Training-Task-03_Part02) |
| **Task 04** | Form Validation & Database Integrity | [![GitHub](https://img.shields.io/badge/GitHub-Task_04-green)](https://github.com/HasanSammour/IUG-Training-Task-04) |
| **Task 05** | Category System & Enhanced UI | [![GitHub](https://img.shields.io/badge/GitHub-Task_05-orange)](https://github.com/HasanSammour/IUG-Training-Task-05) |
| **Task 06** | Many-to-Many Relationships | [![GitHub](https://img.shields.io/badge/GitHub-Task_06-purple)](https://github.com/HasanSammour/IUG-Training-Task-06) |
| **Task 07** | Authentication & Authorization | [![GitHub](https://img.shields.io/badge/GitHub-Task_07-red)](https://github.com/HasanSammour/IUG-Training-Task-07) |
| **Task 08** | Layout & Dashboard | [![GitHub](https://img.shields.io/badge/GitHub-Task_08-teal)](https://github.com/HasanSammour/IUG-Training-Task-08) |

---

**Color Key:**
- 🔵 **Blue**: Basic CRUD Operations
- 🟢 **Green**: Validation & Integrity
- 🟠 **Orange**: 1-Many Relationships
- 🟣 **Purple**: Many-to-Many Relationships
- 🔴 **Red**: Authentication & Security
- 🟦 **Teal**: Layout & Dashboard

---

## 👨‍💻 Author

**Hasan Younis Sammour**  
Laravel Authentication & Authorization Implementation  
🔗 GitHub: [https://github.com/HasanSammour](https://github.com/HasanSammour)  
📧 Email: hasansammour01@gmail.com  
🎓 University Training – Laravel {Back-End} Development

---

⭐ **Star this project if you found the layout implementation helpful!**

---

**Happy Coding with Laravel! 🚀**
