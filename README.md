# Balsheet — Retail Inventory, Point of Sale & Credit Management System

**Final Project Report & Documentation**

---

## 1. Title Page & Group Members

| Item | Details |
| :--- | :--- |
| **Project Title** | Balsheet — Web-Based Inventory, Point of Sale (POS), and Credit Management System |
| **Repository URL** | https://github.com/Profian1/web_project |
| **Live Application** | https://web-project.ethiodeploy.app/products |
| **Technology Stack** | PHP 8.3+, Laravel 13, Blade, Tailwind CSS, Alpine.js, Vite, MySQL / SQLite |
| **Submission Date** | December 2026 |

### Group Members

| # | Full Name | Registration Number | Role / Contribution |
| :-: | :--- | :--- | :--- |
| 1 | _[Enter Group Member 1 Name]_ | _[Enter Registration Number]_ | _[e.g., Backend & Database Architecture]_ |
| 2 | _[Enter Group Member 2 Name]_ | _[Enter Registration Number]_ | _[e.g., POS, Stock & Debt Modules]_ |
| 3 | _[Enter Group Member 3 Name]_ | _[Enter Registration Number]_ | _[e.g., Frontend UI, Reports & Printing]_ |
| 4 | _[Enter Group Member 4 Name]_ | _[Enter Registration Number]_ | _[e.g., Testing, Documentation & Deployment]_ |

> **Note:** Replace the placeholder entries above with each group member's official full name and registration number before final submission.

---

## 2. Problem Statement, Justification, and Objectives

### 2.1 Problem Statement
Small and medium-sized retail shops frequently rely on paper notebooks, spreadsheets, or disconnected calculators to track stock, ring up daily sales, and manage customer credit ("books of debt"). This manual approach leads to several recurring operational problems:
- **Inaccurate stock counts and silent shrinkage:** Without an immutable stock ledger, shop owners cannot easily tell whether missing stock was sold, damaged, or misplaced.
- **Revenue leakage and pricing errors at the till:** Cashiers manually typing item prices or calculating totals, discounts, and 16% VAT on paper causes calculation mistakes and inconsistent pricing.
- **Unmonitored customer credit and overdue debts:** Recording credit sales in physical notebooks makes it difficult to track partial payments, remaining balances, or overdue accounts across 30/60/90+ day windows.
- **Delayed business visibility:** Generating daily sales totals, profit margins, low-stock alerts, or cashier performance reports manually takes hours and is prone to errors.

### 2.2 Justification
A centralized, web-based inventory and point-of-sale system tailored for everyday retail workflows solves these challenges directly:
- **Accountability & Auditability:** Every stock change is written to an append-only `stock_movements` ledger, and catalogue prices are enforced server-side from the database rather than editable at the till.
- **Role-Based Security:** Separating **Administrator** privileges from **Staff** (cashier) permissions ensures till operators can process sales and record stock movements without altering prices, deleting records, or changing shop settings.
- **Offline-Friendly Printing & Portable Backups:** Clean print stylesheets for receipts and reports, CSV exports, and one-click SQL database backups give shopkeepers practical operational resilience.
- **Cost-Effective Deployment:** Built on open-source technologies (Laravel, MySQL/SQLite, Tailwind CSS), Balsheet runs reliably on standard shared hosting, VPS, or cloud platforms without per-seat licensing costs.

### 2.3 Objectives

#### General Objective
To design, develop, test, and deploy **Balsheet**, a secure, role-based web application for managing retail product catalogues, real-time inventory movements, point-of-sale transactions, customer credit/debts, suppliers, and financial reporting.

