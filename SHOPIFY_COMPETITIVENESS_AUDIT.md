# Tujjar Shopify Competitiveness Audit

> **Revision 2 (Nov 2026)** — Rebuilt from a full read of all 24 backend apps, the frontend storefront/dashboard, and a live walkthrough (register → onboarding → store launch; login → full reload). Several claims in Revision 1 were stale or wrong and are corrected in **What Changed in This Revision**. Scores are evidence-based: the redesign is not allowed to mask missing commerce or operational functionality, and real backend code is not marked "stubbed" because the UI is incomplete.
>
> Companion document: `UI_UX_REDESIGN_PLAN.md` (design roadmap and phase checklists).

## Executive Summary

Tujjar is a genuinely functional commerce foundation, not a demo. The parts that matter for a small merchant — multi-tenant auth, RBAC, products/variants/inventory, a real pricing engine (discount → tax → shipping → total), an order state machine, Stripe card checkout with verified webhooks, customer accounts, a theme/template/page system, and a server-rendered bilingual storefront — are implemented in real code, not mocked.

The **frontend is fully redesigned** into a distinctive "Old Sana'a" design language: mudbrick-sienna and gypsum palette, qamariya-glass accents, bilingual-native typography (IBM Plex Sans Arabic + Fraunces/Reem Kufi), first-class dark mode, a shared component kit, ⌘K command palette, a 4-step onboarding wizard, and a full marketing landing page. The storefront is also server-rendered with per-route metadata, canonical URLs, hreflang alternates, Open Graph/Twitter tags, JSON-LD, and working `robots.txt`/`sitemap.xml`.

What is **not** ready is the platform layer around the store:

- **Billing is a facade.** Subscription "checkout" returns the caller's `success_url` without contacting Stripe; plan limits are defined but never enforced; the trial-expiry task is never scheduled.
- **Search is a facade.** The `SearchVectorField` is never populated, "full-text" is trigram similarity over a `pg_trgm` extension no migration creates, ranking boosts are written but never read, and the shopper-facing storefront search bypasses the index entirely.
- **Marketplace install does nothing** but increment a download counter.
- **AI provider keys are stored in plaintext** — the Fernet helpers exist but are never called — and Gemini is selectable but unimplemented.
- **Refunds are bookkeeping-only** — they are marked `succeeded` immediately and never call Stripe.
- **COD and bank transfer are hardcoded available** with no payment, instructions, or reconciliation flow.
- **No returns, no shipping labels, no order-confirmation email** (the task exists but is never invoked).
- **Operations are not production-grade**: nginx has no TLS listener, Sentry has no SDK, there are no backups/monitoring/DR, and a live-looking Redis password plus MinIO default credentials are committed.

**Overall assessment: a strong, visually distinctive alpha with a real commerce core — still not ready for a public paid launch.**

## Overall Scores

| Area | Score / 10 | Δ | Rationale |
|---|---:|---:|---|
| Architecture | 7.0 | ↑ | Real per-domain Django apps, thread-local tenant manager, fail-closed RBAC, commerce/payment service layers, Next.js App Router with server components |
| Code Quality | 6.5 | — | Generally clean and tested; dead code, `except Exception: pass`, hardcoded values, business logic still in some viewsets |
| Scalability | 5.5 | — | Redis cache, Celery, row locks, connection pooling; search not indexed, analytics rollups incomplete, no CDN/image pipeline, N+1 risks |
| Maintainability | 7.0 | ↑ | Design tokens + shared primitives; modular backend; but duplicated constants and unmarked stubs |
| Performance | 6.5 | ↑ | SSR storefront, self-hosted fonts, gzip, cache invalidation; no image optimization/CDN config, heavy serializers |
| Security | 5.5 | ↓ | Real tenant isolation, RBAC, hashed tokens, encrypted 2FA; but committed secrets, plaintext AI keys, no TLS, inert CSP, payment override |
| UX | 7.5 | — | Complete design system, onboarding, ⌘K, dark mode, RTL-correct; checkout polish and some hardcoded English remain |
| SEO | 7.0 | ↑↑↑ | SSR + per-route metadata + canonical + hreflang + OG/Twitter + JSON-LD + robots/sitemap; blog OG stub and no merchant SEO tooling |
| Testing | 5.5 | — | 38 backend test files with an 80% coverage gate, 8 frontend files; no E2E/integration, mypy not run in CI |
| Documentation | 6.0 | — | Audit + redesign docs, inline docstrings; operational runbooks absent |
| Developer Experience | 7.5 | — | Offline builds, codemods, shared nav config, primitives, Docker, CI |
| Product Completeness | 5.5 | ↑ | Commerce core is real; billing, search, marketplace, returns, and ops are the ceiling |

