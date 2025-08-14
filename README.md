# Asset Management System (AMS-Raisd)

Super-simple, no-framework asset lending app. Plain PHP files, a couple of `inc/*.php` includes, Bootstrap for styling, MariaDB for data, Nginx for serving.

* **PHP:** 8.4 (no MVC, no composer)
* **DB:** MariaDB 11.4
* **UI:** Bootstrap 5.3 (CDN)
* **Server:** Nginx 1.28 + PHP-FPM

---

## 1) File/Folder Layout (flat & simple)

```
/public
  index.php            # redirects to login or dashboard
  login.php            # GET: form, POST: do login
  logout.php

  dashboard.php        # list available assets (+Request buttons)

  request_new.php      # GET: create request form (prefill asset)
  request_store.php    # POST: save request, redirect with message

  my_requests.php      # list user requests (approve/disapprove/print)
  my_returns.php       # list active loans with “Return Asset” button (POST to return_request.php)
  my_history.php       # combined request/return history

  print_approval.php   # printable approval slip (when approved)
  print_disapprove.php # printable disapproval reason

  admin_assets.php     # Admin: add/update/delete assets
  admin_users.php      # Admin: create users (and admins)
  admin_approvals.php  # Admin: approve/disapprove requests (no self-approve)
  admin_inspections.php# Admin: inspect returned assets, close loan

  /assets
    /img               # uploaded pictures
    /css               # optional custom styles
    /js                # optional scripts

/inc
  db.php               # PDO connection
  auth.php             # session, login, guards (requireLogin, requireAdmin)
  flash.php            # session flash messages
  helpers.php          # csrf_token(), redirect(), validate()
  header.php           # <head> + navbar (Bootstrap CDN)
  footer.php           # closing tags + scripts

/sql
  schema.sql
  seed.sql

/config.php            # DB creds, base URL, upload limits
```

> Each page is a plain PHP script: include `inc/auth.php`, check permission, include `inc/header.php`, run a couple of queries, echo HTML.

---

## 2) Minimal Database (copy to `/sql/schema.sql`)

```sql
CREATE TABLE users (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(120) NOT NULL,
  email VARCHAR(190) NOT NULL UNIQUE,
  phone VARCHAR(40),
  employee_id VARCHAR(60),
  password_hash VARCHAR(255) NOT NULL,
  role ENUM('user','admin') NOT NULL DEFAULT 'user',
  is_active TINYINT(1) NOT NULL DEFAULT 1,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE assets (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  asset_code VARCHAR(60) NOT NULL UNIQUE,
  name VARCHAR(160) NOT NULL,
  picture_path VARCHAR(255),
  status ENUM('available','unavailable','retired') NOT NULL DEFAULT 'available',
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE requests (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT UNSIGNED NOT NULL,
  asset_id BIGINT UNSIGNED NOT NULL,
  reason TEXT,
  expected_return_date DATE,
  status ENUM('pending','approved','disapproved','borrowed','returned','cancelled') NOT NULL DEFAULT 'pending',
  approver_id BIGINT UNSIGNED,
  disapprove_reason TEXT,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  approval_at DATETIME,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (asset_id) REFERENCES assets(id),
  FOREIGN KEY (approver_id) REFERENCES users(id)
);

CREATE TABLE loans (
  id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
  request_id BIGINT UNSIGNED NOT NULL UNIQUE,
  borrower_id BIGINT UNSIGNED NOT NULL,
  asset_id BIGINT UNSIGNED NOT NULL,
  date_borrowed DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  due_date DATE,
  status ENUM('active','return_pending','closed') NOT NULL DEFAULT 'active',
  return_request_at DATETIME,
  inspector_id BIGINT UNSIGNED,
  condition_on_return ENUM('excellent','good','fair','poor','damaged'),
  condition_notes TEXT,
  date_returned DATETIME,
  FOREIGN KEY (request_id) REFERENCES requests(id),
  FOREIGN KEY (borrower_id) REFERENCES users(id),
  FOREIGN KEY (asset_id) REFERENCES assets(id),
  FOREIGN KEY (inspector_id) REFERENCES users(id)
);
```

Optional seed (`/sql/seed.sql`): admin@raisd.co/admin123

```sql
INSERT INTO users (name,email,employee_id,phone,password_hash,role)
VALUES ('Admin','admin@raisd.co','A-0001','+60000000000',
        '$2a$10$UGxaffMQOx.He4luQT4Mb.k434Kz2ssD7NGgkGSgwmERPbLTBEZiO','admin');
```

---

## 3) Setup

1. Create DB & user:

   ```bash
   mysql -u root -p
   > CREATE DATABASE asset_mgmt CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   > CREATE USER 'asset_user'@'%' IDENTIFIED BY 'CHANGE_ME';
   > GRANT ALL ON asset_mgmt.* TO 'asset_user'@'%';
   > FLUSH PRIVILEGES;
   ```
2. Import schema (+seed if you want):

   ```bash
   mysql -u asset_user -p asset_mgmt < sql/schema.sql
   mysql -u asset_user -p asset_mgmt < sql/seed.sql
   ```
3. Edit `config.php`:

   ```php
   <?php
   return [
     'db_dsn' => 'mysql:host=127.0.0.1;dbname=asset_mgmt;charset=utf8mb4',
     'db_user' => 'asset_user',
     'db_pass' => 'CHANGE_ME',
     'base_url' => '/', // adjust if app not in web root
     'session_name' => 'asset_sess',
     'upload_dir' => __DIR__ . '/public/assets/img',
   ];
   ```
