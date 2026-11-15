# System Architecture & Technical Specification

**Project:** eCommerceSite-PHP\
**Target Environment:** PHP 7.4 / 8.2+ | MySQL / MariaDB\
**Document Type:** Engineering Wiki & Architectural Blueprint\
**Last Updated:** November 2026

---

# 1. Executive Summary & System Overview

## 1.1 Project Overview

eCommerceSite-PHP is a full-featured, responsive, multi-currency eCommerce platform designed for online retail businesses.

The system combines traditional Server-Side Rendering (SSR) using PHP modular components with modern asynchronous technologies (AJAX/Fetch API) to provide an interactive shopping experience and a robust administrative management system.

## 1.2 Key Architectural Highlights

### Dual-Portal Segmentation

- Customer-facing storefront for browsing and purchasing products.
- Role-secured administration console located at `/admin`.
- Independent authentication and session management.

### NBC Bakong KHQR Payment Engine

- Integration with National Bank of Cambodia (NBC) Bakong.
- Dynamic EMVCo KHQR generation.
- Real-time client-side payment polling.
- Webhook processing.
- Cryptographic MD5 hash validation.
- Anti-replay transaction protection.

### Dynamic Multi-Currency & Localization

- Supports USD and KHR.
- Dynamic exchange rate calculation.
- Cambodian 100-Riel cash rounding.
- Currency switching through customer sessions.

### Three-Tier Category Taxonomy

- Top Category
- Mid Category
- End Category

### Asynchronous User Experience

- AJAX live product search.
- Quick-view product modals.
- Dynamic shopping cart quantity updates.
- Wishlist synchronization.
- Coupon validation without page reload.

---

# 2. Architectural Design Patterns & Principles

## 2.1 System Architecture

The application follows a layered architecture consisting of the following components:

### Client Tier

- Desktop browsers.
- Mobile browsers.
- Banking mobile applications (Bakong, ABA, Wing, etc.).

Communication:

- HTTPS
- Synchronous HTTP requests.
- Asynchronous AJAX/Fetch requests.

### Application Tier

**Public Storefront**

- index.php
- product.php
- cart.php
- checkout.php

**Admin Back-Office**

- Product management.
- Order management.
- Customer management.
- Reports and analytics.
- System settings.

**API & Micro-Services Layer**

- api/check-payment.php
- api/bakong-webhook.php
- api-search.php
- api-quickview\.php
- api-coupon.php

**Business Logic & Engines**

- inc/bakong-config.php
- admin/inc/functions.php
- CSRF_Protect.php
- Currency Engine.

**Data Access Layer**

- PDO Database Engine.
- Prepared Statements.
- Transaction Management.
- Database Error Handling.

### Data Persistence Tier

Database: `ecommerceweb`

- MySQL / MariaDB.
- InnoDB Storage Engine.
- UTF-8 Character Encoding (`utf8mb4`).

## 2.2 Core Architecture Patterns

### Layered Component Architecture

Separates presentation, business logic, data access, and database persistence to improve maintainability and scalability.

### Session-Isolated Authentication

Uses independent session states:

- Customer: `$_SESSION['customer']`
- Administrator: `$_SESSION['user']`

### Optimistic Locking & Stock Rollback

An automated cleanup mechanism in `header.php` identifies abandoned pending orders older than 24 hours and restores reserved inventory using database updates.

### Defense-in-Depth Security

- CSRF token verification.
- PDO parameterized queries.
- Input validation and sanitization.
- Output escaping.
- Server-side price and payment verification.

---

# 3. Technology Stack Matrix

| Layer              | Component / Tool          | Version / Specification | Purpose                  |
| ------------------ | ------------------------- | ----------------------- | ------------------------ |
| Backend            | PHP                       | 7.4 / 8.2+              | Server-side execution    |
| Database           | MySQL / MariaDB           | 5.7+ / 8.0+ / 10.4+     | Data persistence         |
| Payment SDK        | fidele007/bakong-khqr-php | ^1.2                    | KHQR generation          |
| QR Engine          | endroid/qr-code           | ^5.0                    | QR rendering             |
| Frontend           | Bootstrap                 | 3.3.7                   | Responsive UI            |
| JavaScript         | JavaScript / jQuery       | ES6+ / 2.2.4            | AJAX and DOM interaction |
| Icons              | FontAwesome               | 4.7.0                   | UI icons                 |
| Carousel           | Owl Carousel              | 2.x                     | Product sliders          |
| UI Components      | Select2                   | Latest                  | Enhanced dropdowns       |
| UI Components      | Magnific Popup            | Latest                  | Image popup              |
| Dependency Manager | Composer                  | 2.x                     | PHP dependencies         |
| Package Manager    | npm                       | 9.x                     | Frontend dependencies    |

