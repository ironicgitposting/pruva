# Pruva — Execution Plan (Task Breakdown)

All tasks in dependency order. Each story is a shippable unit.
Stories marked `[BLOCKED BY]` cannot start until the listed story is done.

---

## EPIC 0: Project Setup & Infrastructure

> Do this first. Everything else depends on having repos, services, and accounts ready.

### E0-1: Register App Store & Google Play developer accounts
Apple Developer Program ($99/year) and Google Play Console ($25 one-time). Required for IAP.
**AC:** Both accounts active and ready for app submission.

### E0-2: Set up GitHub repo + branch protection
Mono-repo: `/backend` (Phoenix), `/mobile` (Flutter), `/microservice` (Python FastAPI), `/admin` (Next.js — adapted from Fuuu). Branch protection on main, require CI pass. Set up GitHub Actions skeleton.
**AC:** Repo created, CI skeleton runs on push.

### E0-3: Set up AWS S3 bucket (or DigitalOcean Spaces)
Create bucket for photo storage. Configure CORS for presigned URL uploads from mobile and web. Set lifecycle rules: auto-delete objects tagged `expired` after 7 days.
**AC:** Bucket created, CORS configured, API keys generated.

### E0-4: Set up SendGrid account
SendGrid for transactional email (report submitted, certified, reminders). Configure sender domain verification.
**AC:** SendGrid API key ready, test email sent successfully.

### E0-5: Set up Sentry project
Create Sentry projects for: Elixir backend, Flutter mobile, Python microservice. Configure source maps for Flutter.
**AC:** Sentry DSNs ready for all three.

### E0-6: Set up Firebase project
Firebase Cloud Messaging (FCM) for push notifications on iOS and Android. Configure APNs key for iOS.
**AC:** FCM configured, test push notification received on device.

### E0-7: Draft Terms of Service & Privacy Policy
Cover: data collection (photos, GPS, device info), GDPR rights (deletion, export, anonymization), ESIGN/UETA/eIDAS compliance for e-signatures, blockchain certification disclaimer (immutable once anchored), data retention policy, IAP terms.
**AC:** Lawyer-reviewed ToS and Privacy Policy in English. Translation to ES/FR/DE/JA deferred to E10.

---

## EPIC 1: Backend Foundation

> Phoenix project scaffolding, database, auth. Everything else depends on this.

### E1-1: Scaffold Phoenix project
`mix phx.new pruva --binary-id --database postgres`. Add deps: Guardian, Oban, Hammer, ExAws.S3, JOSE, Swoosh, Gettext, Credo, Dialyxir. Configure Mix environments (dev, test, prod). Set up Gettext with `en` as default locale.
**AC:** `mix test` passes. Project compiles cleanly with all deps. Gettext extracts strings.

### E1-2: Set up PostgreSQL
[BLOCKED BY E1-1]
Create dev database. Verify UUID generation works (`gen_random_uuid()`).
**AC:** Database created, can connect from Phoenix in dev.

### E1-3: Create users migration + schema
[BLOCKED BY E1-2]
Users table: id (UUID), email (unique, required), password_hash (Bcrypt via Argon2 or Bcrypt), name, locale (default "en"), created_at, updated_at.
**AC:** Can create/read/update users in iex. Changesets validate required fields. Email uniqueness enforced.

### E1-4: Create reports migration + schema
[BLOCKED BY E1-3]
Reports table: id (UUID), initiator_id (FK users), initiator_role (enum: renter/landlord), reviewer_email, review_token (unique, cryptographic), property_address, unit_number, locale, status (enum: draft/submitted/disputed/revised/approved/payment_pending/certified/expired/stale), initiator_signed_at, initiator_sign_ip, reviewer_signed_at, reviewer_sign_ip, paid_at, iap_transaction_id, certified_at, expires_at, stale_at, integrity_score (enum: verified/review_needed/metadata_incomplete), last_reminder_at, pdf_s3_key, created_at, updated_at. Indexes on initiator_id, review_token, status.
**AC:** Can create reports with all fields. Status enum validated. Review token unique constraint works.

