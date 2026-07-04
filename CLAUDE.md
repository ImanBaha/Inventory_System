# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Inventory management system built on the official Laravel React starter kit: Laravel 12 + Inertia.js v2 + React 19 (TypeScript) + Tailwind CSS v4 + Vite 6. Domain features: products/categories, sales & purchase orders, customers, suppliers, warehouses, dashboard, and reports. There is no API — everything is server-rendered Inertia pages over web routes.

## Local Environment (Windows + Laragon)

- The project requires **PHP ≥ 8.2**. Use `D:\laragon\bin\php\php-8.3.32-Win32-vs16-x64\php.exe` — the user PATH points there in new terminals. Laragon's bundled PHP 8.1 builds fail `composer install`.
- Composer lives at `D:\laragon\bin\composer\composer.phar`; Node is v18.8 (works, but tooling warns it wants ≥ 18.12).
- Local DB is SQLite at `database/database.sqlite` (`DB_CONNECTION=sqlite` default).
- Seeded login: `test@example.com` / `password`.

## Commands

```bash
composer run dev          # dev stack: php artisan serve + queue:listen + vite (via concurrently)
composer run dev:ssr      # SSR variant (builds first; adds pail logs + inertia:start-ssr)
composer run test         # config:clear + php artisan test
php artisan test --filter=test_name   # run a single test
php artisan migrate:fresh --seed      # rebuild DB with sample data

npm run build             # vite production build
npm run build:ssr         # vite build && vite build --ssr
npm run lint              # eslint . --fix
npm run format            # prettier --write resources/
npm run format:check
npm run types             # tsc --noEmit (no dedicated typecheck in CI — run manually)
vendor/bin/pint           # PHP formatter, Laravel preset (CI runs it)
```

Tests run PHPUnit 11 against **in-memory SQLite** (forced by `phpunit.xml` env: sqlite/`:memory:`, array/sync drivers). CI (`.github/workflows/`): `lint.yml` runs pint + prettier + eslint; `tests.yml` builds frontend then runs phpunit on PHP 8.4 / Node 22. Both trigger on push/PR to `main` and `develop`.

## Architecture

### Backend: thin controllers, no service layer

All domain logic lives directly in `app/Http/Controllers` — there are no Services, Actions, Observers, or domain events/FormRequests (the only `Event::listen` calls are mail-logging listeners in `app/Providers/MailEventServiceProvider.php`; the only FormRequests are auth/settings boilerplate). The pattern to follow: inline `$request->validate()`, then `DB::transaction()` for multi-write operations, then `redirect()->route(...)->with('success'|'error', $message)`.

Routes (`routes/web.php`, with `settings.php` and `auth.php` required at the bottom) are hand-registered verb-by-verb — `Route::resource` is never used and no entity has a `show` route. Everything except `/` sits in one `middleware(['auth'])` group. There is **no authorization layer**: no roles, no admin flag, no Gates/Policies anywhere — every authenticated user has full access to all features. Route name prefixes: `inventory.products.*`, `inventory.categories.*`, `orders.sales.*`, `orders.purchase.*`, `reports.*`, flat `customers.*`. The orders index is named `orders.list` at `/orders/list`.

### Domain model

Single `orders` table for both order kinds, distinguished by `type` enum (`sale` | `purchase`): sales link `customer_id`, purchases link `supplier_id` (both nullable, `set null` on delete — nothing at DB level enforces a sale has a customer). `order_items` links to orders and products (both `cascade` on delete). Products belong to a Category and a Warehouse (both FKs cascade).

- Order numbers: `SO-{YYYY}-{NNNN}` / `PO-{YYYY}-{NNNN}`, generated in `OrderController` by counting existing orders of that type (`Order::where('type', X)->count() + 1`). This collides after deletions and under concurrency, and never resets per year.
- Status enum in DB: `pending, confirmed, shipped, delivered, cancelled`. **Bug**: purchase-order update validation accepts `received`, which is not in the DB enum.
- Column names that differ from what you might guess: `stock_quantity` / `min_stock_level` on products (not quantity/min_quantity), `tax_amount` on orders (not tax), `total_price` on order_items.
- Field mapping quirk: order forms send line items with a `total` key, which controllers map to the `total_price` column; `OrderController::edit()` maps it back by copying each item's stored `total_price` into an appended `total` attribute (no recalculation). Keep this mapping when touching order forms.
- `Order` has two identical relations: `items()` and `orderItems()` (backward compatibility) — prefer `items()`.
- Order `update()` replaces line items wholesale: `items()->delete()` then re-create from the payload.

### Critical domain facts