#### Specific Objectives
1. **Authentication & Role-Based Access Control:** Implement secure user authentication with distinct **Admin** and **Staff** roles, including account activation/deactivation controls.
2. **Product Catalogue & Label Generation:** Build product management supporting automatic SKU generation (`PRD-0001`, etc.), barcodes/QR code SVG generation, soft-delete archiving, and CSV export.
3. **Immutable Stock Ledger:** Track all opening stock, restocks (`in`), damages/losses (`out`), and stock-take corrections (`adjustment`) with before/after quantity snapshots.
4. **Point of Sale (POS) Till:** Enable fast cart checkout supporting **Cash**, **M-Pesa**, and **Credit** payments, configurable discounts, VAT calculation, printable receipts, and administrator-only cancellation.
5. **Customer & Debt Tracking:** Automatically generate debt records for credit sales, support partial/full debt repayments, and provide an aging report (`Current`, `31–60`, `61–90`, `90+` days).
6. **Reporting, Settings & Backups:** Provide filterable business reports with CSV export and print views, configurable shop/tax/receipt settings, safe bulk deletion, and downloadable SQL backups.

---

## 3. Methodology and System Analysis

### 3.1 Development Methodology
The system was developed using an **Iterative and Incremental Software Development Life Cycle (SDLC)** structured into sequential feature phases. Each phase delivered a working, testable vertical slice (migrations, models, validation requests, service classes, controllers, Blade views, and PHPUnit feature tests) before moving to the next module:
1. Requirements gathering and database normalization.
2. Core authentication, role middleware, and responsive layout shell.
3. Incremental module delivery (Dashboard → Products → Stock → Sales/POS → Customers/Debts → Suppliers → Reports → Settings/Backup).
4. Continuous integration of automated PHPUnit feature tests and UI polish.

### 3.2 System Analysis

#### Functional Requirements
- **User & Access Management:** Login/logout, profile updates, role assignment (`admin` / `staff`), and toggling `is_active` to lock out former staff immediately.
- **Dashboard Analytics:** Live summary cards (today's sales, today's profit, transaction count, low-stock count), weekly sales and monthly profit charts, low-stock reorder list, recent sales, and outstanding debts.
- **Catalogue & Inventory:** Create/edit/archive/restore products, auto-generate SKUs, search products asynchronously via `/api/products/search`, render barcode/QR SVGs, and maintain immutable stock movement logs.
- **Sales & Checkout:** Compute line totals from database `selling_price`, apply percentage or fixed discounts, optionally apply VAT when `vat_registered` is enabled, deduct stock atomically inside database transactions, and generate numbered invoices/receipts.
- **Customers & Debt Recovery:** Maintain customer records, prevent archiving customers with unpaid debt balances, accept partial or full repayments, and export debt aging reports.
- **Administration & Reporting:** Manage suppliers, generate five date-filterable reports (Daily Sales, Low Stock, Profit & Margin, Purchases by Supplier, Sales by Cashier) with CSV exports, bulk-delete safe records, and download SQL backups.

#### Non-Functional Requirements
- **Security:** Password hashing via Laravel's `hashed` cast (bcrypt), CSRF protection on all forms, route-level `auth`/`verified`/`admin` middleware, policy/request authorization, and rate-limited login throttling.
- **Data Integrity:** Database transactions (`DB::transaction`) wrap multi-table operations (sales + sale items + stock deduction + debt creation) so partial failures roll back cleanly; soft deletes preserve historical receipts.
- **Usability & Responsiveness:** Responsive sidebar layout usable on desktop and mobile screens, dedicated `@media print` styling for receipts and reports, and an integrated in-app user manual (`/help`).
- **Maintainability & Testability:** Thin controllers delegating business rules to dedicated service classes (`SaleService`, `StockService`, `DebtService`, `DatabaseBackup`) and backed by PHPUnit feature tests.

---

## 4. System Design

### 4.1 Architecture Overview
Balsheet follows Laravel's **Model–View–Controller (MVC)** pattern augmented with a **Service Layer** and **Form Request Validation**:

```text
HTTP Request
   │
   ▼
Routes (routes/web.php, routes/auth.php)
   ├── Middleware: auth, verified, active-user check, admin (EnsureUserIsAdmin)
   │
   ▼
FormRequests (app/Http/Requests/*)  ──▶ Input validation & authorization
   │
   ▼
Controllers (app/Http/Controllers/*) ──▶ Orchestrate request & response
   │
   ├──▶ Services (app/Services/)
   │       ├── SaleService      (checkout math, stock deduction, debt creation, cancellation)
   │       ├── StockService     (immutable stock ledger entries & quantity updates)
   │       ├── DebtService      (payment allocation, balance updates, aging buckets)
   │       └── DatabaseBackup   (SQL dump generation & Artisan backup)
   │
   ├──▶ Eloquent Models & Enums (app/Models/*, app/Enums/*)
   │
   ▼
Blade Views + Tailwind CSS + Alpine.js (resources/views/*)
```