---

# 4. High-Level System Architecture Diagram

```
+--------------------------------------------------------------+
|                        CLIENT TIER                           |
|                                                              |
| Desktop Browser | Mobile Browser | Banking Mobile Apps       |
+-----------------------------+--------------------------------+
                              |
                         HTTPS / AJAX
                              |
+-----------------------------v--------------------------------+
|                     APPLICATION TIER                         |
|                                                              |
|  +-------------------------+  +----------------------------+ |
|  |   Public Storefront     |  |    Admin Back-Office       | |
|  |                         |  |                            | |
|  | index.php               |  | products.php               | |
|  | product.php             |  | orders.php                 | |
|  | cart.php                |  | customers.php              | |
|  | checkout.php            |  | reports.php                | |
|  +------------+------------+  +-------------+--------------+ |
|               |                             |                |
|  +------------v-----------------------------v--------------+ |
|  |                  API & MICRO-SERVICES                    | |
|  |                                                          | |
|  | Payment API | Search API | Coupon API | Wishlist API     | |
|  +-----------------------------+----------------------------+ |
|                                |                              |
|  +-----------------------------v----------------------------+ |
|  |                   BUSINESS LOGIC                         | |
|  |                                                          | |
|  | Bakong Engine | Currency Engine | CSRF | Admin Functions  | |
|  +-----------------------------+----------------------------+ |
|                                |                              |
|  +-----------------------------v----------------------------+ |
|  |                    DATA ACCESS LAYER                      | |
|  |                                                          | |
|  |              PDO / Prepared Statements                   | |
|  +-----------------------------+----------------------------+ |
+--------------------------------|-----------------------------+
                                 |
                            MySQL Protocol
                                 |
+--------------------------------v-----------------------------+
|                     DATA PERSISTENCE TIER                    |
|                                                              |
|                  MySQL / MariaDB Database                     |
|                         ecommerceweb                         |
|                                                              |
|                   InnoDB / utf8mb4                           |
+--------------------------------------------------------------+
```

---

# 5. Directory & File Organization

The repository follows a modular and domain-oriented structure.

```
eCommerceSite-PHP/
│
├── admin/
│   ├── inc/
│   │   ├── config.php
│   │   ├── CSRF_Protect.php
│   │   └── functions.php
│   │
│   ├── color*.php
│   ├── coupon*.php
│   ├── customer*.php
│   ├── order*.php
│   ├── order-verify-bakong.php
│   ├── order-manual-confirm.php
│   ├── product*.php
│   ├── reports*.php
│   ├── settings.php
│   ├── top/mid/end-category*.php
│   └── index.php
│
├── api/
│   ├── bakong-webhook.php
│   ├── cart-update-qty.php
│   ├── check-payment.php
│   ├── create-order.php
│   └── test-bakong.php
│
├── assets/
│   ├── css/
│   ├── js/
│   └── uploads/
│
├── config/
│   └── bakong.php
│
├── database/
│   ├── bakong_migration.sql
│   └── ecommerceweb.sql
│
├── inc/
│   └── bakong-config.php
│
├── payment/
│   ├── bakong/
│   │   └── init.php
│   │
│   ├── bank/
│   │   └── init.php
│   │
│   └── paypal/
│       ├── payment_process.php
│       └── verify_process.php
│
├── api-coupon.php
├── api-quickview.php
├── api-search.php
├── api-wishlist.php
│
├── cart.php
├── checkout.php
├── currency-switch.php
├── header.php
├── index.php
├── khqr-pay.php
└── product.php
```

## 5.1 Main Directory Responsibilities