### E1-5: Create photos migration + schema
[BLOCKED BY E1-4]
Photos table: id (UUID), report_id (FK reports), room_tag, s3_key, s3_annotation_key, notes (text), sha256_hash, ots_proof (binary), taken_at, gps_lat (decimal), gps_lng (decimal), device_info, review_status (enum: pending/approved/disputed), dispute_comment (text), integrity_status (enum: verified/flagged/metadata_incomplete), integrity_details (jsonb), sort_order (integer), created_at. Indexes on report_id, sha256_hash.
**AC:** Can create photos linked to reports. JSONB integrity_details stores arbitrary analysis data.

### E1-6: Implement email/password auth
[BLOCKED BY E1-3]
Registration: email + password → hash password → create user → return JWT pair. Login: email + password → verify hash → return JWT pair. Password reset: generate token → send email via SendGrid → verify token → update password. Guardian config: access token (24h expiry), refresh token (30 day expiry).
**AC:** Full auth flow works via curl. Registration, login, refresh, password reset all functional.

### E1-7: Build auth controller (POST /api/auth/*)
[BLOCKED BY E1-6]
`POST /api/auth/register`: create account, return JWT pair + user.
`POST /api/auth/login`: verify credentials, return JWT pair + user.
`POST /api/auth/refresh`: accept refresh token, return new pair.
`POST /api/auth/forgot-password`: send reset email.
`POST /api/auth/reset-password`: verify token, set new password.
**AC:** All endpoints return correct responses. Invalid credentials return 401. Duplicate email returns 409.

### E1-8: Configure Oban with job queues
[BLOCKED BY E1-1]
Add Oban to supervision tree. Configure queues: `default` (10 concurrency), `media` (5 — photo analysis), `notifications` (10 — email/push), `cleanup` (2 — expiry/stale jobs).
**AC:** Can enqueue and execute a test job. Queues configured correctly.

### E1-9: Configure Hammer rate limiting
[BLOCKED BY E1-1]
Hammer plug for API rate limiting. Default: 60 req/min per user. Auth endpoints: 5/min per IP. Photo upload: 30/min per user. Review endpoints: 30/min per token. Return 429 with Retry-After header.
**AC:** Rate limits trigger correctly, return 429.

### E1-10: Deploy Phoenix to Fly.io
[BLOCKED BY E1-7, E1-8, E1-9]
Dockerfile, fly.toml, Fly Postgres setup. Configure secrets (Guardian secret, S3 keys, SendGrid key). Health check endpoint.
**AC:** App deployed and reachable. Health check returns 200. Postgres connected.

### E1-11: Set up GitHub Actions CI/CD
[BLOCKED BY E1-10]
CI: `mix format --check`, `mix credo`, `mix test` on every PR. CD: auto-deploy to Fly.io on merge to main.
**AC:** Push to main triggers test → deploy. Failed tests block deploy.

---

## EPIC 2: Photo Upload & Storage

> Core photo infrastructure. The app is useless without this.

### E2-1: Build presigned URL endpoint
[BLOCKED BY E1-5, E0-3]
`GET /api/reports/:report_id/photos/upload-url`: generate S3 presigned PUT URL (15 min expiry). Validate report belongs to user. Validate report status is `draft`. Return presigned URL + S3 key.
**AC:** Presigned URL returned. Upload to S3 succeeds with curl. Expired URL returns 403 from S3.

### E2-2: Build photo registration endpoint
[BLOCKED BY E2-1]
`POST /api/reports/:report_id/photos`: register uploaded photo. Accept: s3_key, room_tag, sha256_hash, taken_at, gps_lat, gps_lng, device_info, notes, sort_order. Validate SHA-256 hash format (64 hex chars). Validate report is `draft`.
**AC:** Photo record created in DB linked to report. Hash stored. Metadata saved.

### E2-3: Build photo management endpoints
[BLOCKED BY E2-2]
`PATCH /api/reports/:report_id/photos/:photo_id`: update notes, room_tag, sort_order, s3_annotation_key.
`DELETE /api/reports/:report_id/photos/:photo_id`: soft-delete (mark for cleanup), only if report is `draft`.
`GET /api/reports/:report_id`: include photos ordered by room_tag then sort_order.
**AC:** Photos can be updated and deleted. Report endpoint returns photos in correct order.