### 4.2 Database Design & Entity Relationships
The relational schema is defined across 15 migrations in `database/migrations/`:

| Table | Purpose | Key Columns & Relationships |
| :--- | :--- | :--- |
| `users` | Staff and administrator accounts | `id`, `name`, `email` (unique), `password`, `role` (`admin` / `staff`), `is_active` |
| `categories` | Product groupings | `id`, `name`, `description` |
| `suppliers` | Stock vendors (Admin-only) | `id`, `name`, `contact_person`, `phone`, `email`, `address` |
| `products` | Retail catalogue | `id`, `sku` (unique), `name`, `category_id` (nullable FK), `supplier_id` (nullable FK), `buying_price`, `selling_price`, `stock_quantity`, `reorder_level`, `barcode` (nullable unique), `is_active`, `deleted_at` |
| `stock_movements` | Immutable inventory audit ledger | `id`, `product_id` (FK), `user_id` (FK), `type` (`in`, `out`, `adjustment`), `quantity`, `quantity_before`, `quantity_after`, `reason`, `reference` |
| `customers` | Registered & credit customers | `id`, `name`, `phone`, `email`, `address`, `credit_balance`, `deleted_at` |
| `sales` | POS transaction headers | `id`, `invoice_number` (unique), `customer_id` (nullable FK), `user_id` (FK), `subtotal`, `discount`, `vat_amount`, `total`, `payment_method` (`cash`, `mpesa`, `credit`), `amount_paid`, `change_given`, `status` (`completed`, `pending`, `cancelled`) |
| `sale_items` | Line items per sale | `id`, `sale_id` (FK), `product_id` (FK), `product_name`, `quantity`, `unit_price`, `buying_price`, `line_total` |
| `debts` | Credit sales owed by customers | `id`, `sale_id` (FK), `customer_id` (FK), `original_amount`, `amount_paid`, `balance`, `status` (`unpaid`, `partial`, `paid`), `due_date` |
| `debt_payments` | Installments against a debt | `id`, `debt_id` (FK), `user_id` (FK), `amount`, `payment_method`, `notes` |
| `settings` | Key-value shop configuration | `id`, `key` (unique), `value` |

### 4.3 Access Control Matrix

| Module / Action | Administrator (`UserRole::Admin`) | Staff (`UserRole::Staff`) |
| :--- | :---: | :---: |
| Dashboard & In-App Help (`/dashboard`, `/help`) | Yes | Yes |
| View Products, Barcodes, QR Codes, CSV Export | Yes | Yes |
| Create / Edit Product Prices / Archive / Bulk Delete | Yes | No |
| Record Stock Movements (`/stock`) | Yes | Yes |
| Process Sales at POS Till (`/sales/create`, `/sales`) | Yes | Yes |
| Cancel an Unpaid Sale (`/sales/{sale}/cancel`) | Yes | No |
| Manage Customers & Record Debt Payments | Yes | Yes |
| Suppliers Management (`/suppliers`) | Yes | No |
| View & Export Business Reports (`/reports/*`) | Yes | Yes |
| Shop Settings, User Accounts & Database Backup (`/settings/*`) | Yes | No |

---

## 5. Development Process Description

The application was built progressively across structured milestones tracked in Git:

