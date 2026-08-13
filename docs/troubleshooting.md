# Troubleshooting

## 500 error, blank page

Read `storage/logs/php-error.log`. If it is empty, PHP could not write there — check that `storage/` is `775`.

Set `APP_DEBUG=true` briefly to see the error on screen, then **set it back to `false`**. Leaving it on exposes your filesystem paths and database name to any visitor who triggers an error.

## "Application directory not found"

`index.php` cannot locate `app/`. The directory layout is wrong — `app/` must be a *sibling* of `public_html`, not inside it.

```
~/domains/example.com/
├── app/            ← here
└── public_html/
    └── app/        ← not here
```

## Database connection failed

- `DB_HOST` should be `localhost`, not `127.0.0.1`.
- The database name and username both include the `uXXXXXXXX_` prefix Hostinger adds.
- Confirm the user is assigned to the database with **All privileges** in hPanel → Databases → Management.

## Redirect loop

`APP_URL` disagrees with the canonical host in `.htaccess` — one says `www`, the other does not. Make them match.

If that is already consistent, the cause is checking `%{HTTPS}` alone in your rewrite rules. Hostinger terminates TLS at a proxy, so the request reaches Apache on port 80 with `X-Forwarded-Proto: https` set. You must check both:

```apache
RewriteCond %{HTTP:X-Forwarded-Proto} !https
RewriteCond %{HTTPS} !=on
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

## Every page 404s after replacing a WordPress site

A leftover WordPress `.htaccess` in `public_html` is swallowing every route with its own rewrite rules. Delete it and upload yours. See [replacing-wordpress.md](replacing-wordpress.md).

## The old site is still showing after you deleted its files

LiteSpeed is serving it from cache. hPanel → **Advanced → LiteSpeed Cache Manager → Purge all**.

Check with `curl -I https://example.com` — an `x-litespeed-cache: hit` header confirms it.

## SQL import fails half way

You are importing a MySQL 8 dump into MariaDB. Look for `#1064` syntax errors on:

- Expression indexes — `CREATE INDEX ... ON t ((col IS NOT NULL))`
- `CHECK` constraints
- `DEFAULT (expression)`

Rewrite those migrations and import again. If your dump has `DROP TABLE IF EXISTS` before every table, re-importing cleans up whatever the partial run left behind.

## `mysqldump` prints a PROCESS privilege error

Add `--no-tablespaces`. The error looks like a failure but the dump is usually fine without it — with the flag it doesn't appear at all.

## phpMyAdmin rejects the .sql file as too large

`gzip content.sql` and upload the `.sql.gz`. phpMyAdmin accepts it directly.

## Images upload but do not display

`public_html/uploads/` is not writable (needs `775`), or its `.htaccess` was lost in the upload. That file must exist — it is what stops an uploaded file from ever executing.

## Email silently vanishes

- **Check `MAIL_FROM_ADDRESS` is on your own domain.** A `gmail.com` sender through Hostinger's SMTP fails DMARC and is dropped without a bounce.
- Try the other port/encryption pair — 465/`ssl` and 587/`tls` both work, but one often fails silently where the other connects.
- Read your error log. Mailers typically log the SMTP failure and deliberately do not surface it to the visitor, so "nothing happened" is what a failure looks like from the front end.

## Scheduled tasks never run

- Cron paths must be absolute, including the PHP binary.
- Premium plans have a 5-minute floor; Business allows one minute.
- Shared-hosting cron stops silently and eventually. Design so scheduled work also resolves lazily on read — then a dead cron shows up as "late", not "never".

## `https://example.com/.env` returns the file contents

**Stop and fix this immediately.** Your database password and application key are public.

`.env` ended up inside `public_html` instead of one level above it. Move it, then rotate both the database password and `APP_KEY` — assume they are compromised.
