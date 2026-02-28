# Pruva

**Blockchain-Certified Visual Condition Reports**

> Tamper-proof, timestamped photographic evidence for rentals, vehicles, shipments, and any asset handoff.

---

## 1. Product Overview

Pruva is a mobile and web application that lets two parties create blockchain-certified condition reports with photographic evidence. Either party initiates a walkthrough, photographs the asset, and generates a certified report that both parties review and approve before payment.

The initiator pays **$9.99** for permanent blockchain certification and storage (via In-App Purchase on iOS/Android). The other party reviews and approves for free via a web link — no app download or account required.

### Core Value Proposition

- Protects security deposits with tamper-proof photographic evidence
- Blockchain certification proves photos existed at a specific date and time
- Mutual approval by both parties creates legally defensible documentation
- E-signatures with timestamps recorded on-chain
- $9.99 to protect deposits worth $1,500 - $3,000+

### Primary Market (MVP)

- Rental property move-in / move-out condition reports

### Adjacent Markets (Future)

- Car rental condition documentation
- Moving company item photography before transport
- Contractor job site documentation (before/after)
- Insurance claim evidence
- Storage unit condition reports
- Package content documentation before shipping

---

## 2. User Flow

### Step 1 — Initiation

- User opens app or web interface
- Selects role: "I am the renter" or "I am the landlord"
- Creates a new report with property address and unit number
- Selects preferred language (English, Spanish, French, German, Japanese)
- The initiator is the party who will pay

### Step 2 — Photo Walkthrough

- Initiator walks through property room by room
- Takes photos tagged by room (kitchen, bathroom, bedroom 1, etc.)
- Can annotate damage with finger-draw overlay on photos
- Adds text notes per photo
- App automatically captures metadata: timestamp, GPS coordinates, device info
- **Photos cached locally if offline, synced when connection restored**
- **Blurry/dark photo detection warns user before accepting**

### Step 3 — Submit for Review

- Initiator reviews all photos and submits the report
- Other party receives a link via email
- No app download or account creation required for the reviewer
- **Reminder email sent after 48h if reviewer hasn't opened the link**

### Step 4 — Review & Approval

- Reviewer opens the link in any browser (mobile-friendly web view)
- Reviewer sees report in their preferred language (auto-detected, overridable)
- Scrolls through photos organized by room
- Can approve or dispute individual photos
- If disputed: adds a comment explaining the issue
- Initiator can retake photos or add notes to address disputes
- Back and forth until both parties approve all photos
- **Auto-expire after 30 days if reviewer never responds (initiator notified)**

### Step 5 — E-Signature

- Once both parties approve, each signs digitally
- Simple "type your name and tap agree" interface
- IP address and timestamp logged with each signature
- Legally valid under ESIGN/UETA (US) and eIDAS (EU)

### Step 6 — Payment & Certification

- Both approvals unlock the payment screen for the initiator
- Initiator pays $9.99 via In-App Purchase (iOS App Store / Google Play)
- Payment triggers blockchain certification of all photos
- Each photo hashed and submitted to OpenTimestamps
- Both signatures timestamped and anchored on-chain
- Report marked as certified, stored permanently
- Both parties receive the final certified report via email

### Step 7 — Expiry (No Payment)

- If no payment within 7 days of mutual approval, photos deleted from S3
- Report marked as expired
- User can redo the walkthrough if needed

---

## 3. Report Status Flow

| Status            | Description                                              |
| ----------------- | -------------------------------------------------------- |
| `draft`           | Initiator still taking photos                            |
| `submitted`       | Initiator done, waiting for other party to review        |
| `disputed`        | Reviewer flagged issues on one or more photos            |
| `revised`         | Initiator addressed the disputes                         |
| `approved`        | Both parties signed off on all photos                    |
| `payment_pending` | Approved and awaiting initiator payment                  |
| `certified`       | Paid, blockchain-anchored, stored permanently            |
| `expired`         | 7 days passed after approval with no payment             |
| `stale`           | 30 days with no reviewer response, initiator notified    |

