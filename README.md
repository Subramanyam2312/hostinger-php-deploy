# hostinger-php-deploy

Deploying a plain PHP application to Hostinger shared hosting — no SSH, no Composer on the server, no CI pipeline.

![Deploying a PHP app to Hostinger shared hosting](docs/images/hero.png)

<!-- Replace docs/images/hero.png — see docs/images/README.md for what to capture -->

## Why this exists

Most PHP deployment guides assume a VPS: root access, a shell, Composer, and a CI runner. Shared hosting gives you none of those, and the official host documentation stops at "upload your files." The gap between those two is where a deploy actually fails.

This is the written-down version of deploying a PHP 8.2 application to Hostinger four times. Every gotcha here cost real debugging time on a live domain — the MariaDB syntax that MySQL accepts, the proxy header that turns an HTTPS redirect into a loop, the leftover `.htaccess` that makes every route 404.

## What's covered

- Directory layout that keeps `app/`, `vendor/` and `.env` above the web root
- Creating the database and first admin account **without SSH**, using one-off cron jobs
- MariaDB vs MySQL incompatibilities that only surface at import time
- HTTPS behind Hostinger's TLS-terminating proxy, without a redirect loop
- HSTS rollout that can't lock you out of your own domain
- SMTP setup that survives Gmail's DMARC policy
- Cron scheduling on Premium's 5-minute floor
- Replacing an existing WordPress install on the same domain
- A hardened `.htaccess` for the web root and a separate one that makes uploaded files non-executable
- A pre-launch checklist, including the `.env` exposure check

## Quick start

Nothing to install — this is documentation plus two working config files.

```bash
git clone https://github.com/Subramanyam2312/hostinger-php-deploy.git
```

Copy the examples into your own project:

```bash
cp hostinger-php-deploy/examples/public_html.htaccess  your-project/public/.htaccess
cp hostinger-php-deploy/examples/uploads.htaccess      your-project/public/uploads/.htaccess
cp hostinger-php-deploy/examples/env.example           your-project/.env.example
```

Then work through the guide below in order. Budget about an hour for a first deploy.

---

## 1. Directory layout

**The repository layout is not the deployed layout.** This is the step most first deploys get wrong.

`app/`, `storage/`, `vendor/`, `database/` and `scripts/` must sit **above** the web root. Only the *contents* of `public/` go inside it:

```
~/domains/example.com/
├── app/
├── database/
├── scripts/
├── storage/
├── vendor/
├── .env                 ← never inside public_html
└── public_html/         ← the web root
    ├── index.php
    ├── .htaccess
    ├── assets/
    └── uploads/
```

Have your front controller probe upward for the application directory, so the same code runs locally and on the server with no edit:

```php
// public/index.php
$root = is_dir(__DIR__ . '/../app') ? __DIR__ . '/..' : __DIR__ . '/../..';
```

### Uploading through File Manager

1. Zip the project locally, **excluding** `.git`, `.env` and `node_modules`.
2. hPanel → **Files → File Manager**, go to `~/domains/example.com/`.
3. Upload the zip and extract it there.
4. Move the *contents* of the extracted `public/` into `public_html/`, then delete the empty `public/`.
5. Confirm `public_html/index.php` exists and `public_html/app` does **not**.

### Permissions

| Path | Mode |
|---|---|
| directories | `755` |
| files | `644` |
| `storage/` and everything inside | `775` |
| `public_html/uploads/` | `775` |

`storage/` and `uploads/` must be writable by PHP. Everything else must not be.

### Commit `vendor/`

Composer is not guaranteed to exist on shared hosting. Commit `vendor/` and deploy by file copy. This is the opposite of normal practice and correct here.

---

## 2. PHP configuration

hPanel → **Advanced → PHP Configuration**.

- **Version:** 8.2 or 8.3.
- **Extensions:** `pdo_mysql`, `mbstring`, `gd`, `fileinfo`, `openssl`, `curl`, `json`.

Under **PHP options**:

```ini
upload_max_filesize = 16M
post_max_size       = 20M
memory_limit        = 256M
```

`upload_max_filesize` must exceed your application's own limit, or large uploads fail in the web server before PHP reports a useful error.

---

## 3. Database

hPanel → **Databases → Management**.