**Overall Shopify parity: ~50%** for SMB store basics. Parity is much lower for platform maturity (billing, marketplace, search quality, operations).

## Shopify Competitiveness

- **Already competitive:** multi-store tenancy, product/variant/inventory CRUD, real quote math (discounts, inclusive/exclusive tax, shipping zones/rates), order state machine with history, Stripe card checkout + verified webhook, customer accounts with wishlist/addresses/reviews, theme engine with deep-merge inheritance and versioning, 5 bilingual templates, 16-section page builder, server-rendered SEO-complete storefront, audit logs, Docker, CI.
- **Partially competitive:** orders/fulfillment (no labels/returns), analytics (real summary, incomplete rollups), notifications (in-app real, order email unwired), media (validation good, no transforms/scanning), AI (5 providers, no guardrails), marketplace (browse only).
- **Not competitive / missing:** subscription billing and entitlement enforcement, real search, refunds that move money, COD/bank workflows, returns, shipping labels/carrier rates, multi-currency conversion, merchant SEO tooling, observability, backups/DR, TLS as shipped.

## What Changed in This Revision

These are corrections to Revision 1, each verified in code or live.

| Revision 1 claim | Verified reality | Evidence |
|---|---|---|
| "Analytics summary returns stubbed metrics" | **False.** Summary is real computed SQL, including live traffic-source aggregation. The real gap is the nightly rollup: `total_customers`, `total_searches`, `conversion_rate`, `average_order_value` are never written, and `traffic_sources` is hardcoded `{}` in the task. | `backend/apps/analytics/views.py:47-174`; `backend/apps/analytics/tasks.py:68-83` |
| "Storefront collection filter uses the wrong relation name" | **False.** `collection_set__slug` matches `Collection.products` → `related_name="collection_set"`. The filter works. | `backend/apps/storefront/views.py:275-282`; `backend/apps/products/models.py:82-86` |
| "Product categories are not tenant-scoped on write" (Critical) | **Mostly false.** `category_ids` is re-scoped to the request org in the serializer's `__init__`. The real, narrower gap is that the `store` FK and `Category.parent` are not validated against the org. | `backend/apps/products/serializers.py`; product serializer review |
| "Storefront is client-only and SEO-light" | **False.** Storefront pages are async server components with `generateMetadata`, canonical URLs, `hreflang` alternates, OG/Twitter, and JSON-LD (Product, BreadcrumbList, BlogPosting). `robots.ts` and `sitemap.ts` are real; the backend also serves per-store `robots.txt`/`sitemap.xml`. | `frontend/src/app/[locale]/shop/**`; `frontend/src/app/robots.ts`; `frontend/src/app/sitemap.ts` |
| "Real payment processing is missing" | **Half false.** Card payments are real: Stripe Checkout Session creation, signature-verified webhook, idempotent `mark_order_paid` (tested). COD/bank transfer and refunds are the hollow parts. | `backend/apps/payments/services.py:39-193`; `backend/apps/storefront/views.py:1067-1094` |
| "Taxes and shipping are missing" | **False.** `TaxRate` (inclusive/exclusive, postal→state→country→default priority) and `ShippingZone`/`ShippingRate` are modeled and wired into quotes. Labels/carrier integration are missing. | `backend/apps/commerce/models.py:113-260`; `backend/apps/commerce/services.py:160-248` |
| "Customer portal is missing" | **False.** The storefront has a customer account with orders, wishlist, addresses, and reviews, backed by real per-store JWT customer auth and cart merge on login. | `frontend/src/app/[locale]/shop/[slug]/account/page.tsx`; `backend/apps/customers/storefront_views.py`; `backend/apps/customers/auth_views.py:389-462` |
| "Search is Postgres FTS" | **False.** `SearchVectorField` is never populated; there is no `SearchVector`, `SearchRank`, or `GinIndex`. Ranking is trigram similarity (requiring a `pg_trgm` extension no migration creates) with an `icontains` fallback that returns a constant `0.5` score. The storefront uses plain `icontains`, not the index. | `backend/apps/search/models.py:43`; `backend/apps/search/views.py:45-82`; `backend/apps/storefront/views.py:283-284` |
| "Auth session drops on full reload" | **Fixed and verified live.** Login → full reload → dashboard session intact, zero console errors. The dashboard gates on a hydration flag and re-seeds API tokens on rehydration. | `frontend/src/app/[locale]/(dashboard)/layout.tsx:18-31`; `frontend/src/stores/index.ts:47-61`; live test |
| "16 backend test files, 2 frontend" | **Stale.** 38 backend test files (34 unit + 4 themes/templates suites) and 8 frontend test files; CI enforces an 80% backend coverage gate and runs frontend tests. | `backend/tests/unit/*`, `backend/apps/{themes,templates}/tests/*`, `frontend/src/**/__tests__/*`; `.github/workflows/ci.yml` |
| "Upload validation is extension-based and too weak" | **Outdated.** Uploads now have a 50 MB cap, extension blocklist, MIME allowlist, and optional `python-magic` content sniffing. The remaining weakness is that sniffing silently no-ops if `python-magic` is not installed. | `backend/apps/media/serializers.py:117-168` |
| "Theme versioning is partial" | **Outdated.** Snapshot/version/rollback, export/import, presets, and deep-merge parent inheritance are real and tested. The real gap is that the three signature themes have no seeded homepage section schema. | `backend/apps/themes/models.py:11-99`; `backend/apps/themes/signals.py:658-667`; `backend/apps/themes/tests/` |