1. **Phase 1 — Foundation & Authentication:** Scaffolded Laravel 13 with Laravel Breeze, added `UserRole` (`admin`, `staff`) and `is_active` enforcement in `LoginRequest` and `EnsureUserIsAdmin` middleware, and built the responsive sidebar navigation shell.
2. **Phase 2 — Schema, Models & Seeders:** Created normalized migrations, Eloquent models, model factories, and idempotent seeders (`AdminUserSeeder`, `StaffUserSeeder`, `CategorySeeder`, `SettingSeeder`, `SupplierSeeder`, `ProductSeeder`, `CustomerSeeder`, `SaleSeeder`).
3. **Phase 3 — Admin Dashboard:** Implemented `DashboardController` with daily KPI metrics, weekly/monthly chart aggregations, low-stock alerts, recent sales, and outstanding debt summaries.
4. **Phase 4 — Products Module:** Built full CRUD with soft-delete/restore, auto-generated `PRD-XXXX` SKUs, SVG barcode generation (`milon/barcode`), QR code generation, CSV export, and JSON live search (`/api/products/search`).
5. **Phase 5 — Stock Movements Ledger:** Built `StockService` and `StockMovementController` to enforce an append-only ledger recording `quantity_before` and `quantity_after` on every stock-in, stock-out, and adjustment.
6. **Phase 6 — Sales & Point of Sale (POS):** Built `SaleService` and `SaleController` featuring an interactive Alpine.js till interface, server-side price lookup, discount/VAT calculation, multi-method checkout (`cash`, `mpesa`, `credit`), printable receipts, and safe admin cancellation.
7. **Phase 7 — Customers & Debts:** Built customer profiles with credit balance safeguards and `DebtService` to support partial/full repayments and debt aging reports with CSV export.
8. **Phase 8 — Suppliers Module:** Added administrator-only supplier management linked to products and stock purchase valuation, preventing deletion while products remain assigned.
9. **Phase 9 — Reports Desk:** Implemented five filterable analytical reports (Daily Sales, Low Stock, Profit & Margin, Purchases by Supplier, Sales by Cashier) with matching CSV exports and print formatting.
10. **Phase 10 — Settings, Bulk Delete, Backup, Polish & Testing:** Added modular shop/tax/inventory/receipt settings, user role/status management, safe bulk deletion (`BulkDeleteType`), SQL database backup (`DatabaseBackup` + `php artisan balsheet:backup`), the `/help` user manual, UI polish, and comprehensive PHPUnit feature tests.

---

## 6. Testing

Automated tests are written with **PHPUnit 12** using Laravel's `RefreshDatabase` trait and an in-memory SQLite database (configured in `phpunit.xml`). To execute the full test suite locally:

```sh
php artisan test
```

### Representative Test Cases

| Test ID | Module & Source Test | Preconditions | Test Steps / Input | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Authentication** (`tests/Feature/Auth/AuthenticationTest.php`) | A valid active user exists in `users`. | Submit `POST /login` with valid email and `'password'`; then submit `POST /login` with `'wrong-password'`. | Valid credentials authenticate the session and redirect to `/dashboard`; invalid credentials keep the user as a guest and return validation error `"These credentials do not match our records."`. | Implemented |
| **TC-02** | **Role-Based Access Control** (`tests/Feature/AdminAccessTest.php`) | One `Admin` user and one `Staff` user exist. | Request `GET /settings` and `GET /suppliers` as `Staff`, then as `Admin`. | `Staff` receives HTTP `403 Forbidden` and admin links are hidden in the sidebar; `Admin` receives HTTP `200 OK` and sees admin links. | Implemented |
| **TC-03** | **Product Creation & Opening Stock Ledger** (`tests/Feature/CoreWorkflowTest.php`) | Authenticated `Admin` user. | Submit `POST /products` with `name: "Wireless Mouse"`, blank `sku`, `buying_price: 600`, `selling_price: 900`, `stock_quantity: 12`. | Product is created with auto-generated SKU `PRD-0001`, and a `stock_movements` record of type `in` (`quantity: 12`) is automatically written. | Implemented |
| **TC-04** | **Staff Deletion Restriction** (`tests/Feature/CoreWorkflowTest.php`) | Authenticated `Staff` user and an existing `Product`. | Submit `DELETE /products/{product}` as `Staff`. | Request returns HTTP `403 Forbidden`; product remains in `products` with `deleted_at = null`. | Implemented |
| **TC-05** | **Credit Sale & Automatic Debt Creation** (`tests/Feature/CoreWorkflowTest.php`) | Authenticated `Staff`, product with price `800` and stock `5`, customer with `credit_balance: 0`. | Submit `POST /sales` with `payment_method: "credit"`, `amount_paid: 0`, `quantity: 1`. | Sale is saved, product stock drops from `5` to `4`, a `debts` row is created (`balance: 800`, `status: unpaid`), and customer `credit_balance` becomes `800.00`. | Implemented |
| **TC-06** | **Partial Debt Repayment** (`tests/Feature/CoreWorkflowTest.php`) | Customer with `credit_balance: 1000` and `Debt` with `balance: 1000`. | Submit `POST /debts/{debt}/payments` with `amount: 400`, `payment_method: "cash"`. | `debt_payments` row is created, debt `amount_paid` becomes `400.00`, `balance` becomes `600.00`, `status` updates to `partial`, and customer `credit_balance` decreases to `600.00`. | Implemented |
| **TC-07** | **Dashboard Low-Stock Detection** (`tests/Feature/CoreWorkflowTest.php`) | Two products: one with `stock_quantity: 2, reorder_level: 5` and another with `stock_quantity: 90, reorder_level: 5`. | Request `GET /dashboard` as `Admin`. | Dashboard renders HTTP `200 OK`, displays the low-stock item, and sets `lowStockCount` to `1`. | Implemented |