4. Nginx (basic):

   ```
   server {
     listen 80;
     server_name your-domain.example;
     root /var/www/asset-app/public;
     index index.php;

     location / {
       try_files $uri $uri/ /index.php?$query_string;
     }
     location ~ \.php$ {
       include fastcgi_params;
       fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
       fastcgi_pass unix:/run/php/php8.4-fpm.sock;
     }
     client_max_body_size 10m;
   }
   ```

---

## 4) Page Responsibilities (what each script does)

* `login.php`

  * GET: show email/password.
  * POST: verify via `password_verify()`, set `$_SESSION['uid']`, `$_SESSION['role']`, redirect to `dashboard.php`.

* `dashboard.php`

  * Query available assets (`status='available'`).
  * Show cards (pic, name, code, availability badge) + **Request** button ➜ link to `request_new.php?asset_id=...`.

* `request_new.php`

  * GET: show form with auto-filled asset; user fills name, id, email, phone, reason, expected return date.
  * POST goes to `request_store.php`.

* `request_store.php`

  * Validate CSRF + inputs; insert into `requests (pending)`.
  * Flash: “Your request has been sent, Admin will review your request.”
  * Redirect `dashboard.php`.

* `my_requests.php`

  * List: Asset, Asset ID, Date Request, Date to Return, Status.
  * If **disapproved**: **Print Reason** ➜ `print_disapprove.php?id=...`.
  * If **approved**: **Print Approval** ➜ `print_approval.php?id=...`.

* `my_returns.php`

  * Table of active loans: Asset, Asset ID, Borrowed, Due, Status, Condition.
  * **Return Asset** (POST to `return_request.php`): set loan `status='return_pending'`, disable button, flash: “Admin will inspect asset condition.”

* `my_history.php`

  * Combined requests & closed loans.

* `admin_assets.php` *(admin only)*

  * CRUD assets (simple forms + `?action=add|edit|delete`).

* `admin_users.php` *(admin only)*

  * Create users/admins (set role). Reset passwords.

* `admin_approvals.php` *(admin only)*

  * List `requests.status='pending'`.
  * Approve ➜ set `approver_id`, `approval_at`, `status='approved'`, create `loans.active` record (and optionally mark asset unavailable).
  * Disapprove ➜ set `status='disapproved'` + `disapprove_reason`.
  * **Block self-approve**: if `requests.user_id == $_SESSION['uid']` ➜ deny.

* `admin_inspections.php` *(admin only)*

  * Show `loans.status='return_pending'`.
  * Form: condition + notes; set `status='closed'`, `date_returned`, mark request `returned`, update asset `status='available'`.

* `print_approval.php` / `print_disapprove.php`

  * Simple HTML with Bootstrap print styles.

---

## 5) Includes (tiny helpers)

* `inc/db.php`

  ```php
  <?php
  $cfg = require __DIR__ . '/../config.php';
  $pdo = new PDO($cfg['db_dsn'], $cfg['db_user'], $cfg['db_pass'], [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
  ]);
  ```
* `inc/auth.php`

  ```php
  <?php
  session_name((require __DIR__.'/../config.php')['session_name']);
  session_start();
  function requireLogin(){ if(empty($_SESSION['uid'])) { header('Location: /login.php'); exit; } }
  function requireAdmin(){ requireLogin(); if(($_SESSION['role'] ?? '')!=='admin'){ http_response_code(403); exit('Forbidden'); } }
  ```
* `inc/flash.php`

  ```php
  <?php
  function flash($key,$msg=null){ if($msg!==null){ $_SESSION['flash'][$key]=$msg; return; }
    $v=$_SESSION['flash'][$key]??null; unset($_SESSION['flash'][$key]); return $v; }
  ```
* `inc/helpers.php`

  ```php
  <?php
  function csrf_token(){ if(empty($_SESSION['csrf'])) $_SESSION['csrf']=bin2hex(random_bytes(16)); return $_SESSION['csrf']; }
  function csrf_check(){ if(($_POST['csrf']??'')!==($_SESSION['csrf']??'')) { http_response_code(419); exit('CSRF'); } }
  function redirect($to){ header("Location: $to"); exit; }
  ```

In forms:

```html
<input type="hidden" name="csrf" value="<?=htmlspecialchars(csrf_token())?>">
```

---

## 6) UI Behavior (Bootstrap 5.3)

* Use CDN in `inc/header.php`.
* Use **badges** for statuses, **toasts/alerts** for flash messages, **tables** for lists.
* On submit actions, redirect-with-flash (no AJAX needed).

---

## 7) Security Basics

* Always `csrf_check()` on POST.
* Always use prepared statements (`$pdo->prepare(...)`).
* Validate inputs (email/phone/date).
* Use `password_hash()` (Argon2id) & `password_verify()`.
* Limit uploads (MIME/size), randomize filenames.
* Role checks on every admin page.
* Deny **self-approval** in `admin_approvals.php`.

---

## 8) Simple Workflow (mapped to pages)

**User**

* Login → Dashboard (assets) → Request → “Sent” → My Requests →
  Approved? print approval → Borrowed → My Returns → Return Asset → Pending → Admin inspects → History.

**Admin**

* Login → Admin Approvals (approve/disapprove; no self-approve) → Admin Inspections (close returns, set condition) → Assets/Users management → History via queries.

---

## 9) Quick Dev Run (optional)

Local only:

```bash
php -S 127.0.0.1:8080 -t public
```

(Production uses Nginx + PHP-FPM as above.)

---

## 10) Notes

* Keep it **procedural + includes**. Each page = small script with 1–2 queries.
* If you need auditing later, add a simple `audit_logs` table and insert on approve/inspect.