## UI/UX Redesign Status

Completed across the frontend (see `UI_UX_REDESIGN_PLAN.md`):

- **Design system** — "Old Sana'a": mudbrick-sienna primary ramp, gypsum canvas, qamariya-glass status colors, warm "Qamariya Night" dark mode, arch/khatam/qamariya motifs. Tokens in `globals.css`; raw Tailwind palette classes swept to semantic tokens.
- **Typography & i18n** — self-hosted IBM Plex Sans Arabic (both scripts) + Fraunces/Reem Kufi display faces; RTL-correct across the dashboard; EN+AR keys for landing/onboarding.
- **Kit** — hand-rolled primitives (Button, Card, Badge, Input/Select/Textarea, Dialog, Toggle, Skeleton, EmptyState, Tooltip, Sheet, Avatar, Breadcrumbs, Pagination, SegmentedControl, Tabs, Dropdown, StatCard + Sparkline, PageHeader, Spinner, CommandPalette).
- **Dashboard shell** — glass topbar (search trigger, notifications, theme/locale toggles), ⌘K palette reaching all pages + live entity search, breadcrumbs on detail pages.
- **Dashboard home** — live StatCards with deltas, AI daily brief (explicit generate, credit-aware), data-driven setup checklist.
- **Auth** — split-screen `AuthShell` with rotating bilingual merchant quotes and qamariya windows.
- **Landing** — hero with qamariya windows, bilingual live demo, feature grid, theme showcase, pricing, CTA.
- **Onboarding** — 4-step wizard (name + live slug check → theme picker → optional first product → launch) with live preview.
- **Builder** — toolbar diet, sienna selection ring, drag motion, empty-canvas pattern, brand swatches, hero arch preset.
- **Storefront chrome** — `.sf-*` class system consuming injected theme vars; no inline styles or JS hover handlers.
- **Themes** — 11 system themes seeded, including Sana'a, Samsarah, Qamariya.

Fixed in this cycle: jsdom sanitizer build breaker (`sanitize-html`), `useSearchParams` Suspense boundaries, self-hosted fonts, pre-paint theme hydration warning, onboarding theme truncation, `set-theme` tenant scoping (`Theme.unscoped`), and the auth reload drop.

Remaining UX gaps: storefront checkout polish (progress rail/success state), full-screen onboarding (currently inside the dashboard shell), some hardcoded English in builder/dashboard, and responsive editing in the builder.

## Feature Status Matrix

