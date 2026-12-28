# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

PPC / **Prempracha** e-commerce shop. Laravel 9 (PHP 8.1) storefront + admin.

- **Stack:** Laravel 9, Livewire 2, Filament 2 (admin), Vite + Tailwind (front-end), Blade views.
- **Payments:** KBank + credit card, handled in `app/Http/Controllers/kCheckoutController.php`.
- **Live site:** https://shop-prempracha.com

## Local development (Windows + XAMPP)

- DB engine: XAMPP **MariaDB** on `127.0.0.1:3306`, user `root`, empty password.
- **Local database is `db_nov3`** (set in `.env` as `DB_DATABASE=db_nov3`). It holds the real working data and matches the app schema.
- First-time setup: `composer install`, copy `.env.example` → `.env`, `php artisan key:generate`, `npm install`.
- Run: `npm run dev` (terminal 1, Vite) + `php artisan serve` (terminal 2) → http://localhost:8000
- The app queries the DB **at boot** (`AppServiceProvider` runs `select distinct collection from p_products`), so `.env` DB config must be valid or *every* `artisan` command fails.

### ⚠️ Do NOT run `php artisan migrate` locally
Several migrations show as "Pending" (`banners`, `p_collections`, `product_uploads`, `announcements`) but those tables **already exist** in `db_nov3` with real data. Running migrate risks "table already exists" errors or data loss. The app runs fine without them.

## Deployment (git push-to-deploy)

Two git remotes:
- `origin` → GitHub (`github.com/BR-64/ppc-test.git`) — backup/history only, does **not** deploy.
- `live` → `ssh://root@27.254.144.62/var/www/ourrepos/ourapp` — a **bare repo on the server** that deploys.

Deploy = **`git push live adminv2`** (or `git push live HEAD` while on `adminv2`).
The bare repo's `post-receive` hook runs:
`git --work-tree=/var/www/ourapp --git-dir=/var/www/ourrepos/ourapp checkout adminv2 -f`

**Key facts:**
- The hook **only** checks out the `adminv2` branch. Pushing any other branch to `live` does nothing to the site.
- A bare `git push` goes to `origin` (GitHub), **not** the server — it does NOT deploy.
- The hook copies **tracked files only**. New/untracked files (e.g. images) must be committed first, or they won't deploy.
- The hook does **NOT** run build steps. Depending on the change, SSH into `/var/www/ourapp` and also run:
  - New composer packages → `composer install --no-dev`
  - Front-end asset changes (Vite CSS/JS) → `npm install && npm run build` (hook won't rebuild `public/build`)
  - DB schema changes → `php artisan migrate` (against **prod** DB)
  - Cached config/routes/views → `php artisan config:clear && route:clear && view:clear`

## Server

- Host: `root@27.254.144.62` (Ubuntu, hostname `smoootsv1`), key-based SSH (no password).
- On this dev PC the server key is `~/.ssh/id_ed25519_ppc` (no passphrase), selected for this host in `~/.ssh/config`. The older `~/.ssh/id_ed25519` has a forgotten passphrase and is unusable.
- Web root: `/var/www/ourapp/public`, served by **nginx** (port 80 only; **Cloudflare** in front terminates HTTPS) → PHP 8.1-FPM. Site config: `/etc/nginx/sites-available/mysite`.
- **Production database is `db_22oct`** (different from local `db_nov3`). Never assume a migration run locally has run on prod — check separately.

## Product images (ERP image proxy)

Product photos live on the ERP server (`http://1.1.220.113:7000/Images/items/<item_code>/04_<item_code>.JPG`, plain HTTP). The site serves them through its own domain:

`https://shop-prempracha.com/erp-img/items/<item_code>/04_<item_code>.JPG`

Request flow (the ERP server is only contacted when neither cache has a copy):

```
 Visitor's browser
        │  HTTPS   shop-prempracha.com/erp-img/items/…JPG
        ▼
 Cloudflare ─────────────────── has a copy? ──yes──► sends image back
        │  no
        ▼
 VPS 27.254.144.62
 nginx  location /erp-img/ ──── copy in disk cache? ──yes──► sends image back
 (cache: max 1 GB, 30 days)
        │  no
        │  HTTP   1.1.220.113:7000/Images/items/…JPG
        ▼
 ERP server ─────────────────── original photos (never copied in bulk)
        │
        ▼
 image returns up the chain; nginx and Cloudflare each keep a copy
```

Where the page gets the address:

```
 p_products.item_code = F33AAO2002B427
        │  formula in the generated "image" column
        ▼
 https://shop-prempracha.com/erp-img/items/F33AAO2002B427/04_F33AAO2002B427.JPG
        │
        ▼
 Blade renders it as <img src="…">
```

Uncached images break if the ERP server is unreachable; cached ones keep working.

- **nginx proxy:** `location ^~ /erp-img/` in `/etc/nginx/sites-available/mysite` does `proxy_pass http://1.1.220.113:7000/Images/`. Disk cache zone `erp_img` is defined in `/etc/nginx/conf.d/erp-img-cache.conf` (`/var/cache/nginx/erp_img`, max 1 GB, 30 days). Cloudflare sits in front of the site and caches the images too.
- **The URL is not in the code.** `p_products.image` (also `p_products_new.image`, `p_products_upload.webimage`) is a **STORED GENERATED column** built from `item_code`. It cannot be changed with `UPDATE`; change the formula with `ALTER TABLE ... MODIFY COLUMN image varchar(2000) GENERATED ALWAYS AS (concat(...)) STORED`.
- Both `db_22oct` (prod) and `db_nov3` (local) use the `/erp-img/` formula, so local dev loads images from the live site's proxy.
- **Do not use `images.weserv.nl`** (the old proxy). Since Dec 2026 it refuses to fetch from `1.1.220.113:7000` ("hostname of the origin is unresolvable"). Old table copies (`p_products_old`, `_t1`, `_t2`, `_test2`) still carry the weserv formula and are unused.
- To refresh a changed photo: delete it from `/var/cache/nginx/erp_img` (or clear the folder) and purge it in Cloudflare.

## Conventions

- Local static assets go in `public/` and are referenced with `asset()` (e.g. `asset('css/style3.css')`). Logos live in `public/images/` and are referenced as `asset('images/<file>.png')` (migrated off the old external `smoootstudio.com` URLs).
- Header/nav markup + logo: `resources/views/layouts/navigation.blade.php`.