1. Create a database. Hostinger prefixes it: `myapp` becomes `u123456789_myapp`.
2. Create a user with a long random password — it is shown once.
3. Assign the user to the database with **All privileges**.

> **`DB_HOST` is `localhost`, not `127.0.0.1`.** The MySQL socket is local; `127.0.0.1` forces a TCP connection that is sometimes refused.

### Hostinger runs MariaDB, not MySQL

If you develop against MySQL 8 locally, some valid migrations will fail on import — and they fail *half way*, leaving some tables created and the rest missing.

Avoid in migrations:

- Expression indexes — `CREATE INDEX ... ON t ((col IS NOT NULL))` is a `#1064` syntax error on MariaDB
- `CHECK` constraints
- `DEFAULT (expression)`

Write dumps with `DROP TABLE IF EXISTS` before every table, so a failed import is recoverable by fixing the cause and importing again.

### Importing

```bash
mysqldump -h127.0.0.1 -uUSER -p \
  --default-character-set=utf8mb4 --single-transaction --no-tablespaces \
  mydb > content.sql
```

`--no-tablespaces` is not cosmetic — without it MySQL 8 prints a `PROCESS privilege` error that looks like a failure but is not.

Then hPanel → **Databases → phpMyAdmin** → select the database → **Import**. If phpMyAdmin rejects the file for size, `gzip content.sql` — it accepts `.sql.gz` directly.

### Creating the first admin without SSH

CLI-only scripts can be run once through hPanel → **Advanced → Cron Jobs**:

```
php /home/uXXXXXXXX/domains/example.com/scripts/create-admin.php --email="you@example.com" --role=admin --password="<a long password>"
```

Set it to run once a couple of minutes out, let it fire, then **delete the cron job** — the command line contains the password and cron logs it. Change the password after first sign-in.

---

## 4. Environment file

`.env` goes in `~/domains/example.com/`, **not** in `public_html`. See [`examples/env.example`](examples/env.example).

Generate an application key:

```bash
php -r "echo bin2hex(random_bytes(32)), PHP_EOL;"
```

**`APP_DEBUG` must be `false`.** With it on, a stack trace on any error hands a visitor your absolute filesystem paths and database name.

---

## 5. SSL and HTTPS

hPanel → **Security → SSL**.

1. Install the free Let's Encrypt certificate for the domain and `www`.
2. Wait for **Active**.
3. Turn on **Force HTTPS**.
4. Confirm the padlock, and that `http://` redirects to `https://`.

### The redirect loop

Hostinger terminates TLS at a proxy, so the request reaches PHP on port 80 with `X-Forwarded-Proto` set. Checking `%{HTTPS}` alone produces an infinite redirect:

```apache
RewriteCond %{HTTP:X-Forwarded-Proto} !https
RewriteCond %{HTTPS} !=on
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

Your canonical host and `APP_URL` must agree on `www` vs non-`www`. If they disagree, you get a loop.

### HSTS, carefully

Only after HTTPS is proven working:

```ini
SECURITY_HSTS=true
SECURITY_HSTS_MAX_AGE=300
```

Leave it at 300 for a week, then raise to `31536000`.

> Enable HSTS before SSL works and browsers refuse to load the site over HTTP for the full `max-age`, with no way to undo it from the server. That is why it starts at five minutes.

---

## 6. Email

**`MAIL_FROM_ADDRESS` must be on your own domain.** Sending "from" a `gmail.com` address through Hostinger's server fails Gmail's DMARC policy and your notifications vanish silently.

**Option A — Hostinger email.** Create `noreply@example.com` under **Emails → Email Accounts**:

```ini
MAIL_HOST=smtp.hostinger.com
MAIL_PORT=587
MAIL_USERNAME=noreply@example.com
MAIL_ENCRYPTION=tls
```

SPF and DKIM are added automatically on a Hostinger-hosted domain. Verify under **Emails → DNS settings**.

**Option B — external SMTP.** Brevo, SMTP2GO and Resend have free tiers that cover contact-form volume, with better deliverability. You must add their SPF and DKIM records yourself.

> If one port silently fails to connect, try the other before assuming the password is wrong. Port 465 with `ssl` is often more reliable on Hostinger than 587 with `tls`.

Log SMTP failures server-side rather than surfacing them to the visitor — then actually read the log when mail goes missing.

---

## 7. Cron jobs

hPanel → **Advanced → Cron Jobs**. Paths must be absolute.

```
*/5 * * * *  php /home/uXXXXXXXX/domains/example.com/scripts/publish-scheduled.php
15 3 * * *   php /home/uXXXXXXXX/domains/example.com/scripts/rebuild-sitemap.php
```

Five minutes is Hostinger's floor on Premium; Business allows one minute.

**Design so cron is a sweeper, not the mechanism.** Shared-hosting cron eventually stops silently. If scheduled publishing also resolves overdue items when a page is read, a dead cron shows up as "late", not "never".

---

## 8. Pre-launch checklist

- [ ] Site loads over HTTPS with a valid certificate
- [ ] `http://` redirects to `https://`, and `www.` redirects to non-`www` (or the reverse, consistently)
- [ ] **`https://example.com/.env` returns 403 or 404 — never file contents**
- [ ] `https://example.com/app/` returns 403 or 404
- [ ] `https://example.com/storage/logs/` returns 403 or 404
- [ ] Sign in to the admin area and change the password
- [ ] Upload an image and confirm it displays
- [ ] Send a test email, then submit the live contact form and confirm that arrives too
- [ ] `/sitemap.xml` and `/robots.txt` load
- [ ] Enable HSTS
- [ ] Run Lighthouse on mobile and record the score