| Capability | Status | Completeness | Priority | Next step |
|---|---|---:|---|---|
| Auth, orgs, RBAC | Real | 80% | High | Invite-by-token for new users; fix customer logout; scope custom roles to org |
| Products & variants | Real | 80% | High | Validate `store`/`parent` FKs; metafields; variant matrix UX |
| Collections & categories | Real | 75% | Medium | Rule-based collections; collection SEO fields surfaced |
| Cart | Partial | 60% | High | Server-side guest cart; abandoned-cart recovery |
| Checkout | Real card / hollow COD+bank | 70% | Critical | Order confirmation email; COD/bank instructions & reconciliation |
| Taxes | Real | 70% | High | Filing reports; EU/UK rules; tax-inclusive display audit |
| Shipping | Real rates, no labels | 55% | High | Carrier rates, label purchase, tracking sync |
| Orders & fulfillment | Real core | 60% | Critical | Cancel via state machine; partial fulfillment; returns |
| Payments | Stripe real, refunds fake | 55% | Critical | Stripe refunds; disputes; payout reconciliation |
| Discounts | Real | 70% | Medium | Atomic usage counters; currency scoping |
| Customers | Real portal | 75% | High | Fix logout; loyalty redeem/expire; guest→account claim |
| Media | Real | 65% | Medium | Mandatory magic sniff; virus scan; image transforms |
| Search | Facade | 25% | High | Real FTS/Meilisearch; facets; wire storefront search |
| Analytics | Partial real | 50% | High | Complete rollups; funnel/cohort; schedule beat |
| Themes & builder | Strong | 80% | Medium | Homepage schemas for signature themes; responsive editing |
| Templates | Strong | 80% | Medium | Populate page translations on install |
| Pages | Strong | 80% | Medium | JSON-schema validation; localized sections |
| AI | Partial | 40% | Medium | Encrypt keys; Gemini; failover; cost caps |
| Billing | Facade | 20% | Critical | Stripe subscriptions; enforce limits; schedule trials |
| Marketplace | Skeleton | 20% | Low | Real install, moderation, payouts |
| Webhooks | Real | 70% | Medium | Emit product/review events |
| Notifications | Partial | 50% | High | Wire order confirmation; preferences |
| Storefront | Strong | 80% | High | Server guest cart; ISR; image optimization |
| SEO | Strong | 75% | Medium | Blog OG; merchant SEO tools; sitemap coverage |
| Production ops | Weak | 30% | Critical | TLS, Sentry, backups, monitoring, DR |

## Core Commerce

### What is real

- **Quote engine** — `build_quote` computes subtotal → discount → tax → shipping → total with real models, inclusive/exclusive tax, product-scoped discounts, and free-shipping discounts. `create_order_from_quote` re-validates and creates the order inside a transaction with `select_for_update` row locks, stock decrement, discount usage increment, and denormalized line items.
- **Tax** — `TaxRate` supports postal/state/country/default priority and inclusive (VAT-style) or exclusive tax.
- **Shipping** — `ShippingZone` + `ShippingRate` with country/region matching, free-shipping thresholds, and rate selection in the quote.
- **Discounts** — percentage, fixed, and free-shipping; activity window, global cap, per-customer cap, minimum subtotal, and product scoping.
- **Orders** — explicit transition map, status history, tracking number, internal notes, CSV export, bulk status actions, and webhook emission on status change.
- **Storefront checkout** — server-side price resolution (never trusts client prices), guest or authenticated cart, Stripe Checkout for cards, and owner in-app notification on new orders.

### What is hollow or wrong

- **COD and bank transfer are flags, not workflows.** `/payments/config/` returns `cod: True` and `bank_transfer: True` unconditionally. COD orders are created with pending payment and no collection/reconciliation flow; bank transfer has no instructions, proof upload, or matching.
- **Refunds never touch Stripe.** `create_refund` writes a `SUCCEEDED` refund row, optionally restocks, and updates the order — but never calls `stripe.Refund.create`. The customer is not actually refunded.
- **`Order.cancel()` bypasses the state machine** by assigning `status = "cancelled"` directly instead of calling `transition_status`.
- **Manual payment status override.** `update_payment_status` validates against the enum, but staff can mark an order `paid` without any money received; there is no reconciliation guard.
- **`max_uses` has a TOCTOU race.** Usage is checked in `resolve_discount` and incremented later in `create_order_from_quote`; concurrent checkouts can exceed the cap.
- **`Discount.currency` is ignored** when computing fixed discounts.
- **`build_quote(persistable=...)` is dead code** — documented but never read.
- **No order confirmation email.** `send_order_confirmation_email` exists but is referenced only by tests.
- **No returns/refund requests**, no shipping labels, no carrier rate API, no partial fulfillment, no multi-currency conversion.
- **Guest cart is client-only.** The backend `session_key` field is unused; only authenticated customers get a server cart.

## Billing and Entitlements

This is the single largest launch blocker after operations.

- **Subscription checkout is fake.** `SubscriptionViewSet.checkout` creates a trialing subscription and a $0 draft invoice, then returns the caller's `success_url` as `checkout_url`. It never calls Stripe. Real Stripe code lives in `apps/payments` and is for storefront card payments, not subscriptions.
- **Plan limits are never enforced.** `check_plan_limits` exists but is called only by its own tests. Product, order, storage, and AI-generation caps are not checked anywhere.
- **Trial expiry never runs.** `check_trial_expiry` is a Celery task, but the project has no `CELERY_BEAT_SCHEDULE` and no seeded periodic task. The same is true for analytics rollups.
- **No dunning, proration, tax on subscriptions, invoices, or payment-method charging.**

