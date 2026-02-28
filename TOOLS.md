# Pruva — Tools & Technologies Reference

Every tool used in the project, what it does, why we chose it, and where it fits.

---

## Backend

### Elixir
**What:** Functional programming language built on the Erlang VM (BEAM).
**Why:** Massive concurrency (millions of lightweight processes), fault-tolerant supervision trees, hot code reloading. Perfect for handling many simultaneous report sessions, photo uploads, and real-time LiveView connections. Already proven in the Fuuu project.
**Where:** Core backend language for all server-side logic.
**Link:** https://elixir-lang.org

### Phoenix Framework
**What:** Web framework for Elixir. Comparable to Rails (Ruby) or Django (Python) but with real-time baked in.
**Why:** Built-in WebSocket support via Channels, LiveView for server-rendered interactive UIs (reviewer page), Gettext for i18n, Ecto for database, Swoosh for email. One framework handles API + web views + real-time.
**Where:** REST API for Flutter app, LiveView for reviewer web page, Gettext for all backend translations.
**Link:** https://phoenixframework.org

### Phoenix LiveView
**What:** Server-rendered interactive UI — no JavaScript framework needed. State lives on the server, DOM diffs sent over WebSocket.
**Why:** The reviewer page needs to be interactive (approve/dispute photos, e-sign) but the reviewer has no app installed. LiveView gives us a rich UI via a simple URL with zero client-side JavaScript to maintain. Real-time updates when the initiator revises disputed photos.
**Where:** `GET /review/:token` — the reviewer's entire experience. Also the public verification page.
**Link:** https://hexdocs.pm/phoenix_live_view

### Ecto
**What:** Database wrapper and query builder for Elixir. Handles migrations, schemas, changesets (validations), and queries.
**Why:** Comes with Phoenix. Changesets give us strong data validation before anything hits the DB. Migration system tracks schema changes in version control.
**Where:** All database interactions — users, reports, photos, audit logs.
**Link:** https://hexdocs.pm/ecto

---

## Database

### PostgreSQL
**What:** Open-source relational database. The most advanced open-source RDBMS.
**Why:** Rock-solid reliability, JSONB support (for `integrity_details` on photos), UUID primary keys, enum types for status fields, excellent Ecto integration. Already used in Fuuu.
**Where:** All persistent data — users, reports, photos metadata, audit logs, OTS proofs.
**Link:** https://postgresql.org

---

## Authentication

### Guardian
**What:** JWT (JSON Web Token) authentication library for Elixir/Phoenix.
**Why:** Stateless auth for the mobile app API. Access tokens (24h) + refresh tokens (30 days). Already configured and battle-tested in Fuuu.
**Where:** All authenticated API endpoints. Flutter app stores JWT in secure storage.
**Link:** https://github.com/ueberauth/guardian

### Argon2 / Bcrypt (Comeonin)
**What:** Password hashing libraries for Elixir.
**Why:** Industry-standard password hashing. Argon2 is the winner of the Password Hashing Competition (2015). Bcrypt is the proven fallback.
**Where:** User registration and login — hashing and verifying passwords.
**Link:** https://github.com/riverrun/comeonin

---

## Background Jobs

### Oban
**What:** Job processing library for Elixir backed by PostgreSQL. Like Sidekiq (Ruby) but uses Postgres instead of Redis.
**Why:** Persistent job queue with retries, scheduling, cron jobs, and priority queues. No extra infrastructure (uses the same Postgres DB). Already used in Fuuu for photo classification. Handles: photo analysis pipeline, certification workers, email sending, expiry/cleanup cron, OTS polling.
**Where:** Every async operation — photo integrity analysis, blockchain certification, notifications, reminders, cleanup.
**Queues:**
- `default` (10) — general tasks
- `media` (5) — photo analysis pipeline
- `notifications` (10) — email, push
- `cleanup` (2) — expiry, stale, GDPR deletion
**Link:** https://github.com/sorentwo/oban

---

## Rate Limiting

### Hammer
**What:** Rate limiting library for Elixir using ETS (in-memory store).
**Why:** Simple, no external dependency (no Redis needed). Plugs directly into Phoenix pipeline. Prevents abuse of auth endpoints, photo uploads, and review endpoints.
**Where:** Phoenix plug middleware on all API routes.
**Link:** https://github.com/ExHammer/hammer

---

## Storage

### AWS S3 (or DigitalOcean Spaces)
**What:** Object storage service. DigitalOcean Spaces is S3-compatible (same API).
**Why:** Cheap, durable, globally distributed. Presigned URLs let the Flutter app upload directly to S3 without routing through our backend (saves bandwidth and latency). Already used in Fuuu via ExAws.
**Where:** All photos (originals + annotated versions), generated PDFs, OTS proof files.
**Link:** https://aws.amazon.com/s3 / https://www.digitalocean.com/products/spaces