### The `.env` check is not optional

If `https://example.com/.env` shows you the file, **stop and fix the layout immediately** — your database password and application key are public. It means `.env` ended up inside `public_html`. Move it, then rotate both.

---

## 9. Deploying updates

1. Build assets locally
2. Upload changed files — skip `.env`, `storage/`, `public_html/uploads/`
3. Run new migrations, or import the new `.sql` files through phpMyAdmin in filename order
4. Load the site and confirm the error log is quiet

Fingerprint assets with `?v=<mtime>` so a changed file gets a new URL and browsers pick it up despite a long cache header.

---

## Further reading

- [Replacing an existing WordPress site](docs/replacing-wordpress.md)
- [Troubleshooting](docs/troubleshooting.md)

## Configuration reference

| Variable | Purpose | Note |
|---|---|---|
| `APP_ENV` | `production` on the server | |
| `APP_DEBUG` | Error display | **Must be `false` in production** |
| `APP_URL` | Canonical base URL | Must agree with `.htaccess` on `www` |
| `APP_KEY` | 64 hex chars | `bin2hex(random_bytes(32))` |
| `DB_HOST` | Database host | `localhost`, not `127.0.0.1` |
| `DB_DATABASE` | Database name | Includes the `uXXXXXXXX_` prefix |
| `DB_USERNAME` | Database user | Includes the `uXXXXXXXX_` prefix |
| `DB_PASSWORD` | Database password | |
| `MAIL_HOST` | SMTP host | `smtp.hostinger.com` for Option A |
| `MAIL_PORT` | SMTP port | 587/`tls` or 465/`ssl` |
| `MAIL_FROM_ADDRESS` | Sender | Must be on your own domain |
| `SECURITY_HSTS` | HSTS toggle | `false` until HTTPS is proven |
| `SECURITY_HSTS_MAX_AGE` | HSTS lifetime | Start at `300` |

## Stack

Written against PHP 8.2/8.3 on Hostinger shared hosting (Premium and Business), running LiteSpeed with MariaDB. Framework-agnostic — the layout and configuration apply to any PHP application with a `public/` front controller.

## Limitations

- **Hostinger-specific in places.** The hPanel navigation, `smtp.hostinger.com`, the 5-minute cron floor and the LiteSpeed cache behaviour are Hostinger's. The directory layout, `.htaccess` rules and MariaDB notes apply to any LiteSpeed or Apache shared host.
- **Not a zero-downtime deploy.** File-copy deployment means a window where old and new files coexist. Fine for a brochure site or small CMS; not for anything transactional.
- **No rollback mechanism.** Take a backup before deploying; that is the rollback.
- **Assumes a `public/` front controller.** Applications that serve PHP from the web root directly need a different layout.
- **Not verified against Hostinger Cloud or VPS plans**, where you have SSH and none of these workarounds are necessary.
- **Snapshot, not a living spec.** hPanel's navigation changes. Menu paths may drift.

## License

MIT — see [LICENSE](LICENSE).

---

Built by [Subramanyam M N](https://subramanyammn.in).