| Directory  | Responsibility                           |
| ---------- | ---------------------------------------- |
| admin/     | Administration portal                    |
| admin/inc/ | Admin configuration and helper functions |
| api/       | JSON API and micro-services              |
| assets/    | CSS, JavaScript, and uploaded images     |
| config/    | System configuration                     |
| database/  | Database schema and migrations           |
| inc/       | Shared business logic                    |
| payment/   | Payment gateway integrations             |

---

# 6. Core Subsystems & Components

## 6.1 Storefront & Product Catalog

### Three-Tier Category Taxonomy

The product catalog uses a three-level category structure.

1. Top Category: Men, Women, Electronics.
2. Mid Category: Clothing, Footwear.
3. End Category: T-Shirts, Sneakers.

### Product Entity Matrix

Supports:

- Multiple product sizes (`tbl_size`).
- Multiple product colors (`tbl_color`).
- Multiple product images (`tbl_product_photo`).
- Customer reviews.
- Star ratings (`tbl_rating`).
- Product stock management.

### Live Search

File: `api-search.php`

Features:

- Server-side debounced search.
- Matches product titles.
- Searches short descriptions.
- Searches category names.
- Filters by active top categories.

### Dynamic Quick View

File: `api-quickview.php`

Returns lightweight HTML snippets containing:

- Product image galleries.
- Dynamic price calculations.
- Stock availability.
- Size selectors.
- Color selectors.

---

## 6.2 Shopping Cart & Promotion Engine

### Session-Centric Shopping Cart

Shopping cart information is stored in PHP sessions.

Supported information:

- Product IDs.
- Selected sizes.
- Selected colors.
- Product quantities.

### Coupon Validation System

Files:

- `api-coupon.php`
- `tbl_coupon`

Supported features:

- Percentage discounts.
- Fixed-amount discounts.
- Minimum order amount (`min_order_amount`).
- Coupon start date (`start_date`).
- Coupon expiration (`expire_date`).
- Total usage limits (`usage_limit`).
- Duplicate application protection.

### Dynamic Shipping Computation

Shipping fees are calculated based on the customer's selected destination.

Database tables:

- `tbl_shipping_cost`
- `tbl_shipping_cost_all`

The system uses destination-specific shipping rates with a global default fallback.

---

## 6.3 Customer Portal & Order Management

### Customer Registration & Verification

- Secure account registration.
- Customer activation tokens.
- Account verification.

### Address Book Management

- Billing address management.
- Shipping address management.
- Automatic checkout address pre-population.

### Wishlist Engine

- Session-based wishlist for guest shoppers.
- Persistent wishlist for registered customers.
- Real-time wishlist synchronization.

### Customer Order History

Displays:

- Order information.
- Payment status (Pending / Completed).
- Shipping status.
- Transaction reference hashes.
- Purchased product breakdowns.

---

## 6.4 Back-Office Operations & Analytics

### Order Management Console

File: `admin/order.php`

Features:

- Monitor orders across all payment methods.
- Change order statuses.
- Verify Bakong payments.
- Review transaction information.

### Sales Analytics Engine

File: `admin/reports.php`

Features:

- Gross revenue aggregation.
- Completed order counts.
- Total units sold.
- Top-performing products.
- Product revenue analysis.

Date filters:

- Today.
- Last 7 Days.
- Month-to-Date.
- Year-to-Date.
- Custom Date Range.

### CSV Reporting

File: `admin/reports-csv.php`

Supports exporting sales analytics and reports into CSV format.

### Dynamic System Settings

File: `admin/settings.php`

Administrators can configure:

- Bakong Merchant ID.
- API Bearer Token.
- Sandbox / Production environment.
- QR expiration time.
- USD-to-KHR exchange rate.
- SEO settings.

---

# 7. Bakong KHQR Payment Engine Deep-Dive

## 7.1 Overview

The NBC Bakong KHQR integration provides a secure payment verification and settlement pipeline.

The payment engine supports:

- Dynamic KHQR generation.
- MD5 transaction hash generation.
- NBC Bakong API verification.
- Client-side payment polling.
- Webhook processing.
- Manual administrator verification.
- Duplicate transaction prevention.
- Atomic database settlement.