---

## 4. Internationalization (i18n)

### MVP Languages

| Language | Rationale                                                    |
| -------- | ------------------------------------------------------------ |
| English  | Primary market (US, UK, Australia, Canada)                   |
| Spanish  | US Hispanic renters (~20%), Latin America, Spain             |
| French   | Quebec, France, Belgium, West Africa                         |
| German   | Largest EU rental market (~50% households rent)              |
| Japanese | Strict deposit rules (shikikin/reikin), high dispute rates   |

### Technical Approach

- **Flutter (mobile):** `flutter_localizations` + `intl` package with ARB files
- **Phoenix (backend/web):** Built-in `Gettext` for all server-rendered content
- **User preference:** Stored in user profile, defaults to device locale
- **Reviewer language:** Auto-detected from browser `Accept-Language`, overridable in UI
- **Content:** All UI strings, emails, and PDF reports localized
- **Dates/numbers:** Locale-aware formatting (e.g., DD/MM/YYYY vs MM/DD/YYYY)
- **Legal text:** E-signature consent and terms localized per jurisdiction

### Translation Workflow

- English as source language, keys in English
- Professional translation for legal/signature text
- Community or AI-assisted translation for UI strings, human-reviewed
- New languages added via ARB files (Flutter) and PO files (Phoenix) — no code changes

---

## 5. Interfaces

### Mobile App (Flutter)

- Used by the initiator for the photo walkthrough
- Camera integration with room tagging and damage annotation
- Offline photo capture with background sync
- Blurry/dark photo detection before upload
- Report management and review
- Payment via In-App Purchase
- Push notifications for status changes
- Available on Android and iOS from a single codebase

### Web View — Initiator

- Manage and review existing reports
- Track status of pending reports
- Download certified reports

### Web View — Reviewer (No Account Required)

- Accessed via signed URL sent by email
- Deep link opens app if installed, falls back to web
- Mobile-friendly interface
- Scroll through photos by room
- Approve or dispute each photo with comments
- E-sign at the bottom
- Built with Phoenix LiveView for real-time updates

---

## 6. V1 Features (MVP)

- Photo walkthrough with room tagging
- Damage annotation (finger-draw overlay)
- Text notes per photo
- Automatic metadata capture (timestamp, GPS, device)
- Offline photo capture with sync
- Blurry/dark photo quality detection
- Certified PDF report generation (photos + signatures + blockchain proofs + integrity scores)
- Public URL to PDF that both parties can print
- Mutual review and approval flow
- E-signature with IP and timestamp logging
- AI photo integrity analysis (tampering detection + EXIF validation)
- In-App Purchase ($9.99 per report)
- Blockchain certification via OpenTimestamps (post-payment)
- Tamper verification page (anyone can check a report hash)
- 7-day free preview before payment
- Unique report ID and QR code for verification
- Multilingual UI (EN, ES, FR, DE, JA)
- Email notifications with reminders
- Push notifications for status changes
- Reviewer inactivity timeout (30 days)

---

## 7. V2 Features (Later)

### Landlord Dashboard

- Manage multiple properties
- View all reports per unit
- Monthly plan pricing for property managers

### Move-Out Comparison

- Link move-out report to original move-in report
- Side-by-side photo comparison of same rooms
- Auto-generated damage diff report

### Evidence Export

- Formatted legal evidence packet for small claims court
- Chain of custody documentation
- Premium charge: $30-50 per export

### Templates & Checklists

- Pre-built room checklists
- Common damage categories
- Industry standard condition ratings

### Premium PDF Reports

- Enhanced professional formatting with custom branding
- White-label option for property management companies
- Batch PDF generation for portfolio reports

### Advanced AI Forensics (V2 enhancement)