---

## 7. User Manual

An interactive version of this manual is also available inside the application under **Help (`/help`)** once signed in.

### 7.1 Getting Started & Logging In
1. Navigate to the application URL: https://web-project.ethiodeploy.app/products.
2. Enter your **Email(** [EMAIL_ADDRESS] **)** and **Password** (`Password123`) on the sign-in page and click **Log in**.
3. Use the left sidebar to switch between modules (on mobile, tap the top-left menu icon).
4. Visit **Profile** (`/profile`) at any time to update your name, email, or password.

### 7.2 Dashboard (`/dashboard`)
- View four KPI cards at the top: **Today's Sales**, **Today's Profit**, **Number of Sales**, and **Low Stock Items**.
- Inspect weekly sales and monthly profit charts by hovering over data points.
- Use the **Low Stock** table to jump directly to items needing restock, and review **Recent Sales** and **Outstanding Debts**.

### 7.3 Products (`/products`)
- Click **Add product** to register an item (name, category, supplier, buying price, selling price, opening stock, reorder level, optional barcode). Leave **SKU** blank to auto-generate `PRD-0001`, `PRD-0002`, etc.
- Open any product to view or print its **Barcode** (`/products/{id}/barcode`) or **QR Code** (`/products/{id}/qrcode`).
- Click **Export** to download the catalogue as a CSV file.
- **Admin only:** Edit prices, soft-delete (archive) products, or restore archived items. Archiving preserves historical sales receipts and debts.

### 7.4 Stock Movements (`/stock`)
- Open **Stock** and click **Record movement**.
- Search for a product by name, SKU, or barcode.
- Choose the movement type:
  - **Stock in:** Goods received from suppliers (increases quantity).
  - **Stock out:** Damaged, expired, or lost goods (decreases quantity).
  - **Adjustment:** Physical count correction (set new quantity or apply a +/- difference).
- Click **Save**. Movements are immutable and remain permanently in the audit ledger.

### 7.5 Selling at the POS Till (`/sales/create`)
1. Open **Sales → New sale**.
2. Search, click, or scan products to add them to the cart (unit prices are locked to the catalogue).
3. Select a registered customer or leave as a **Walk-in** customer.
4. Optionally apply a discount or toggle **VAT** (when VAT registration is enabled in Settings).
5. Select **Cash**, **M-Pesa**, or **Credit**, enter the amount tendered, and click **Complete sale**.
   - *Note:* **Credit** sales require selecting a registered customer and automatically create a debt record.
6. Print the formatted receipt directly from the receipt screen.
7. **Admin only:** Cancel an unpaid sale from **Sales → View** (`/sales/{id}`) if needed; stock is returned automatically.

### 7.6 Customers (`/customers`) & Debts (`/debts`)
- Add customers under **Customers → Add customer** (only name is required). Customers with unpaid balances cannot be archived until cleared.
- Open **Debts** to view unpaid and partially paid balances, open a debt, and click **Record payment** to log partial or full repayments.
- Open **Debts → Aging report** (`/debts/aging`) to inspect overdue balances grouped into `Current`, `31–60 days`, `61–90 days`, and `90+ days`, or export to CSV.