## 7.2 Payment Sequence Workflow

```
Customer
   |
   v
Select Bakong KHQR Payment
   |
   v
Create Pending Order
   |
   v
Generate Dynamic KHQR
   |
   v
Display QR Code
   |
   v
Customer Scans QR
   |
   v
Customer Completes Payment
   |
   v
Payment Verification
   |
   +----------------------------+
   |                            |
   v                            v
AJAX Polling                Webhook
   |                            |
   +-------------+--------------+
                 |
                 v
       verify_bakong_payment()
                 |
                 v
       Validate Transaction
                 |
          +------+------+
          |             |
          v             v
       Invalid        Valid
          |             |
          v             v
     Keep Pending    Atomic Settlement
                        |
                        v
                 Update Payment Status
                        |
                        v
                 Update Product Stock
                        |
                        v
                 Update Coupon Usage
                        |
                        v
                 Clear Shopping Cart
                        |
                        v
                  Payment Completed
```

## 7.3 Seven-Step Security Validation Pipeline

The `verify_bakong_payment()` function performs seven validation checks.

### Step 1: Expiration Boundary Check

Checks the current server timestamp against:

`tbl_bakong_transaction.expires_at`

Transactions exceeding the configured expiration period are marked as `EXPIRED`.

Default expiration: 15 minutes.

### Step 2: Cryptographic MD5 Query

Connects to the NBC Bakong API using the configured Bearer Token.

API endpoints:

Production:\
`https://api-bakong.nbc.gov.kh`

Sandbox:\
SIT testing environment.

Retrieves transaction information using the EMVCo MD5 hash.

### Step 3: Destination Account Integrity

Validates:

`data.toAccountId`

The destination account must exactly match the store's registered Bakong Account ID.

Example:

`rathanychoeur@bkrt`

Prevents payments from being accepted when transferred to an unauthorized destination account.

### Step 4: Currency Integrity Validation

Checks whether the transaction currency matches the expected order currency.

Supported currencies:

- USD
- KHR

Cross-currency substitutions are rejected.

### Step 5: Exact Amount Verification

Compares the actual payment amount against the expected order total.

Floating-point tolerance:

`< 0.009`

Partial or insufficient payments are rejected.

### Step 6: Anti-Replay Hash Uniqueness

Checks `tbl_bakong_transaction` for previously used NBC transaction hashes.

If a transaction hash has already been associated with another order, the verification process is aborted.

This prevents transaction reuse attacks.

### Step 7: Atomic Database Settlement

Uses database transactions:

- `beginTransaction()`
- `commit()`
- `rollBack()`

Settlement operations:

1. Updates `tbl_bakong_transaction.payment_status = 'PAID'`.
2. Stores the raw NBC response payload.
3. Updates `tbl_payment.payment_status = 'Completed'`.
4. Sets `tbl_payment.txnid = hash`.
5. Decrements product stock using `GREATEST(0, p_qty - qty)`.
6. Increments the coupon redemption counter in `tbl_coupon`.
7. Clears the active shopping cart session.

All database settlement operations must succeed together or be rolled back.

---

# 8. Database Architecture & Schema (ERD)

## 8.1 Database Overview

Database Name: `ecommerceweb`

Database Engine: MySQL / MariaDB

Storage Engine: InnoDB

Character Encoding: `utf8mb4`

## 8.2 Key Relational Rules & Indexes

### Bakong Transaction Payment ID

Table: `tbl_bakong_transaction`

Column: `payment_id`

Index: `idx_payment_id`

Purpose:

- Unique mapping to `tbl_payment.payment_id`.
- Maintains a one-to-one payment transaction relationship.

### KHQR MD5 Index

Table: `tbl_bakong_transaction`

Column: `khqr_md5`

Index: `idx_khqr_md5`

Purpose:

- Unique MD5 hash identification.
- Fast transaction lookup during payment polling.

### Transaction Hash Index

Table: `tbl_bakong_transaction`

Column: `trx_hash`

Index: `idx_trx_hash`

Purpose:

- Detects duplicate NBC transaction hashes.
- Supports anti-replay validation.

### Order Payment Relationship

Table: `tbl_order`