### ExAws
**What:** Elixir client for AWS services (S3, SES, etc.).
**Why:** Generates presigned URLs for direct upload/download. Handles S3 operations (put, get, delete, lifecycle tags). Already used in Fuuu.
**Where:** Backend generates presigned URLs for Flutter app. Cleanup workers delete expired photos.
**Link:** https://github.com/ex-aws/ex_aws

---

## Mobile App

### Flutter
**What:** Google's cross-platform UI framework. Single Dart codebase → iOS + Android apps.
**Why:** One codebase for both platforms. Excellent camera plugins, offline storage, IAP support. Rich animation and drawing APIs for photo annotation overlay. Large ecosystem.
**Where:** The entire mobile app — camera, annotation, offline sync, IAP, push notifications.
**Link:** https://flutter.dev

### Dart
**What:** Programming language used by Flutter. Developed by Google.
**Why:** Required by Flutter. Strongly typed, good async support (`Future`/`Stream`), compiles to native ARM code.
**Where:** All Flutter app code.
**Link:** https://dart.dev

### in_app_purchase_2
**What:** Official Flutter plugin for iOS App Store and Google Play In-App Purchases.
**Why:** Single API for both platforms. Handles purchase flow, receipt generation, and restore purchases. Maintained by the Flutter team.
**Where:** $9.99 report certification purchase.
**Link:** https://pub.dev/packages/in_app_purchase

### flutter_localizations + intl
**What:** Flutter's built-in i18n framework. ARB files (Application Resource Bundle) define translated strings.
**Why:** Official Flutter solution. ARB files are JSON-like, easy to send to translators. Code-generated — type-safe access to strings. Supports plurals, gender, date/number formatting.
**Where:** All UI strings in the Flutter app across 5 locales (EN, ES, FR, DE, JA).
**Link:** https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization

### dio
**What:** HTTP client for Dart/Flutter.
**Why:** Interceptors for JWT injection and auto-refresh on 401. Request/response logging. Multipart uploads. Better than the basic `http` package.
**Where:** All API calls from Flutter to Phoenix backend.
**Link:** https://pub.dev/packages/dio

### flutter_secure_storage
**What:** Secure storage plugin — uses Keychain (iOS) and EncryptedSharedPreferences (Android).
**Why:** JWT tokens must be stored securely, not in plain SharedPreferences.
**Where:** Storing access and refresh tokens on device.
**Link:** https://pub.dev/packages/flutter_secure_storage

---

## Payments

### Apple StoreKit 2 / Google Play Billing
**What:** Native in-app purchase APIs for iOS and Android.
**Why:** Required for selling digital goods in app stores. Apple and Google mandate using their payment systems for digital content. We use `in_app_purchase_2` Flutter plugin to abstract both.
**Where:** $9.99 consumable purchase for report certification.
**Cost:** Apple takes 15% (Small Business Program, revenue < $1M/year) or 30%. Google takes 15% on first $1M then 30%.
**Link:** https://developer.apple.com/storekit / https://developer.android.com/google/play/billing

---

## Blockchain

### OpenTimestamps
**What:** Free, open protocol for creating Bitcoin-anchored timestamps. Submits a hash to calendar servers, which batch hashes into a merkle tree and anchor the root to a Bitcoin transaction.
**Why:** Completely free (no per-transaction cost). Bitcoin is the most trusted/immutable blockchain. Proof is independently verifiable by anyone without our servers. Perfectly suited for "prove this data existed at this time."
**How:** We compute a merkle root of all photo hashes + signature hashes per report → submit single hash to OTS → store pending proof → poll for Bitcoin confirmation (4-12 hours) → store confirmed proof.
**Where:** Post-payment certification. Each certified report gets one OTS proof covering all photos.
**Link:** https://opentimestamps.org

---

## AI & ML

### Reality Defender API
**What:** AI-powered deepfake and photo manipulation detection API. Returns a confidence score (0-100%) indicating probability of manipulation.
**Why:** Detects AI-generated images, GAN-created photos, splicing, and other manipulations. Easy REST API integration. Free tier (50 scans/month) for MVP. Backed by Y Combinator.
**Where:** Layer 2 of the photo integrity pipeline. Every uploaded photo is scanned before certification.
**Link:** https://realitydefender.com