- Deeper forensic analysis with multiple AI models
- Clone stamp and content-aware fill detection
- Photo provenance chain (C2PA standard integration)

---

## 8. Tech Stack

| Layer              | Technology                                           | From Fuuu? |
| ------------------ | ---------------------------------------------------- | ---------- |
| Mobile App         | Flutter (Android + iOS)                              | New        |
| Backend API        | Elixir / Phoenix Framework                           | Reuse      |
| Web Views          | Phoenix LiveView (real-time, no separate frontend)   | New        |
| Database           | PostgreSQL                                           | Reuse      |
| Photo Storage      | AWS S3 (or DigitalOcean Spaces)                      | Reuse      |
| Payments           | In-App Purchase (iOS/Android), $9.99 per report      | New        |
| Blockchain         | OpenTimestamps (free, Bitcoin-anchored)               | New        |
| PDF Generation     | Python microservice (FastAPI + WeasyPrint)            | Adapt KYC  |
| ML Pipeline        | Bumblebee + Nx + EXLA (Elixir-native ML)             | Reuse      |
| AI Tampering       | Reality Defender API + Bumblebee vision models        | Partial    |
| EXIF Analysis      | ExifTool + piexif (in Python microservice)            | Adapt KYC  |
| Job Queue          | Oban (background photo analysis)                     | Reuse      |
| Auth               | Guardian JWT (access + refresh tokens)               | Reuse      |
| Admin Dashboard    | Next.js (moderation queue for flagged photos)         | Reuse      |
| Hosting            | Fly.io or Railway (Elixir-friendly)                  | New        |
| Email              | SendGrid                                             | New        |
| Push Notifications | Firebase Cloud Messaging (FCM)                       | New        |
| i18n (Flutter)     | `intl` + `flutter_localizations` with ARB files      | New        |
| i18n (Phoenix)     | Built-in `Gettext` with PO files                     | New        |
| CI/CD              | GitHub Actions                                       | Reuse      |
| Error Tracking     | Sentry                                               | New        |

### Reusable from Fuuu Project

The following components from the Fuuu codebase can be directly adapted:

- **ML Pipeline**: Bumblebee + Nx serving pattern (`nsfw_classifier.ex` → `integrity_analyzer.ex`)
- **Background Jobs**: Oban worker pattern (`classify_photo_worker.ex` → `analyze_photo_worker.ex`)
- **Photo Status System**: `photo_status.ex` lifecycle pattern (pending → verified/flagged)
- **Python Microservice**: `/kyc/` FastAPI service pattern → adapt for EXIF analysis + forensics
- **S3 Integration**: ExAws presigned URL upload flow (`media.ex`)
- **JWT Auth**: Guardian configuration with access/refresh token rotation
- **Admin Dashboard**: Next.js admin app with moderation queue UI
- **Audit Trail**: `admin_audit_logs` schema for tracking verification decisions

---

## 9. Blockchain Certification Details

### How It Works

1. Photo is hashed (SHA-256) on the client device before upload
2. Hash stored in PostgreSQL immediately as internal record
3. After payment: hash submitted to OpenTimestamps
4. OpenTimestamps batches hashes and anchors to Bitcoin blockchain
5. Confirmation takes a few hours (acceptable for this use case)
6. Proof stored alongside the photo metadata
7. Any future modification to the photo breaks the hash

### Cost

- OpenTimestamps: completely free
- No photos stored on-chain, only tiny hashes
- Alternative: OriginStamp ($50/month for high volume, faster confirmation)
- Ethereum option: batch merkle root submission, pennies per report

---

## 10. AI Photo Integrity Analysis (MVP)

Every photo uploaded goes through a 3-layer verification pipeline **before** blockchain certification:

### Layer 1 — EXIF & Metadata Validation