Column: `payment_id`

Foreign Key:\
`tbl_payment.payment_id`

Purpose:

- Connects individual order line items with payment records.
- Supports order-level transaction tracking.

---

# 9. Security, Authentication & Session Model

## 9.1 Security Architecture

| Security Layer       | Implementation           | Purpose                      |
| -------------------- | ------------------------ | ---------------------------- |
| SQL Injection        | PDO Prepared Statements  | Prevent SQL injection        |
| XSS Protection       | htmlspecialchars()       | Escape HTML output           |
| CSRF Protection      | CSRF_Protect             | Prevent forged requests      |
| Authentication       | PHP Sessions             | Manage user login            |
| Privilege Separation | Customer/Admin Sessions  | Separate access permissions  |
| Payment Integrity    | NBC API Verification     | Verify actual payments       |
| Database Integrity   | ACID Transactions        | Prevent partial settlement   |
| Inventory Management | Automated Stock Rollback | Restore expired reservations |

## 9.2 Session Isolation

Customer session:

`$_SESSION['customer']`

Administrator session:

`$_SESSION['user']`

Each session is used independently for its respective authentication workflow.

## 9.3 Stale Order Garbage Collector

File: `header.php`

The system automatically checks for abandoned pending orders older than 24 hours.

### Cleanup Workflow

1. Identifies records in `tbl_payment`.
2. Filters records where `payment_status = 'Pending'`.
3. Checks whether `payment_date < NOW() - 24 hours`.
4. Retrieves associated order items from `tbl_order`.
5. Restores original product quantities to `tbl_product.p_qty`.
6. Deletes expired records from `tbl_order`.
7. Deletes expired records from `tbl_payment`.

Purpose:

- Prevent permanently reserved inventory.
- Restore available stock.
- Remove abandoned transactions.
- Maintain database consistency.

---

# 10. Operational & Deployment Guide

## 10.1 System Requirements

| Component      | Requirement                    |
| -------------- | ------------------------------ |
| Web Server     | Apache 2.4+ or Nginx           |
| PHP            | 7.4, 8.0, 8.1, or 8.2+         |
| Database       | MySQL 5.7+ / MariaDB 10.3+     |
| Storage Engine | InnoDB                         |
| PHP-FPM        | Required for Nginx deployments |
| HTTPS          | SSL/TLS certificate            |
| mod_rewrite    | Enabled for Apache             |

Recommended PHP Version: **PHP 8.2**

### Mandatory PHP Extensions

- pdo_mysql
- curl
- json
- mbstring
- openssl
- gd

The system supports SVG fallback rendering when GD is unavailable, subject to the QR rendering implementation.

## 10.2 Production Configuration

### Database Configuration

File:

`admin/inc/config.php`

Example:

```
<?php

$dbhost = 'localhost';
$dbname = 'ecommerceweb';
$dbuser = 'your_production_user';
$dbpass = 'your_production_password';

define("BASE_URL", "https://yourdomain.com/");
define("ADMIN_URL", BASE_URL . "admin/");
```

### Bakong Configuration

Bakong settings are managed through:

Admin Panel → Settings → Bakong KHQR Settings

Configuration options:

| Setting       | Example              |
| ------------- | -------------------- |
| Account ID    | rathanychoeur\@bkrt  |
| Environment   | production           |
| Exchange Rate | 4100                 |
| QR Expiration | 15 minutes           |
| API Token     | NBC API Bearer Token |

Environment:

- `production`: Live NBC network.
- `sandbox`: SIT testing environment.

Recommended default exchange rate:

`1 USD = 4,100 KHR`

**Security Note:** Production database passwords and API tokens must be stored securely. Do not commit credentials to GitHub or expose them in public configuration files.

---

# 11. Maintenance & Troubleshooting Runbook

## 11.1 Common Issues