### 7.7 Suppliers (`/suppliers` — Admin Only)
- Add and manage suppliers, view products linked to each supplier, and monitor total stock received. Reassign linked products before deleting a supplier.

### 7.8 Reports (`/reports`)
- Choose from five reports: **Daily Sales**, **Inventory & Low Stock**, **Profit & Margin**, **Purchases by Supplier**, and **Sales by Cashier**.
- Filter by date range, click **Apply**, and click **Export CSV** or **Print** for paper-ready output.

### 7.9 Settings, Bulk Delete & Backups (`/settings` — Admin Only)
- **Business:** Update shop name, address, phone, email, and upload a receipt logo.
- **Tax:** Set VAT rate (default `16%`) and VAT registration status.
- **Inventory:** Set default reorder levels and low-stock thresholds.
- **Receipt:** Customize receipt footer text and logo visibility.
- **Users:** Promote/demote roles or switch off staff accounts to block sign-in.
- **Bulk delete:** Safely remove multiple products, customers, or suppliers at once (records tied to unpaid debts or linked products are automatically protected and skipped).
- **Backup:** Click **Download database** (`/settings/backup`) or run `php artisan balsheet:backup` to export a full SQL backup.

---

## 8. Deployment Guide & Links

### 8.1 Project Links & Live Access

| Resource | Link / Credentials |
| :--- | :--- |
| **GitHub Repository** | https://github.com/Profian1/web_project |
| **Git Clone URL** | `https://github.com/Profian1/web_project.git` |
| **Live Deployed Application** | https://web-project.ethiodeploy.app/products |
| **Live Demo Email** | `qtech2jason@gmail.com` |
| **Live Demo Password** | `Password123` |

### 8.2 Local Development Setup

#### Prerequisites
- PHP `^8.3` with required extensions (`pdo_mysql` or `pdo_sqlite`, `mbstring`, `openssl`, `xml`, `ctype`, `json`, `bcmath`, `gd`)
- Composer
- Node.js & npm
- MySQL (default in `.env.example`) or SQLite

#### Installation Steps
1. **Clone the repository:**
   ```sh
   git clone https://github.com/Profian1/web_project.git
   cd web_project
   ```
2. **Install PHP and JavaScript dependencies:**
   ```sh
   composer install
   npm install
   ```
3. **Configure environment variables:**
   ```sh
   cp .env.example .env
   php artisan key:generate
   ```
   Edit `.env` to match your database settings (MySQL `balsheet` database by default, or set `DB_CONNECTION=sqlite` for SQLite).
4. **Run migrations and database seeders:**
   ```sh
   php artisan migrate --seed
   ```
   > **Default Seeded Accounts (Local Setup):**
   > - Admin: `admin@balsheet.test` / `password`
   > - Staff: `mary@balsheet.test` / `password` and `john@balsheet.test` / `password`
   > *(Change default passwords immediately in production.)*
5. **Link storage and build frontend assets:**
   ```sh
   php artisan storage:link
   npm run build
   ```
6. **Start the local server:**
   ```sh
   php artisan serve
   ```
   Visit `http://127.0.0.1:8000` in your browser.

### 8.3 Production Deployment Checklist
1. Point the web server (Nginx / Apache / cloud PaaS document root) to the `public/` directory.
2. Set production values in `.env`:
   - `APP_ENV=production`
   - `APP_DEBUG=false`
   - `APP_URL=https://web-project.ethiodeploy.app`
   - Production database credentials (`DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`).
3. Install dependencies without dev packages and compile assets:
   ```sh
   composer install --no-dev --optimize-autoloader
   npm ci && npm run build
   ```
4. Run database migrations and link public storage:
   ```sh
   php artisan migrate --force
   php artisan storage:link
   ```
5. Cache configuration, routes, and views for optimal performance:
   ```sh
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```
6. Schedule regular backups using `php artisan balsheet:backup` or the **Settings → Backup** download tool.