### Bumblebee
**What:** Elixir library for running pre-trained ML models (Hugging Face-compatible). Powered by Nx (numerical computing) and EXLA (XLA compiler).
**Why:** Run ML inference directly in the Elixir app — no external API call needed for basic checks. Already used in Fuuu for NSFW classification (`nsfw_classifier.ex`). We adapt it for image quality analysis.
**Where:** Layer 3 of integrity pipeline — blurry detection, dark/overexposed detection, duplicate detection via perceptual hashing.
**Link:** https://github.com/elixir-nx/bumblebee

### Nx (Numerical Elixir)
**What:** Tensor computing library for Elixir. Like NumPy for Python.
**Why:** Required by Bumblebee for tensor operations. Handles image data as tensors for ML inference.
**Where:** Underlying compute for Bumblebee models.
**Link:** https://github.com/elixir-nx/nx

### EXLA
**What:** XLA (Accelerated Linear Algebra) compiler backend for Nx. Compiles tensor operations to optimized machine code.
**Why:** Makes Bumblebee inference fast on CPU (and GPU if available). Production-only dependency.
**Where:** Compiles and accelerates Bumblebee model inference.
**Link:** https://github.com/elixir-nx/nx/tree/main/exla

### stb_image
**What:** Elixir binding for stb_image — lightweight image decoder.
**Why:** Decodes JPEG/PNG images into tensors for Bumblebee without heavy dependencies like ImageMagick.
**Where:** Decoding uploaded photos before ML analysis.
**Link:** https://github.com/elixir-nx/stb_image

---

## EXIF & Photo Forensics (Python Microservice)

### FastAPI
**What:** Modern Python web framework for building APIs. Async, auto-generates OpenAPI docs.
**Why:** Already used in Fuuu's KYC microservice. Fast, lightweight, easy to Dockerize. Perfect for a focused microservice that does one thing (analyze photos).
**Where:** Python microservice handling EXIF extraction and photo forensics.
**Link:** https://fastapi.tiangolo.com

### ExifTool
**What:** Command-line tool for reading/writing image metadata. The de facto standard for EXIF analysis. Supports 400+ file formats.
**Why:** Most comprehensive EXIF parser available. Detects editing software signatures (Photoshop, GIMP, Snapseed leave traces in EXIF). Reads GPS, timestamps, device model, lens info, and 100+ metadata fields.
**Where:** Layer 1 of integrity pipeline — full EXIF extraction and anomaly detection.
**Link:** https://exiftool.org

### piexif
**What:** Python library for reading/writing EXIF data in JPEG files.
**Why:** Lightweight alternative to ExifTool for quick EXIF reads in Python. Used alongside ExifTool for cross-validation.
**Where:** Python microservice — secondary EXIF parser.
**Link:** https://github.com/hMatoba/Piexif

---

## PDF Generation (Python Microservice)

### WeasyPrint
**What:** Python library that converts HTML/CSS to PDF. Supports modern CSS (flexbox, grid, page breaks, headers/footers).
**Why:** Write the report as HTML/CSS (easy to template and translate) → render to pixel-perfect PDF. Supports embedded images, QR codes, custom fonts (Noto Sans JP for Japanese). No headless browser needed (unlike Puppeteer).
**Where:** Generates the certified PDF report containing photos, signatures, blockchain proofs, and integrity scores.
**Link:** https://weasyprint.org

### qrcode (Python)
**What:** Python QR code generator.
**Why:** Each certified PDF includes a QR code linking to the public verification page (`/verify/:report_id`).
**Where:** Embedded in the PDF cover page.
**Link:** https://github.com/lincolnloop/python-qrcode

---

## Email

### SendGrid
**What:** Cloud email delivery service.
**Why:** High deliverability, transactional email API, template support. Free tier: 100 emails/day. Affordable for growth.
**Where:** All transactional emails — reviewer link, dispute notifications, certification confirmation, reminders, expiry warnings.
**Link:** https://sendgrid.com

### Swoosh
**What:** Email composition and delivery library for Elixir.
**Why:** Comes with Phoenix. Adapter-based — works with SendGrid, Mailgun, SMTP, etc. Compose emails in Elixir with Gettext translations.
**Where:** Backend email composition. SendGrid adapter for delivery.
**Link:** https://github.com/swoosh/swoosh

---

## Push Notifications

### Firebase Cloud Messaging (FCM)
**What:** Google's free push notification service for iOS and Android.
**Why:** Free, unlimited messages. Works on both platforms. Flutter has excellent FCM plugins. Handles APNs (iOS) routing automatically.
**Where:** Push notifications for: photo disputed, both parties approved, payment reminder, report certified.
**Link:** https://firebase.google.com/products/cloud-messaging