| Symptom                          | Possible Root Cause                                    | Remediation                                     |
| -------------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Bakong QR not rendering          | Missing Composer dependencies or disabled GD extension | Run `composer install` and check PHP extensions |
| Payment stays PENDING after scan | Expired or invalid Bakong API Token                    | Refresh the NBC API Token in Admin Settings     |
| Wrong exchange rate              | Outdated database exchange rate                        | Update `usd_to_khr_rate`                        |
| Customer cannot checkout         | Invalid or empty PHP session                           | Check session storage permissions               |
| Order stuck in manual review     | Network failure between server and NBC                 | Verify payment through the banking portal       |
| Duplicate transaction rejected   | Previously used transaction hash                       | Check transaction records                       |
| Product stock incorrect          | Failed or repeated inventory update                    | Inspect order and stock transaction records     |

## 11.2 Troubleshooting Procedures

### Issue 1: Bakong QR Not Rendering

Possible causes:

- Missing Composer dependencies.
- GD extension disabled.
- QR generation configuration error.

Solution:

```
composer install
```

Check PHP extensions:

```
php -m
```

Verify:

- gd
- curl
- openssl
- json

### Issue 2: Payment Stays PENDING

Possible causes:

- Expired API token.
- Incorrect Bakong Account ID.
- NBC API connection failure.
- Transaction MD5 mismatch.
- Payment has not been completed.

Solution:

1. Open Admin Panel.
2. Navigate to Settings.
3. Check the Bakong API Token.
4. Verify the registered Account ID.
5. Navigate to Orders.
6. Click Check Bakong Status.

### Issue 3: Wrong Exchange Rate

Possible cause:

Outdated `usd_to_khr_rate` value in `tbl_settings`.

Solution:

Update the exchange rate through:

Admin Panel → Settings → Currency Settings

Default example:

`4100 KHR per 1 USD`

### Issue 4: Customer Cannot Checkout

Possible causes:

- Invalid PHP session.
- Empty shopping cart.
- Session storage permission problems.
- Customer authentication issues.

Check PHP session configuration:

```
session.save_path
```

Verify the session directory is writable by the web server.

### Issue 5: Order Stuck in Manual Review

Possible causes:

- NBC API network failure.
- Invalid API response.
- Temporary server connectivity issue.

Solution:

1. Open Admin Panel.
2. Navigate to Orders.
3. Select the affected order.
4. Inspect the payment ID.
5. Verify the transaction through the official banking portal.
6. Use Manual Confirm only after independently confirming that the funds were received.

---

# 12. Conclusion

eCommerceSite-PHP provides a modular eCommerce architecture with a combination of traditional PHP rendering, asynchronous API services, relational database management, and integrated Cambodian Bakong KHQR payments.

The system is designed around the following core objectives:

1. **Scalability:** Modular architecture and separated application layers.
2. **Security:** CSRF protection, PDO prepared statements, session isolation, and transaction validation.
3. **Payment Reliability:** NBC Bakong API verification and anti-replay protection.
4. **Business Flexibility:** Multi-currency support, shipping calculations, and coupon management.
5. **Operational Efficiency:** Administrative dashboards, order management, and sales analytics.
6. **Maintainability:** Organized directory structure, centralized business logic, and technical documentation.

This document serves as the primary engineering reference for system architecture, development, deployment, maintenance, and future enhancements.

---

**Project:** eCommerceSite-PHP\
**Documentation:** System Architecture & Technical Specification\
**Status:** Engineering Wiki\
**Last Updated:** November 2026

**ការណែនាំសម្រាប់ GitHub Wiki:** អ្នកអាចបំបែកឯកសារនេះជាទំព័រតូចៗ ដើម្បីងាយស្រួលគ្រប់គ្រង៖

1. `Home` – Project Overview
2. `System-Architecture` – Architecture Diagram
3. `Technology-Stack` – Technologies
4. `Directory-Structure` – Project Files
5. `Core-Subsystems` – Main Features
6. `Bakong-KHQR-Payment` – Payment Workflow
7. `Database-Design` – Database & ERD
8. `Security-Architecture` – Security
9. `Deployment-Guide` – Installation & Deployment
10. `Troubleshooting` – Maintenance Guide

**ចំណាំផ្នែកបច្ចេកទេស:** មុនដាក់ប្រើជា Production Documentation គួរផ្ទៀងផ្ទាត់ការអះអាងអំពី 100% Prepared Statements, Webhook, Atomic Stock Settlement និង Stock Rollback ជាមួយ Source Code ពិតប្រាកដ។