- **Orders never mutate stock.** No code path increments/decrements `Product.stock_quantity` when orders are created, updated, delivered, or deleted. Stock is only set manually through the product form. Low-stock and inventory-value reports are therefore only as accurate as manual edits. `ReportController::stockMovement()` is an acknowledged placeholder: no stock-movements table exists, so it just renders the latest 50 orders (via the legacy `orderItems` relation) as pseudo-movements.
- **Totals are trusted from the client.** `subtotal`/`tax_amount`/`total` and per-item totals are computed in React and only validated as `numeric|min:0` — the server never recomputes them.
- Suppliers and Warehouses are **read-only** in the app: only `index()` methods and GET routes exist. They can only be created via seeders.
- `ProductController::destroy` has no in-use guard, so deleting a product cascades away its historical `order_items` (Category and Customer destroy methods do guard against this).

### Frontend: Inertia + React conventions

- Page resolution: `Inertia::render('orders/sales/create')` maps 1:1 to `resources/js/pages/orders/sales/create.tsx` (lowercase kebab-case paths, resolved in `resources/js/app.tsx`). A new render name requires a matching page file.
- Every app page follows the same skeleton: `const breadcrumbs: BreadcrumbItem[]` at module top, default-export the component, wrap in `<AppLayout breadcrumbs={breadcrumbs}>`, `<Head title="...">` as first child. Auth pages use `<AuthLayout title description>`; settings pages nest `SettingsLayout` inside `AppLayout`.
- Pages always import via the `@/` alias (`@/components/ui/button`, `@/layouts/app-layout`, `@/types`); a few starter components (app-header, app-sidebar, app-logo) import sibling files relatively, but new code should use `@/`. Shared TS types live in `resources/js/types/index.d.ts`; page-specific prop interfaces are declared inline in each page file.
- `route()` (Ziggy) is a **global** — no import needed (declared in `resources/js/types/global.d.ts`, injected by the `@routes` Blade directive). Forms use Inertia `useForm` posting to `route('resource.action')`; deletes use `router.delete(route(...))`. Breadcrumbs (all pages) and domain-page navigation `<Link>`s, by contrast, hardcode URL strings (e.g. `href="/customers/create"`), so renaming a Laravel route silently breaks them; starter-kit navigation (welcome page, auth links, user menu) uses `route()` like the forms do.
- UI primitives are shadcn/ui (Radix) in `resources/js/components/ui/`; composite components go in `resources/js/components/`; merge classes with `cn()` from `@/lib/utils`. Note: many domain pages (customers, products index) instead use raw Tailwind-styled HTML with hardcoded light-mode colors (`bg-white`, `text-gray-900`) that ignore dark mode — auth/settings pages use the primitives properly. Two styles coexist.
- Tailwind v4 is CSS-configured in `resources/css/app.css` — there is no `tailwind.config.js` (ignore the stale reference in `components.json`).
- Shared Inertia props (from `app/Http/Middleware/HandleInertiaRequests.php`): `name`, `quote`, `auth.user`, `ziggy`, `sidebarOpen`, plus `errors` (validation errors) inherited from Inertia's base middleware via `parent::share()`. **Flash messages are NOT shared** — controllers flash `success`/`error` to the session, but nothing forwards them to the frontend and nothing reads them, so they silently vanish. Sonner's `<Toaster>` is mounted via `ToastProvider` in `app-layout.tsx` (not in auth layout); the only toast actually fired is a hardcoded one on the dashboard. To make flash→toast work, share `flash` in `HandleInertiaRequests::share()` and read it in a layout effect.

### Mail: custom Brevo transport

Mail is sent through a hand-rolled Symfony transport (`app/Mail/BrevoTransport.php`) that calls the Brevo HTTP API directly with Guzzle, registered by `app/Providers/BrevoServiceProvider.php` and keyed by `BREVO_API_KEY` (`config/services.php`; not in `.env.example`). The `getbrevo/brevo-php`, `mailgun/mailgun-php`, and `sendgrid/sendgrid` composer packages are **never imported anywhere** — dead dependencies. Watch out: `.env.example` sets `MAIL_MAILER=log`, but `config/mail.php` falls back to `brevo` when the env var is absent.

Email verification is deliberately dormant (commit 476c631): `User` no longer implements `MustVerifyEmail` (commented out) and no route uses the `verified` middleware, but all verification routes, controllers, and the `BrevoVerifyEmail`/`MailgunVerifyEmail` notifications remain as dead code.

## Testing

Existing tests are entirely starter-kit defaults (auth, dashboard access, settings) — **zero coverage of inventory features**. All test classes apply `RefreshDatabase` themselves and use PHPUnit class style (`test_snake_case` methods), not Pest.

Only `UserFactory` exists. None of the seven inventory models (Category, Supplier, Customer, Warehouse, Product, Order, OrderItem) have factories — feature tests for them must create rows manually (Product requires a valid `category_id` and `warehouse_id`; `warehouses.address` is NOT nullable) or add factories first.

Seeders (`php artisan db:seed`) create: 1 test user, 5 categories, 3 suppliers, 3 customers, 2 warehouses, 3 products (one seeded below its min stock level to demo low-stock), and 2 sale + 2 purchase orders.
