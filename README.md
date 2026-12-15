# PerunioUMS

A user management system in object-oriented **PHP 5** with PDO/MySQL. It handles registration with e-mail activation, login, password recovery, user accounts and roles, and lets an administrator decide which permission groups may see which pages. It has a two-step web installer and English/Swedish language files.

![PerunioUMS installer](docs/screenshots/installer.jpg)

- **Status:** finished learning/portfolio project, not maintained (September–October 2017, version 1.0)
- **Runs on:** written for PHP 5 and MySQL; not tested on PHP 7 or 8

## Features

**Users**
- Registration with username/e-mail availability checks and a CAPTCHA (EasyCaptcha)
- Account activation by e-mail link (token), with "resend activation"
- Login/logout, "forgot password" e-mail and password recovery by token
- Account page for changing username, display name, e-mail and password (current password required)
- Passwords hashed with `password_hash` (bcrypt), with a salted, iterated SHA-1 fallback where `password_hash` is missing

**Administration**
- Users: list and manage accounts
- Permissions: create permission groups and assign them to users
- Pages: create custom pages, mark them private and attach permission groups; every page in the database gets its own route automatically
- Configuration: site options stored in the database

**Under the hood**
- Small home-made MVC-style core: `Router`, `Controller`, `Template`, `DB` (PDO), `Container`, `Utils`
- Custom exceptions for 404, unauthorised and internal errors
- HTML e-mail templates sent with PHPMailer 5.2.14
- Language strings in `app/languages/en.php` and `sv.php`

## Tech stack

| | |
|---|---|
| Language | PHP 5 (OOP), SQL |
| Database | MySQL via PDO, table prefix (default `jola_`) |
| Front end | Bootstrap 3, jQuery |
| Libraries (bundled) | PHPMailer 5.2.14, EasyCaptcha (with Bitstream Vera fonts) |

## Architecture

```
index.php                 front controller: defines paths, loads app/init.php, App::run()
app/
  init.php                bootstrap: config, autoloading, session, libraries
  routes.php              built-in routes + one route per custom page from the database
  config/                 database.php (connection), settings.php (time zone)
  classes/core/           Router, Controller base, Template, DB, Container, Obj, Utils
  classes/system/         App, Controller (all page actions), User, Permissions, Pages, Options, Installer
  classes/exceptions/     NotFound, Unauthorized, Internal
  languages/              en, sv
  libs/                   PHPMailer, EasyCaptcha
pages/                    page views: login, register, account, admin_* …
templates/                layout, navbar/footer/flash/captcha elements, e-mail templates, error page
install/                  two-step installer (creates tables, then the admin account)
resources/                CSS and JS (Bootstrap 3, jQuery, application.css/js)
```

**Database** (created by the installer): `options`, `users`, `pages`, `permissions`, `pages_permissions`, `permissions_users`.

**Routes:** `/`, `/login`, `/logout`, `/register`, `/forgot-password`, `/activate-account`, `/resend-activation`, `/recover-password`, `/account`, `/admin_configuration`, `/admin_users`, `/admin_permissions`, `/admin_pages`, plus `/<page-name>` for each custom page.

## Setup

1. Serve the folder with PHP 5. Without URL rewriting, pages are reached as `/index.php/login`; for clean URLs, add a rewrite rule that sends requests to `index.php` with `REWRITE_ENABLED=1` in the query string (the router checks for it). No `.htaccess` is included.
2. Create a MySQL database and set host, port, user, password, database name and table prefix in `app/config/database.php`.
3. Open `/install/` in the browser: step 1 creates the tables, step 2 creates the admin account.
4. Configure outgoing e-mail for PHPMailer so activation and recovery mails can be sent.

## License

GNU General Public License v3.0 (see `LICENSE`). Bundled libraries keep their own licences (PHPMailer: LGPL 2.1).