## Search

Search looks complete (model, Celery indexers, signals, suggestions endpoint) but does not provide full-text search:

- `search_vector` is defined and migrated but never populated. No `SearchVector`, `SearchRank`, or GIN index exists.
- Ranking is `TrigramSimilarity` over title/description with a `0.05` threshold — dependent on `pg_trgm`, which no migration creates.
- The `icontains` fallback returns a constant `0.5` score; `highlight` is the raw title.
- Entity `boost` weights are written by indexers but never read by the search query.
- `SearchQuery` logs only org + query + result count; store, visitor, session, and click fields are never populated.
- Collections and customers are declared entity types but never indexed.
- The shopper-facing storefront search uses `title__icontains | description__icontains` and never consults `SearchIndex`.
- No faceting, typo tolerance beyond trigram, synonyms, or relevance tuning.

## Storefront and SEO

**Strong and substantially better than Revision 1 claimed.**

- The browseable storefront — home, product listing, product detail, collections, CMS pages, and blog — is built from Next.js async server components that fetch the backend JSON API server-side. Cart, checkout, account, and auth are client components, which is normal for interactive flows.
- `generateMetadata` exists for the store layout, home, product listing, product detail, collections, collection detail, pages, blog, and blog post. It emits title templates, descriptions, canonical URLs, `hreflang` en/ar alternates, Open Graph, Twitter cards, and store favicons.
- JSON-LD is emitted for `Product` + `Offer`, `BreadcrumbList`, and `BlogPosting`.
- `robots.ts` disallows dashboard/admin/API/media and points to the sitemap; `sitemap.ts` pulls stores, products, and blog posts from the backend with language alternates. The backend also serves per-store `robots.txt` and `sitemap.xml`.
- Storefront chrome is a cacheable `.sf-*` stylesheet driven by theme CSS variables; the store payload is cached for 300s with real invalidation helpers.

Remaining gaps:

- Blog post `og_image_url` is hardcoded `None` in the backend resolver.
- SEO metadata is resolved in the frontend; the backend exposes fields but has no canonical field.
- No merchant-facing SEO tooling (redirects, bulk meta editing, broken-link reports, alt-text enforcement).
- Sitemap does not include collections or CMS pages.
- No ISR/revalidation strategy beyond fetch caching; no image optimization/CDN configuration.

## Customers and Accounts

Real and complete for the core journey:

- Per-store customer JWT auth (register, login, refresh, me), hashed passwords, cart merge on login, and a storefront account area with orders, wishlist, addresses, and reviews.
- Reviews support moderation (`approve`/`reject`) and public rating summaries/distribution.
- Loyalty points are awarded on delivery (1 point per currency unit) with idempotency; customer stats recalculate from orders.
- Saved carts, wishlists, and default-address handling are real.

Gaps:

- **Customer logout is broken.** `CustomerLogoutView` has no `authentication_classes`, so it falls back to the platform JWT authenticator and rejects customer tokens.
- `redeemed`/`expired` loyalty transaction types exist but no code path creates them.
- Cart merge hardcodes `currency: "USD"`.
- No guest-cart persistence server-side, no account claim flow for guest orders.
- Customer data export/erasure (GDPR) is absent.

## Themes, Templates, Pages

This is the most production-grade part of the platform.

- **Theme engine** — recursive deep-merge inheritance (`get_effective_config`), 11 system themes with presets, install/duplicate/export/import, version snapshots and rollback, and auto-version bump on update. All tested, including 3-level inheritance.
- **Signature themes** — Sana'a, Samsarah, and Qamariya are seeded with full color/typography/spacing/motion/dark-mode configs.
- **Templates** — five fully bilingual EN/AR store templates (fashion, electronics, restaurant, pharmacy, furniture) with pages, navigation, footer, SEO defaults, demo content, and store settings. Install pipeline backs up the store, creates a per-org theme, applies whitelisted settings, recreates pages/demo collections/categories, snapshots a version, and audits the action. Preview/import/export/restore are real.
- **Pages** — JSON `content_schema`, per-locale `translations`, OG/Twitter fields, publish/unpublish, autosave, version history, 16 section types with typed setting schemas, and per-type section limits.

Gaps:

- The three signature themes are absent from `HOMEPAGE_TEMPLATES`, so they seed with `sections_schema={}` (no default homepage sections).
- Template install does not populate `Page.translations`; bilingual page titles/SEO are stored as single strings.
- No JSON-schema validation/versioning for section content beyond the registry.
- Responsive editing in the builder is partial.