### E2-4: Server-side hash verification
[BLOCKED BY E2-2]
After photo registration, Oban job downloads photo from S3, computes SHA-256 server-side, compares with client-submitted hash. If mismatch: flag photo, alert user. This prevents hash spoofing.
**AC:** Matching hash passes silently. Mismatched hash flags photo with error. Oban job completes within 30s.

---

## EPIC 3: Report Workflow & Review

> The core multi-party approval flow. This is the product.

### E3-1: Build report CRUD endpoints
[BLOCKED BY E1-5]
`POST /api/reports`: create report (initiator_role, property_address, unit_number, reviewer_email, locale). Generate cryptographic review_token (32 bytes, URL-safe base64). Set status to `draft`.
`GET /api/reports`: list user's reports with status and photo count.
`GET /api/reports/:id`: full report with photos and review status.
**AC:** Reports created with unique review tokens. List endpoint returns user's reports only.

### E3-2: Build report submission flow
[BLOCKED BY E3-1, E2-2]
`PATCH /api/reports/:id/submit`: transition from `draft` → `submitted`. Validate at least 1 photo exists. Set `stale_at` to 30 days from now. Trigger Oban job to send reviewer notification (email with review link).
**AC:** Status transitions correctly. Cannot submit empty report. Reviewer receives email with link.

### E3-3: Build reviewer web page (Phoenix LiveView)
[BLOCKED BY E3-2]
`GET /review/:token`: LiveView page. No login required. Display report: property address, photos organized by room, initiator name. Each photo shows: image, room tag, notes, approve/dispute buttons. Mobile-friendly responsive layout. Auto-detect reviewer language from `Accept-Language` header.
**AC:** Reviewer page loads with valid token. Invalid token returns 404. Photos display by room. All interactive elements work on mobile.

### E3-4: Build photo review endpoints
[BLOCKED BY E3-3]
`PATCH /api/review/:token/photos/:id/approve`: set photo review_status to `approved`.
`PATCH /api/review/:token/photos/:id/dispute`: set review_status to `disputed`, save dispute_comment. Transition report status to `disputed`.
**AC:** Photos can be approved/disputed. Report status updates to `disputed` on first dispute.

### E3-5: Build dispute resolution flow
[BLOCKED BY E3-4]
When report is `disputed`: initiator sees disputed photos with reviewer comments. Can retake photo (upload new, link to same slot) or add response notes. `PATCH /api/reports/:id/revise`: transition to `revised`, notify reviewer. Reviewer can re-review revised photos.
**AC:** Initiator can address disputes. Reviewer re-reviews. Back-and-forth works until all photos approved.

### E3-6: Build e-signature flow
[BLOCKED BY E3-5]
When all photos are `approved`: both parties can sign.
`PATCH /api/reports/:id/sign`: initiator signs (name, IP, timestamp).
`PATCH /api/review/:token/sign`: reviewer signs (name, IP, timestamp).
When both signed: transition to `payment_pending`. Set `expires_at` to 7 days.
Signature data: typed name, IP address, user agent, timestamp. Stored in report record.
**AC:** Both parties can sign. Dual signature triggers status change. IP and timestamp recorded.

---

## EPIC 4: AI Photo Integrity Analysis

> 3-layer verification pipeline. Runs on every photo upload. Adapted from Fuuu's ML infrastructure.

### E4-1: Build Python EXIF analysis microservice
[BLOCKED BY E0-2]
FastAPI microservice (adapt Fuuu `/kyc/` pattern). Endpoint: `POST /analyze`. Accept: S3 key or image bytes. Return JSON: all EXIF fields, software signatures (editing tool detection), timestamp data, GPS data, device model, anomaly flags. Use ExifTool CLI wrapper + piexif. Dockerized.
**AC:** Microservice returns full EXIF analysis. Detects Photoshop/GIMP software tags. Flags missing EXIF. Returns GPS coordinates.