### Pigeon
**What:** Elixir library for sending push notifications (FCM, APNs).
**Why:** Native Elixir client — no shelling out to external tools. Supports FCM v1 API. Connection pooling for high throughput.
**Where:** Backend sends push notifications via Pigeon → FCM → device.
**Link:** https://github.com/codedge-llc/pigeon

---

## Admin Dashboard

### Next.js
**What:** React framework with server-side rendering, file-based routing, and API routes.
**Why:** Already built and proven in Fuuu's admin dashboard. Fast to adapt — swap the domain-specific views (dating moderation → photo integrity review). React ecosystem for rich UI components.
**Where:** Internal admin dashboard for reviewing flagged photos, managing reports, and viewing audit logs.
**Link:** https://nextjs.org

---

## i18n

### Gettext (Phoenix)
**What:** Built-in internationalization system in Phoenix. Uses PO files (standard format used by GNU gettext for decades).
**Why:** Comes free with Phoenix. PO files are understood by every translation tool and translator. Supports plurals, context, and interpolation.
**Where:** All backend-rendered strings — LiveView reviewer page, email templates, error messages, PDF labels.
**Link:** https://hexdocs.pm/gettext

### ARB Files (Flutter)
**What:** Application Resource Bundle — JSON-based format for Flutter i18n. Code-generates type-safe string accessors.
**Why:** Official Flutter i18n approach. Type-safe — compiler catches missing translations. Supports ICU message format (plurals, select, date/number).
**Where:** All Flutter app strings across 5 locales.
**Link:** https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization

---

## Hosting & Infrastructure

### Fly.io
**What:** Platform for deploying full-stack apps close to users. Runs Docker containers on bare-metal servers worldwide.
**Why:** First-class Elixir support (built by ex-Elixir core team members). Easy clustering for multi-node Phoenix. Deploy from Dockerfile. Managed Postgres available. Affordable for early stage.
**Where:** Phoenix backend + Fly Postgres. Python microservice can also deploy here as a separate Fly app.
**Link:** https://fly.io

### Docker
**What:** Container platform for packaging applications with their dependencies.
**Why:** Python microservice needs specific system deps (ExifTool, WeasyPrint fonts, ML models). Docker ensures identical environment in dev and prod. Fly.io deploys Docker images.
**Where:** Python microservice container (EXIF + PDF). Optionally Phoenix backend.
**Link:** https://docker.com

---

## CI/CD

### GitHub Actions
**What:** CI/CD platform built into GitHub.
**Why:** Free for public repos, generous free tier for private. Native GitHub integration. Matrix builds for Elixir + Python + Flutter.
**Where:** On every PR: `mix format --check`, `mix credo`, `mix test`, Python tests, Flutter tests. On merge to main: auto-deploy to Fly.io.
**Link:** https://github.com/features/actions

---

## Error Tracking

### Sentry
**What:** Error tracking and performance monitoring platform.
**Why:** Real-time error alerts with full stack traces. SDKs for Elixir, Python, Flutter (Dart). Groups duplicate errors. Shows affected user count.
**Where:** All three codebases — Phoenix backend, Python microservice, Flutter app. Catches unhandled exceptions and reports them.
**Link:** https://sentry.io

---

## Summary Table

| Category | Tool | Cost (MVP) |
|---|---|---|
| Language (backend) | Elixir | Free |
| Framework | Phoenix + LiveView | Free |
| Database | PostgreSQL | Free (Fly.io managed) |
| Auth | Guardian (JWT) | Free |
| Job queue | Oban | Free (open-source) |
| Rate limiting | Hammer | Free |
| Storage | AWS S3 / DO Spaces | ~$5/mo |
| Mobile | Flutter / Dart | Free |
| Payments | IAP (StoreKit 2 + Play Billing) | 15-30% per transaction |
| Blockchain | OpenTimestamps | Free |
| AI tampering | Reality Defender API | Free tier (50/mo), then per-scan |
| ML (on-device) | Bumblebee + Nx + EXLA | Free |
| EXIF analysis | ExifTool + piexif | Free |
| PDF generation | WeasyPrint | Free |
| Microservice framework | FastAPI | Free |
| Email | SendGrid + Swoosh | Free tier (100/day) |
| Push | FCM + Pigeon | Free |
| Admin | Next.js | Free |
| i18n (backend) | Gettext (PO files) | Free |
| i18n (mobile) | flutter_localizations (ARB) | Free |
| Hosting | Fly.io | ~$10-20/mo |
| CI/CD | GitHub Actions | Free |
| Errors | Sentry | Free tier |
| **Total monthly (MVP)** | | **~$15-25/mo** |