## AI

Real provider integrations, half-wired platform features:

- **Present:** OpenAI, Anthropic, Groq, Ollama, and OpenRouter providers; chat with persisted conversations/messages; content and product generation; generation logs; dashboard daily brief.
- **Broken:** Gemini is a selectable choice but has no provider class and is absent from `PROVIDER_MAP` — selecting it raises "Unknown provider".
- **Security:** `set_api_key`/`get_api_key` (Fernet encryption) are never called; the serializer writes `api_key` directly, so keys are stored in plaintext.
- **No failover:** a single provider is chosen (default or first active); no retry/fallback across providers.
- **No cost control:** no budget, quota, spend tracking, or rate limiting on AI calls.
- **Store context is not passed** to chat at the call site even though the service accepts it.
- **Dead code:** `generate_product_ideas`, `analyze_sentiment`, and four `ContentGenerator` helpers are never exposed.
- **No guardrails** for prompt injection, content moderation, or PII.
- LiteLLM and LangChain are declared dependencies but never imported.

## Marketplace

A thin CRUD skeleton:

- Models exist for listings (theme-only), reviews, and paid orders.
- Browsing, filtering, reviews, and "my listings" CRUD work.
- **Install is a no-op**: it increments `download_count` and returns the theme id; it never clones the theme into the buyer's org, records ownership, or grants a license.
- No submit/review/approve/reject moderation endpoint; status is admin-editable only.
- No payment processing for paid listings; `external_payment_id` is never set.
- No app marketplace — themes only.
- No tests directory.

## Platform Foundations

**Auth, tenancy, RBAC, webhooks, and audit are real.**

- Custom email-login user with UUID PK; hashed email-verification and password-reset tokens; 15-minute access / 24-hour rotating refresh tokens with blacklist; lockout after failed attempts; TOTP 2FA with encrypted secret and hashed backup codes; org switching issues fresh tokens.
- `TenantMiddleware` decodes `org_id`, checks org activity with a 60s cache, and stores it in thread-local storage; `TenantManager` scopes every tenant model, with `UnscopedManager` for deliberate cross-org access.
- `TenantViewSet` + `HasOrganizationPermission` are fail-closed: no permission declared → read-only; no org → deny; no accepted membership → deny; owner short-circuits. 26 permissions and 6 system roles are seeded.
- Webhooks: HMAC-SHA256 signing, Celery delivery with retries and delivery records, wildcard subscriptions. Four of seven event types are actually emitted (`order.created`, `order.paid`, `order.status_changed`, `order.refunded`); `product.created`, `product.updated`, and `review.created` are declared but never dispatched.
- Audit: org-scoped `AuditLog` with old/new snapshots, IP, user agent, filters, and broad viewset wiring.

Gaps:

- Org invites require the invitee to already have an account; there is no signed invite link for new users.
- `RoleViewSet.perform_create` never assigns `organization`, so custom roles are created global.
- Blog permissions (`blog.create`, `blog.manage_comments`, `blog.manage_subscribers`) are referenced but never seeded; only owners can use those endpoints.
- Audit logging is hand-wired per viewset; `accept_invite`, `verify-email`, and password-reset mutations are unaudited.
- No OAuth despite `provider`/`provider_id` fields.
- Notifications: in-app notifications are real; order confirmation email is never invoked; no notification preferences.

## Operations and Security

### Verified blockers

- **No TLS as shipped.** `docker/nginx/nginx.conf` has only `listen 80`; `docker-compose.prod.yml` publishes `443:443`, but no server block or certificate volume exists. Production settings enable HSTS and SSL redirect, so a deployment without an external TLS proxy will fail or serve incorrectly.
- **No error tracking.** `.env.example` has an empty `SENTRY_DSN`; there is no `sentry-sdk` dependency, no init code, and no settings integration.
- **No backups, monitoring, or DR.** The `docker/` tree contains only nginx, Postgres init/config, and Redis config. No `pg_dump` job, Prometheus/Grafana, uptime checks, or restore runbook.
- **Committed secrets.** `docker/redis/redis.conf` contains a live-looking `requirepass` value; MinIO access/secret keys default to `minioadmin` in `base.py`.
- **CSP is inert.** `CSP_*` settings are defined but no middleware applies them.
- **CI gaps.** Ruff, format check, ESLint, TypeScript, backend tests with an 80% coverage gate, and frontend tests run. `mypy` is configured but not run in CI; there is no frontend production build, no E2E, and no dependency/security scan.
- **Media sniffing can silently skip.** `python-magic` is optional; on `ImportError` the content check passes.
- **AI keys are plaintext** (see AI).
- **Public storefront endpoints rely on global DRF/nginx throttles**; there are no endpoint-specific abuse or enumeration controls.