### E4-2: Build EXIF validation Oban worker
[BLOCKED BY E4-1, E2-2]
Oban job triggered on photo registration. Calls Python microservice. Checks: EXIF present, no editing software signatures, timestamp consistency (EXIF date vs upload date within 24h), device model consistency across all photos in report, GPS within reasonable distance of property address (if address geocoded).
**AC:** Worker runs automatically on photo upload. Results saved to `integrity_details` jsonb. `integrity_status` set to verified/flagged/metadata_incomplete.

### E4-3: Integrate Reality Defender API
[BLOCKED BY E1-1]
Elixir HTTP client module to call Reality Defender API. Send photo → receive manipulation probability score (0-100%). Map score to status: <30% = verified, 30-70% = review_needed, >70% = flagged. Handle rate limits and API errors gracefully (fail open with "metadata_incomplete" if API unavailable).
**AC:** API call works. Scores returned and mapped correctly. API downtime doesn't block photo upload.

### E4-4: Build integrity analyzer (Bumblebee)
[BLOCKED BY E1-1]
Adapt Fuuu `nsfw_classifier.ex` pattern. Nx.Serving with image quality model: blurry detection (Laplacian variance), dark/overexposed detection (histogram analysis), duplicate detection (perceptual hash comparison via pHash). Run as Oban job after photo upload.
**AC:** Blurry photos detected (threshold configurable). Dark photos detected. Duplicate photos within same report flagged.

### E4-5: Build combined integrity pipeline
[BLOCKED BY E4-2, E4-3, E4-4]
Orchestrator Oban job that runs all 3 layers sequentially for each photo: EXIF validation → Reality Defender → quality check. Aggregate results into final `integrity_status` for photo. After all photos analyzed, compute report-level `integrity_score` (worst photo determines report score). Notify initiator if any photos flagged.
**AC:** Full pipeline runs end-to-end on photo upload. Report integrity_score reflects worst photo. Initiator notified of flags.

---

## EPIC 5: Payment & Blockchain Certification

> The money flow and the core differentiator.

### E5-1: Configure IAP products
[BLOCKED BY E0-1]
Create consumable IAP product ($9.99 "Report Certification") in App Store Connect and Google Play Console. Configure product IDs to match across platforms.
**AC:** Products visible in both store consoles. Test purchases work in sandbox.

### E5-2: Build server-side receipt validation
[BLOCKED BY E5-1, E1-7]
`POST /api/reports/:id/verify-purchase`: accept IAP receipt (App Store or Google Play). Validate receipt server-side: App Store Server API v2 (StoreKit 2) or Google Play Developer API. Verify product ID matches, transaction not already used, report belongs to user, report status is `payment_pending`. On success: set `paid_at`, save `iap_transaction_id`, trigger certification.
**AC:** Valid receipts verified and accepted. Duplicate receipts rejected. Invalid receipts return error. Status transitions to certification.

### E5-3: Build App Store / Google Play webhook handlers
[BLOCKED BY E5-2]
`POST /api/webhooks/app-store`: handle App Store Server Notifications V2 (refunds, revocations).
`POST /api/webhooks/google-play`: handle RTDN via Pub/Sub (refunds, subscription state changes).
On refund: flag report (don't delete — blockchain proof is already anchored).
**AC:** Webhooks verified (signature validation). Refund events handled. Flagged reports visible in admin.

### E5-4: Integrate OpenTimestamps
[BLOCKED BY E1-1]
Elixir module to interact with OpenTimestamps: submit SHA-256 hash → receive pending OTS proof → poll for Bitcoin confirmation → store completed proof. Use `ots-cli` via System.cmd or HTTP calendar servers directly. Batch all photo hashes + signature hashes from a report into a single merkle tree → submit root hash (1 OTS operation per report, not per photo).
**AC:** Hash submitted to OTS calendar. Pending proof stored. Confirmed proof stored after Bitcoin anchor (~4-12 hours). Proof verifiable with `ots verify`.

### E5-5: Build certification Oban worker
[BLOCKED BY E5-2, E5-4]
Triggered after successful payment verification. Steps: 1) compute merkle root of all photo hashes + signature data hashes, 2) submit to OpenTimestamps, 3) store pending proof, 4) transition report to `certified`, 5) trigger PDF generation (E6), 6) send certified report email to both parties. Separate scheduled worker polls OTS for Bitcoin confirmation and updates proof.
**AC:** Payment → certification → PDF → email flow works end-to-end. OTS proof stored. Report status is `certified`.

