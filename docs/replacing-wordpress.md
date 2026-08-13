# Replacing an existing WordPress site on the same domain

Deploying onto a domain that already serves WordPress is the common case for a rebuild, and it fails in ways a fresh domain does not. WordPress leaves files behind that actively fight the new site.

## 1. Back it up first

Even though you are replacing it: hPanel → **Files → Backups → Create backup**, or download `public_html` as a zip through File Manager.

Five minutes of insurance against "actually, that page did matter."

## 2. Clear the web root completely

In File Manager, inside `public_html`, delete:

```
wp-admin/      wp-includes/     wp-content/
wp-config.php  wp-config-sample.php
index.php      .htaccess        xmlrpc.php
wp-*.php       readme.html      license.txt
sitemap*.xml   sitemap*.xsl
```

Select-all-and-delete is fine. `public_html` should end up **empty** before you upload.

> **Do not skip `.htaccess`.** A leftover WordPress `.htaccess` contains WordPress's own rewrite rules and will swallow every route in your new app. It is the single most common cause of "every page 404s" after a swap.

## 3. Leave the old database alone for now

It costs nothing and it is your fallback if you decide to restore. Delete it once the new site has been live and correct for a week.

## 4. Purge the LiteSpeed cache

**This is the step people miss.** The old site is still being served from cache, so visitors keep seeing WordPress pages after the files are gone.

hPanel → **Advanced → LiteSpeed Cache Manager → Purge all**, or Websites → Manage → Cache.

Verify with:

```bash
curl -I https://example.com
```

An `x-litespeed-cache: hit` header means you are still being served the cached old site.

## 5. Check what is already configured

If the domain has been live under WordPress, several deployment steps are likely already done. Check before redoing them:

| | Where to check |
|---|---|
| SSL certificate | hPanel → Security → SSL |
| Force HTTPS | hPanel → Security → SSL |
| www → non-www redirect | Test with `curl -I` |
| PHP version | hPanel → Advanced → PHP Configuration |

A domain that has been running WordPress on HTTPS usually has a valid Let's Encrypt certificate and Force HTTPS already on — which means you can skip most of the SSL step and, because HTTPS is already proven, enable HSTS sooner than you would on a fresh domain.

## 6. Handle the SEO fallout

- **Resubmit the sitemap.** WordPress SEO plugins advertise `/sitemap_index.xml` in `robots.txt`; your app probably serves `/sitemap.xml`. If your app generates both files they correct themselves, but tell Google Search Console about the new one.
- **Expect a ranking wobble.** URLs change, so indexed WordPress pages will 404 for a while.
- **Redirect the pages that mattered.** Pull your top pages from Search Console *before* you delete the site, then add 301s in `public_html/.htaccess` for the ones with traffic worth keeping:

```apache
Redirect 301 /old-wordpress-slug /new-slug
```

Leaving them dead throws away every backlink pointing at them.

## 7. Verify the swap

- [ ] `public_html` contains your app's `index.php`, not WordPress's
- [ ] No `.htaccess` from WordPress remains
- [ ] LiteSpeed cache purged and `curl -I` no longer shows a stale hit
- [ ] `https://example.com/wp-admin` returns 404 or 403
- [ ] `https://example.com/.env` returns 403 or 404
- [ ] Your new sitemap loads and has been resubmitted to Search Console