- Parse EXIF data with ExifTool (self-hosted microservice)
- Check for stripped or missing metadata (common in edited photos)
- Detect software signatures indicating editing tools (Photoshop, GIMP, Snapseed)
- Validate timestamp consistency (EXIF date vs upload date vs GPS time)
- Flag GPS coordinate mismatches (photo claims to be at property but GPS says otherwise)
- Verify device model consistency across all photos in a report

### Layer 2 — AI Tampering Detection

- **Reality Defender API** (primary) — detects AI-generated images, deepfakes, manipulated photos
- Returns a confidence score (0-100%) for manipulation probability
- Photos scoring above threshold are flagged for manual review
- Free tier: 50 scans/month, then paid per-scan

### Layer 3 — Visual Quality Check

- Blurry photo detection (Laplacian variance)
- Dark/overexposed photo detection
- Duplicate photo detection (perceptual hashing)
- Minimum resolution enforcement

### Integrity Report

Each certified report includes an **Integrity Score** badge:
- **Verified** — all photos passed all 3 layers
- **Review Needed** — some photos flagged, initiator was warned
- **Metadata Incomplete** — EXIF data was stripped (still certifiable, but noted)

This score is visible on the public verification page and in the certified report.

---

## 11. Pricing Model

### V1: Per-Report Pricing

- **Free:** Take photos, generate preview report, share for review
- **$9.99:** Certify and store permanently (unlocked after mutual approval)
- Initiator pays (renter or landlord, whoever starts the report)
- Report stored permanently after payment (no annual renewal)

### V2: Property Manager Plans

- $29-49/month for unlimited reports and dashboard
- Per-unit pricing for large portfolios
- White-label option for real estate agencies

### V2: Evidence Export

- $30-50 per legal evidence packet

### Unit Economics Per Report

| Item                              | Cost     |
| --------------------------------- | -------- |
| Revenue                           | $9.99    |
| App Store fee (15% Small Business Program) | -$1.50   |
| S3 storage (~200MB, per year)     | -$0.01   |
| OpenTimestamps                    | $0.00    |
| Email notifications               | -$0.01   |
| **Profit per report**             | **~$8.46** |

**Margin: ~84.7% per paid report** (with Apple/Google Small Business Program at 15%).
At standard 30% rate: profit drops to ~$6.96 (~69.7% margin).

---

## 12. Database Schema

### `users`

| Column        | Type      | Notes                        |
| ------------- | --------- | ---------------------------- |
| id            | UUID      | Primary key                  |
| email         | string    | Unique, required             |
| password_hash | string    | Bcrypt                       |
| name          | string    | Display name                 |
| locale        | string    | Preferred language (en, es, fr, de, ja) |
| created_at    | timestamp |                              |
| updated_at    | timestamp |                              |

### `reports`

| Column              | Type      | Notes                                                                            |
| ------------------- | --------- | -------------------------------------------------------------------------------- |
| id                  | UUID      | Primary key                                                                      |
| initiator_id        | UUID      | FK to users                                                                      |
| initiator_role      | enum      | renter \| landlord                                                               |
| reviewer_email      | string    | Other party's email                                                              |
| review_token        | string    | Signed URL token for reviewer                                                    |
| property_address    | string    | Full address                                                                     |
| unit_number         | string    | Optional                                                                         |
| locale              | string    | Report language                                                                  |
| status              | enum      | draft \| submitted \| disputed \| revised \| approved \| payment_pending \| certified \| expired \| stale |
| initiator_signed_at | timestamp | Null until signed                                                                |
| initiator_sign_ip   | string    | IP at signature                                                                  |
| reviewer_signed_at  | timestamp | Null until signed                                                                |
| reviewer_sign_ip    | string    | IP at signature                                                                  |
| paid_at             | timestamp | Null until paid                                                                  |
| iap_transaction_id  | string    | App Store / Google Play transaction reference                                    |
| certified_at        | timestamp | Null until blockchain anchored                                                   |
| expires_at          | timestamp | 7 days after approval                                                            |
| stale_at            | timestamp | 30 days after submission with no reviewer response                               |
| integrity_score     | enum      | verified \| review_needed \| metadata_incomplete                                 |
| last_reminder_at    | timestamp | Last reminder email sent                                                         |
| pdf_s3_key          | string    | S3 key for the generated certified PDF report                                    |
| created_at          | timestamp |                                                                                  |
| updated_at          | timestamp |                                                                                  |