### Positive signals

- `SECRET_KEY` is fail-closed; production `ALLOWED_HOSTS` rejects `*`.
- Production enables HSTS, secure cookies, `X-Frame-Options: DENY`, nosniff, referrer policy, and SSL redirect.
- Password-reset/verification tokens are hashed; 2FA secrets are Fernet-encrypted; backup codes are hashed.
- Tenant isolation is centralized and widely adopted; RBAC is fail-closed.
- `sanitize-html` is used for merchant-authored blog content.
- Health check verifies database and cache.
- Nginx has gzip, rate-limit zones, and connection limits.

## Broken or Incomplete Features

| Issue | Location | Severity | Status |
|---|---|---:|---|
| Subscription checkout never calls Stripe; returns `success_url` | `backend/apps/billing/views.py:66-104` | Critical | Open |
| Plan limits defined but never enforced | `backend/apps/billing/views.py:23-43` | Critical | Open |
| Refunds marked `succeeded` without calling Stripe | `backend/apps/commerce/services.py:500-565` | Critical | Open |
| No TLS listener despite 443 mapping | `docker/nginx/nginx.conf`; `docker-compose.prod.yml` | Critical | Open |
| Committed Redis password | `docker/redis/redis.conf` | Critical | Open |
| No backups/monitoring/DR | `docker/` | Critical | Open |
| COD + bank transfer hardcoded available with no workflow | `backend/apps/payments/views.py:29-35` | High | Open |
| Search is a substring/trigram facade; storefront bypasses it | `backend/apps/search/*`; `backend/apps/storefront/views.py:283-284` | High | Open |
| `search_vector` never populated; no `pg_trgm` migration | `backend/apps/search/models.py:43`; `search/views.py:45-56` | High | Open |
| Marketplace install is a counter increment | `backend/apps/marketplace/views.py:39-45` | High | Open |
| AI provider keys stored in plaintext (Fernet helpers uncalled) | `backend/apps/ai/models.py:57-74`; `ai/serializers.py` | High | Open |
| No order confirmation email (`send_order_confirmation_email` never invoked) | `backend/apps/notifications/tasks.py:46` | High | Open |
| Trial-expiry and analytics tasks are never scheduled (no beat schedule) | `backend/apps/billing/tasks.py:13`; `backend/apps/analytics/tasks.py` | High | Open |
| Sentry absent (empty DSN, no SDK) | `backend/.env.example:27` | High | Open |
| MinIO default credentials fallback | `backend/config/settings/base.py:284-285` | High | Open |
| Manual payment-status override can mark unpaid orders paid | `backend/apps/orders/views.py:433-452` | High | Open |
| No returns/refund-request workflow | backend | High | Open |
| `Order.cancel()` bypasses the state machine | `backend/apps/orders/models.py:315-321` | Medium | Open |
| Customer logout rejects customer tokens (missing auth classes) | `backend/apps/customers/auth_views.py:239-250` | Medium | Open |
| Custom roles created without an organization | `backend/apps/organizations/views.py:266-278` | Medium | Open |
| Blog permissions referenced but never seeded | `backend/apps/blog/views.py`; `organizations/signals.py` | Medium | Open |
| Signature themes seed without homepage section schemas | `backend/apps/themes/signals.py:658-667` | Medium | Open |
| Page translations not populated on template install | `backend/apps/templates/views.py:109-306` | Medium | Open |
| Gemini selectable but unimplemented | `backend/apps/ai/services/__init__.py` | Medium | Open |
| `Discount.max_uses` TOCTOU race | `backend/apps/commerce/services.py:98-144,435` | Medium | Open |
| Guest cart is client-only (`session_key` dead) | `backend/apps/commerce` | Medium | Open |
| Blog OG image hardcoded `None` | `backend/apps/storefront/views.py:707` | Low | Open |
| `Discount.currency` ignored | `backend/apps/commerce/models.py:47` | Low | Open |
| `build_quote(persistable=...)` dead parameter | `backend/apps/commerce/services.py:255-266` | Low | Open |
| Media magic sniffing silently skips on `ImportError` | `backend/apps/media/serializers.py:150-166` | Medium | Open |
| CSP settings defined but no middleware | `backend/config/settings/base.py:334-340` | Medium | Open |
| Auth session drops on full reload | dashboard layout / auth store | High | **Fixed** — verified live |
| `set-theme` 404 for system themes | `backend/apps/stores/views.py` | High | **Fixed** — `Theme.unscoped` |
| Onboarding theme picker truncated | `frontend/src/features/onboarding/onboarding-wizard.tsx` | Medium | **Fixed** |