### E5-6: Build public verification page
[BLOCKED BY E5-5]
`GET /verify/:report_id`: public page showing report certification status. Display: property address, certification date, blockchain anchor status (pending/confirmed), integrity score badge, QR code linking to this page. Allows anyone to upload a photo and verify its hash against the certified hashes.
`POST /api/verify`: accept photo file → compute hash → check against report's photo hashes → return match/no-match with OTS proof.
**AC:** Verification page loads for certified reports. QR code works. Photo hash verification returns correct result.

---

## EPIC 6: PDF Report Generation

> Printable certified report with all evidence. Both parties get a URL.

### E6-1: Build PDF microservice
[BLOCKED BY E0-2]
Python FastAPI microservice (extend or co-locate with E4-1 EXIF service). Endpoint: `POST /generate-pdf`. Accept: report data JSON (photos, signatures, hashes, OTS proofs, integrity scores, property info). Generate PDF with WeasyPrint: cover page (Pruva logo, property address, certification date, QR code), photo pages (organized by room, with notes and integrity badges), signature page (both parties' signatures with IP/timestamp), certification page (blockchain proof details, merkle tree visualization, OTS proof hex). Dockerized.
**AC:** PDF generated with all sections. Photos render correctly. QR code points to verification page. Looks professional when printed.

### E6-2: Build PDF generation Oban worker
[BLOCKED BY E6-1, E5-5]
Triggered after certification. Calls PDF microservice with full report data. Uploads generated PDF to S3. Saves `pdf_s3_key` on report. Generates presigned GET URL for PDF access.
**AC:** PDF auto-generated after certification. Stored in S3. Accessible via presigned URL.

### E6-3: Build public PDF endpoint
[BLOCKED BY E6-2]
`GET /report/:report_id/pdf`: returns redirect to S3 presigned URL for the PDF. Validate report is `certified`. Generate fresh presigned URL on each request (1h expiry). Both parties can access (initiator via auth, reviewer via token).
**AC:** PDF downloadable by both parties. Printable. Presigned URL expires after 1h.

---

## EPIC 7: Notifications & Reminders

> Email and push notifications for all status changes.

### E7-1: Build email templates
[BLOCKED BY E0-4, E1-1]
Swoosh email templates (HTML + plain text) for: report submitted (to reviewer, with review link), photo disputed (to initiator), dispute resolved (to reviewer), both parties approved (to both), payment reminder (to initiator, day 3 and day 6), report certified (to both, with PDF link), report expiring (24h warning), report expired, report stale (30 days no reviewer response). All templates use Gettext for i18n (EN initially).
**AC:** All email templates render correctly. Links work. Plain text fallback readable.

### E7-2: Build push notification module
[BLOCKED BY E0-6, E1-1]
FCM integration via Pigeon or direct HTTP. Push for: photo disputed, both parties approved, payment reminder, report certified. Store FCM device tokens per user. Handle token refresh.
**AC:** Push notifications received on iOS and Android. Tapping notification opens relevant screen.

### E7-3: Build reminder scheduler (Oban cron)
[BLOCKED BY E7-1, E7-2]
Oban cron jobs:
- Every hour: check `submitted` reports where reviewer hasn't opened link after 48h → send reminder (max 3 reminders, track in `last_reminder_at`).
- Every hour: check `payment_pending` reports → send reminders on day 3 and day 6.
- Every hour: check `payment_pending` reports past `expires_at` → transition to `expired`, delete photos from S3.
- Every hour: check `submitted` reports past `stale_at` → transition to `stale`, notify initiator, schedule photo deletion after 7-day grace.
**AC:** Reminders fire at correct intervals. Expiry transitions happen on time. Photos cleaned up from S3.

---

## EPIC 8: Flutter Mobile App

> The primary client for initiators. Camera + annotation + IAP.

### E8-1: Scaffold Flutter project
[BLOCKED BY E1-7]
`flutter create pruva`. Set up: `flutter_localizations` + `intl` with ARB files (EN default), `dio` for HTTP, `flutter_secure_storage` for JWT, `provider` or `riverpod` for state management, app theme (clean, professional — white/blue/gray palette).
**AC:** App builds and runs on iOS simulator and Android emulator. Localization framework works. API client connects to backend.

### E8-2: Build auth screens
[BLOCKED BY E8-1]
Registration screen: email, password, name, locale picker. Login screen: email, password, forgot password link. JWT stored in secure storage. Auto-refresh on 401. Locale selection saves to user profile.
**AC:** Can register and login. JWT persists across app restarts. Locale changes reflected in UI.

### E8-3: Build report creation screen
[BLOCKED BY E8-2, E3-1]
New report form: role selector (renter/landlord), property address (text input), unit number (optional), reviewer email. Creates report via API. Navigates to photo walkthrough.
**AC:** Report created successfully. All fields validated. Navigates to walkthrough.

### E8-4: Build camera + photo walkthrough screen
[BLOCKED BY E8-3, E2-1]
Full-screen camera with: room tag selector (dropdown: kitchen, bathroom, bedroom 1-4, living room, hallway, exterior, garage, other), capture button, gallery of taken photos per room. On capture: extract EXIF metadata (timestamp, GPS, device info), compute SHA-256 hash on device, save locally. Photo preview with retake option.
**AC:** Camera works on both platforms. EXIF extracted. Hash computed. Photos saved locally per room.

### E8-5: Build photo annotation overlay
[BLOCKED BY E8-4]
Finger-draw overlay on captured photos. Tools: freehand draw (red pen), circle, arrow. Undo/redo. Save annotated version as separate image. Upload both original and annotated to S3.
**AC:** Annotations draw smoothly. Undo works. Both original and annotated versions uploaded.

### E8-6: Build offline photo capture + sync
[BLOCKED BY E8-4]
When offline: photos saved to local storage with all metadata. When connection restored: background sync uploads all pending photos via presigned URLs. Progress indicator. Retry on failure. Queue persists across app restarts.
**AC:** Photos captured offline. Sync completes when online. No data loss on app kill during sync.

### E8-7: Build photo quality check (on-device)
[BLOCKED BY E8-4]
Before accepting a photo: check for blur (Laplacian variance on grayscale), check for darkness (mean pixel value), check minimum resolution (1024x768). Warn user with option to retake or keep.
**AC:** Blurry photos trigger warning. Dark photos trigger warning. Low-res photos rejected. User can override blur/dark warnings.

### E8-8: Build report review screen (initiator view)
[BLOCKED BY E8-3, E3-4]
View report with all photos organized by room. Show review status per photo (pending/approved/disputed). Display dispute comments. Allow retake of disputed photos. Submit revisions.
**AC:** Disputes visible with comments. Can retake and resubmit. Status updates reflected.

### E8-9: Build e-signature screen
[BLOCKED BY E8-8, E3-6]
When all photos approved: signature screen. Type-your-name input + legal consent text + "I agree" button. Capture IP address. Show signature from other party if already signed. Display consent text in user's locale.
**AC:** Signature captured with name, IP, timestamp. Consent text displayed. Both signatures shown when complete.

### E8-10: Build IAP purchase flow
[BLOCKED BY E8-9, E5-2]
When both signed (status `payment_pending`): show payment screen. Use `in_app_purchase_2` Flutter plugin. Display certification benefits. Purchase $9.99 consumable. Send receipt to backend for verification. Show success → certification in progress.
**AC:** IAP purchase completes on both platforms (sandbox). Receipt validated by backend. Report transitions to certified.

### E8-11: Build report status + history screen
[BLOCKED BY E8-3]
List all user's reports with status badges and property address. Tap to view details. For certified reports: show PDF link, verification QR code, integrity score badge. For expired: show "redo" option.
**AC:** All reports listed with correct status. Certified reports show PDF and QR. Expired reports allow redo.

### E8-12: Build push notification handling
[BLOCKED BY E8-1, E7-3]
Register FCM token on login. Handle foreground and background notifications. Tap notification → navigate to relevant report. Badge count for pending actions.
**AC:** Notifications received in foreground and background. Tapping navigates correctly.

---

## EPIC 9: Admin Dashboard

> Moderation queue for flagged photos. Adapted from Fuuu admin.

### E9-1: Scaffold admin Next.js project
[BLOCKED BY E1-7]
Adapt Fuuu `/admin/` project structure. Admin auth (separate JWT or basic auth). IP allowlist. Dashboard layout with sidebar navigation.
**AC:** Admin app runs locally. Auth works. IP allowlist enforced.

### E9-2: Build flagged photos review queue
[BLOCKED BY E9-1, E4-5]
List photos with `integrity_status = flagged`. Show: photo image, integrity_details (EXIF anomalies, Reality Defender score, quality issues), report context (property, initiator). Actions: approve (override to verified), reject (delete photo, notify initiator), request retake.
**AC:** Flagged photos listed. Admin can approve/reject/request retake. Actions update photo and notify user.

### E9-3: Build report management view
[BLOCKED BY E9-1]
List all reports with filters: status, date range, integrity score. View report details: photos, signatures, certification status. Ability to flag/unflag reports. Audit trail of all admin actions.
**AC:** Reports filterable and viewable. Admin actions logged in audit trail.

### E9-4: Build audit trail
[BLOCKED BY E9-1, E1-2]
`admin_audit_logs` table (adapt from Fuuu): admin_id, action, resource_type, resource_id, ip_address, details (jsonb), created_at. Log all admin actions: photo approve/reject, report flag/unflag.
**AC:** All admin actions logged. Audit trail viewable in admin dashboard.

---

## EPIC 10: Internationalization (i18n)

> Translate all user-facing content to ES, FR, DE, JA.

### E10-1: Extract and translate backend strings
[BLOCKED BY E7-1]
Extract all Gettext strings from Phoenix (email templates, error messages, LiveView reviewer page). Professional translation of legal text (e-signature consent, ToS summary displayed at signing). AI-assisted + human-reviewed translation for UI strings. Create PO files for: es, fr, de, ja.
**AC:** All backend strings translated. `mix gettext.extract` shows no untranslated strings. Legal text professionally reviewed.

### E10-2: Extract and translate Flutter strings
[BLOCKED BY E8-11]
Extract all ARB strings from Flutter app. Translate to es, fr, de, ja. Include: all screen labels, error messages, room tag names, status labels, onboarding text, IAP descriptions.
**AC:** App displays correctly in all 5 languages. Date/number formatting locale-aware. No hardcoded English strings.

### E10-3: Translate email templates
[BLOCKED BY E10-1]
All email templates translated. Template selection based on recipient's locale (user profile locale or report locale for reviewers).
**AC:** Reviewer in France receives French email. User in Japan receives Japanese push notification text.

### E10-4: Localize PDF report
[BLOCKED BY E6-1, E10-1]
PDF section headers, legal text, certification labels, and integrity badge labels translated. Font support for Japanese (Noto Sans JP). Date formatting per locale.
**AC:** PDF renders correctly in all 5 languages. Japanese characters render with correct font.

---

## EPIC 11: Expiry, Cleanup & Edge Cases

> Background jobs to handle expired, stale, and orphaned data.

### E11-1: Build report expiry worker
[BLOCKED BY E7-3]
Oban cron job (hourly): find `payment_pending` reports past `expires_at`. Transition to `expired`. Delete photos from S3. Send expiry notification to initiator. Keep report metadata for 90 days.
**AC:** Expired reports cleaned up. Photos deleted from S3. Initiator notified.

### E11-2: Build stale report worker
[BLOCKED BY E7-3]
Oban cron job (hourly): find `submitted` reports past `stale_at` (30 days). Transition to `stale`. Notify initiator. Schedule photo deletion after 7-day grace period.
**AC:** Stale reports detected and flagged. Initiator notified. Photos deleted after grace period.

### E11-3: Build OTS confirmation poller
[BLOCKED BY E5-4]
Oban scheduled job (every 6 hours): find certified reports with pending OTS proofs. Poll OpenTimestamps for Bitcoin confirmation. Update proof from pending to confirmed. This is non-blocking — reports are already certified, this just upgrades the proof.
**AC:** Pending proofs upgraded to confirmed within 24h of Bitcoin anchor. Confirmed proofs stored.

### E11-4: Build data deletion / GDPR handler
[BLOCKED BY E1-3]
API endpoint: `DELETE /api/account`. Deletes user account. For uncertified reports: delete all data (photos, metadata). For certified reports: anonymize personal data (replace name/email with "Deleted User"), keep photos and blockchain proof (immutable). Send confirmation email before deletion.
**AC:** Account deleted. Uncertified data purged. Certified reports anonymized. Blockchain proofs preserved.

---

## EPIC 12: Testing & Polish

> End-to-end testing, bug fixes, performance.

### E12-1: Backend test suite
[BLOCKED BY E5-5]
Comprehensive ExUnit tests: auth flow, report lifecycle (draft → certified), photo upload + integrity pipeline, e-signature flow, IAP receipt validation (mocked), OTS integration (mocked), expiry/stale workers, GDPR deletion. Aim for 80%+ coverage.
**AC:** `mix test` passes. Coverage report shows 80%+ on core modules.

### E12-2: Flutter integration tests
[BLOCKED BY E8-11]
Flutter integration tests: full walkthrough flow (create report → take photos → submit → review → sign → pay → certified). Test offline sync. Test IAP flow (sandbox). Test all 5 locales render correctly.
**AC:** Integration tests pass on both iOS and Android simulators.

### E12-3: LiveView reviewer page testing
[BLOCKED BY E3-6, E10-1]
Test reviewer flow end-to-end: open link → view photos → dispute → re-review → approve → sign. Test in all 5 locales. Test on mobile browsers (Safari, Chrome). Test with expired/invalid tokens.
**AC:** Reviewer flow works on all target browsers and locales. Invalid tokens handled gracefully.

### E12-4: Load testing
[BLOCKED BY E1-10]
k6 or Locust load test: simulate 100 concurrent report creations, 500 photo uploads, 50 concurrent review sessions. Identify bottlenecks. Optimize database queries (add missing indexes if needed).
**AC:** System handles target load without errors. P95 response time < 500ms for API endpoints.

---

## EPIC 13: App Store Submission & Launch

> Ship it.

### E13-1: App Store submission (iOS)
[BLOCKED BY E12-2, E0-1]
Prepare: app icons, screenshots (all 5 locales), app description (all 5 locales), privacy nutrition labels, IAP product description. Submit to App Store review. Address any review feedback.
**AC:** App approved and live on App Store.

### E13-2: Google Play submission (Android)
[BLOCKED BY E12-2, E0-1]
Prepare: app icons, feature graphic, screenshots (all 5 locales), store listing (all 5 locales), data safety form, IAP product. Submit to Google Play review.
**AC:** App approved and live on Google Play.

### E13-3: Landing page + SEO
[BLOCKED BY E5-6]
Landing page at pruva.app (or similar): hero section explaining value prop, how it works (3-step visual), pricing, FAQ, download links. Localized pages for /es, /fr, /de, /ja. SEO-optimized for: "protect security deposit photos", "move in condition report app", "blockchain photo certification".
**AC:** Landing page live. Indexed by Google. App store links work.

### E13-4: Product Hunt + Reddit launch
[BLOCKED BY E13-1, E13-2]
Prepare Product Hunt listing. Draft Reddit posts for r/landlord, r/tenants, r/realestate, r/apartmentliving. Coordinate launch day.
**AC:** Product Hunt and Reddit posts live. Initial user feedback collected.