### `photos`

| Column             | Type      | Notes                                     |
| ------------------ | --------- | ----------------------------------------- |
| id                 | UUID      | Primary key                               |
| report_id          | UUID      | FK to reports                             |
| room_tag           | string    | kitchen, bathroom, bedroom_1, etc.        |
| s3_key             | string    | S3 object key                             |
| s3_annotation_key  | string    | Annotated version if drawn on             |
| notes              | text      | User notes about this photo               |
| sha256_hash        | string    | Computed on device before upload           |
| ots_proof          | binary    | OpenTimestamps proof (after payment)       |
| taken_at           | timestamp | From EXIF/device                          |
| gps_lat            | decimal   | From device                               |
| gps_lng            | decimal   | From device                               |
| device_info        | string    | Device model and OS                       |
| review_status      | enum      | pending \| approved \| disputed           |
| dispute_comment    | text      | Reviewer's dispute reason                 |
| integrity_status   | enum      | verified \| flagged \| metadata_incomplete |
| integrity_details  | jsonb     | AI analysis results (scores, flags)       |
| sort_order         | integer   | Display order within room                 |
| created_at         | timestamp |                                           |

---

## 13. API Routes

### Auth

| Method | Route                      | Description          |
| ------ | -------------------------- | -------------------- |
| POST   | `/api/auth/register`       | Create account       |
| POST   | `/api/auth/login`          | Login, get JWT       |
| POST   | `/api/auth/forgot-password`| Password reset email |

### Reports

| Method | Route                        | Description                         |
| ------ | ---------------------------- | ----------------------------------- |
| POST   | `/api/reports`               | Create new report (role, address)   |
| GET    | `/api/reports`               | List user's reports                 |
| GET    | `/api/reports/:id`           | Get report details                  |
| PATCH  | `/api/reports/:id/submit`    | Submit for review                   |
| PATCH  | `/api/reports/:id/sign`      | E-sign (initiator)                  |

### Photos

| Method | Route                                    | Description                      |
| ------ | ---------------------------------------- | -------------------------------- |
| POST   | `/api/reports/:id/photos`                | Upload photo with metadata/hash  |
| DELETE | `/api/reports/:id/photos/:photo_id`      | Remove a photo                   |
| PATCH  | `/api/reports/:id/photos/:photo_id`      | Update notes, annotation, tag    |
| GET    | `/api/reports/:id/photos/upload-url`     | Get presigned S3 upload URL      |

### Review (Public, Token-Based)

| Method | Route                                    | Description              |
| ------ | ---------------------------------------- | ------------------------ |
| GET    | `/review/:token`                         | LiveView page for reviewer |
| PATCH  | `/api/review/:token/photos/:id/approve`  | Approve a photo          |
| PATCH  | `/api/review/:token/photos/:id/dispute`  | Dispute with comment     |
| PATCH  | `/api/review/:token/sign`                | E-sign (reviewer)        |

### Payment (IAP Verification)

| Method | Route                                  | Description                                    |
| ------ | -------------------------------------- | ---------------------------------------------- |
| POST   | `/api/reports/:id/verify-purchase`     | Verify IAP receipt and trigger certification    |
| POST   | `/api/webhooks/app-store`              | App Store Server Notification (subscription/refund) |
| POST   | `/api/webhooks/google-play`            | Google Play RTDN (real-time developer notification) |

### Verification & PDF (Public)