## Testing and CI

- **Backend:** 38 test files (34 under `backend/tests/unit`, plus themes/templates app suites); CI runs `pytest -n auto --cov=apps --cov-fail-under=80`. Commerce math, Stripe webhook idempotency, orders, auth, org switching, search API, storefront API, themes, templates, pages, billing API, webhooks, and audit are covered.
- **Frontend:** 8 test files (API client, helpers, builder hooks, utils, auth/UI stores); CI runs `pnpm test:run`. Local runs fail on Node 20.9 because Vitest 4 requires Node ≥20.12 — a developer-environment issue, not a CI failure. The Next.js production build (80/80 pages) and typecheck were green at last run.
- **Missing:** E2E for register → store → product → checkout → order; integration tests against a real Postgres/Redis/Stripe test mode; visual regression; CI-run `mypy`; frontend production build in CI; dependency and container scanning.

## Launch Readiness

- **Current readiness: 60%**
- **Can it launch today as a paid Shopify alternative?** No.
- **Can it support a private alpha or paid pilot?** Yes, if the pilot uses Stripe card payments and the operator accepts manual billing/ops. The merchant and shopper journeys work end to end.
- **Must-fix blockers before paid onboarding:**
  1. Real subscription billing + entitlement enforcement (or an explicit manual-billing decision).
  2. Stripe refunds that actually move money.
  3. TLS termination, Sentry, backups, monitoring, and a restore runbook.
  4. Remove committed secrets; require MinIO/Redis credentials from the environment.
  5. COD/bank-transfer workflows or remove them from the checkout config.
  6. Real search (FTS/Meilisearch) wired into the storefront.
  7. Order confirmation email + notification preferences.
  8. Returns workflow and shipping labels (or a clearly scoped manual process).
  9. Fix payment-status override and `Order.cancel()` state bypass.
  10. E2E coverage for the money path.

## Prioritized Roadmap

### P0 — before any paid merchant (2–4 weeks)

- Implement Stripe subscription checkout, webhooks, and plan-limit enforcement; schedule trial expiry with Celery beat.
- Implement Stripe refunds and reconcile `Refund` rows with provider state.
- Add TLS termination, Sentry, database backups, uptime monitoring, and a tested restore.
- Rotate and remove committed secrets; enforce MinIO/Redis credentials.
- Wire order confirmation emails and schedule analytics rollups.
- Add E2E tests for checkout (card + COD) and refunds.

### P1 — credible SMB commerce (4–8 weeks)

- Replace search with Postgres FTS (populate `search_vector`, add `pg_trgm`/GIN migrations) or Meilisearch; wire storefront search and facets.
- Returns/refund-request workflow; carrier rates and label purchase; partial fulfillment.
- COD/bank-transfer workflows with instructions, proof upload, and reconciliation — or remove them.
- Fix customer logout, role org scoping, blog permissions, invite-by-token.
- Server-side guest cart and abandoned-cart recovery.
- Merchant SEO tools (redirects, bulk meta, sitemap coverage for collections/pages).
- Media: mandatory magic sniffing, virus scanning, image transforms.

### P2 — differentiation (8–16 weeks)

- Marketplace: real install/licensing, moderation, paid payouts.
- AI: encrypted keys, Gemini, failover, cost caps, store-context injection, guardrails.
- Multi-currency with conversion and currency-aware discounts.
- Analytics: complete rollups, funnels/cohorts, scheduled reports.
- Signature-theme homepage schemas and localized template installs.
- Full i18n sweep, visual regression tests, and performance budgets.

## Final Verdict

Tujjar has crossed the line from "promising prototype" to **a real commerce application with a distinctive identity**. The pricing engine, order lifecycle, Stripe card flow, customer accounts, theme/template system, and server-rendered bilingual storefront are genuine assets. The Old Sana'a redesign is not a coat of paint; it is a coherent, bilingual-native design system that no competitor ships.

The remaining gap is no longer "does it work?" — it is **"can it run a business?"** Billing is a facade, search is a facade, refunds do not refund, COD/bank are flags, and the operational layer (TLS, monitoring, backups, error tracking, secrets) is not production-grade. Those are concrete, fixable engineering tasks, not a redesign. Until they are done, Tujjar is an excellent private alpha and a credible pilot — not yet a paid Shopify alternative.