| Method | Route                      | Description                              |
| ------ | -------------------------- | ---------------------------------------- |
| GET    | `/verify/:report_id`       | Public verification page with QR code    |
| GET    | `/report/:report_id/pdf`   | Public URL to printable certified PDF    |
| POST   | `/api/verify`              | Verify a photo hash against blockchain   |

---

## 14. Privacy & Compliance

### GDPR (Required for EU users)

- Privacy policy and cookie consent
- Right to data deletion: user can request account + all uncertified report data deleted
- Certified reports are retained (blockchain anchor is immutable) but personal data can be anonymized
- Data processing agreement for S3, SendGrid
- GPS data collection requires explicit consent prompt

### Data Retention

- Certified reports: stored permanently
- Expired reports: photos deleted from S3 after 7 days, metadata kept 90 days
- Stale reports: photos deleted after 30 days + 7 day grace period
- Deleted accounts: personal data purged within 30 days, certified reports anonymized

### Security

- All API endpoints behind rate limiting (Phoenix plug)
- Review tokens are cryptographically signed, single-use for signing
- S3 presigned URLs expire after 15 minutes
- Photo hashes verified server-side on upload
- JWT tokens expire after 24h, refresh token rotation

---

## 15. Notifications & Reminders

| Event                        | Channel        | Timing                  |
| ---------------------------- | -------------- | ----------------------- |
| Report submitted for review  | Email          | Immediate               |
| Reviewer hasn't opened link  | Email          | After 48 hours          |
| Photo disputed               | Push + Email   | Immediate               |
| Dispute resolved by initiator| Email          | Immediate               |
| Both parties approved        | Push + Email   | Immediate               |
| Payment reminder             | Push           | Day 3 and Day 6 of 7   |
| Report about to expire       | Push + Email   | 24 hours before expiry  |
| Report certified             | Email          | Immediate (both parties)|
| Report gone stale            | Email          | After 30 days           |

---

## 16. Go-To-Market

- Post in r/landlord, r/tenants, r/realestate, r/apartmentliving
- Build in public on Twitter/X
- Product Hunt launch when polished
- Partner with local property management companies
- SEO: "how to protect security deposit" and similar searches
- TikTok/Reels: "things I wish I knew before renting" content
- Localized landing pages for ES, FR, DE markets

---

## 17. Build Plan

### Week 1-2: Core Backend

- Phoenix project setup with PostgreSQL
- User auth (email/password, JWT)
- Report CRUD and photo upload to S3
- Gettext i18n setup with EN strings
- Basic LiveView reviewer page
- Rate limiting and security middleware

### Week 3-4: Mobile App

- Flutter app with camera integration
- Room tagging and photo annotation
- Offline photo capture with background sync
- Blurry/dark photo quality check
- `intl` + `flutter_localizations` setup with EN strings
- Connect to Phoenix API

### Week 5-6: AI Integrity & Payment

- Python microservice for EXIF analysis (adapt Fuuu `/kyc/` pattern)
- Bumblebee integrity analyzer (adapt Fuuu `nsfw_classifier.ex`)
- Reality Defender API integration for tampering detection
- Oban worker for photo analysis pipeline
- In-App Purchase integration (iOS StoreKit 2 + Google Play Billing)
- Server-side receipt validation
- OpenTimestamps integration
- E-signature flow

### Week 7: PDF, Notifications & Verification

- Certified PDF generation (FastAPI + WeasyPrint microservice)
- Public PDF URL endpoint (`/report/:id/pdf`)
- Public verification page with QR code
- Push notifications (FCM)
- Email notification system with reminders

### Week 8: Internationalization

- Professional translation of legal text (ES, FR, DE, JA)
- UI string translation (ES, FR, DE, JA)
- Locale-aware date/number formatting
- Localized email templates

### Week 9: Polish & Launch

- Admin dashboard for flagged photo review (adapt Fuuu admin)
- Error tracking (Sentry)
- Testing and bug fixes
- App store submissions
- Launch on Product Hunt and Reddit
