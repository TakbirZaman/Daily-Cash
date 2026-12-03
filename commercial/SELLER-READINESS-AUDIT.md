# Commercial readiness audit

Audit date: 2026-12-03  
Scope: README, Supabase schema and client configuration. No Supabase project or mobile build was accessed.

## Product summary
Offline-first personal ledger for Android, with Flutter, Supabase authentication/Postgres, row-level security, PDF/Excel exports and English/Bangla localization.

## Positive implementation evidence
The inspected schema enables RLS on transactions and defines authenticated-user policies for select, insert, update and delete. The client configuration documents use of the public anon key and explicitly warns against shipping the service-role key.

## Release blockers and risks
- Verify the deployed Supabase schema and RLS policies match the repository version; source SQL alone does not prove production configuration.
- Test two-user isolation, unauthenticated access, insert spoofing, update ownership, delete ownership and offline queue replay against a disposable Supabase project.
- Define conflict handling for multi-device edits, retries, duplicate IDs, account deletion and sign-out while pending writes exist.
- Confirm backup/export, restore, retention and privacy policy behavior. Avoid claiming "no data loss" without power-loss and sync failure evidence.
- Confirm release signing key custody, APK provenance, versioning and upgrade behavior.
- Pin and audit Flutter/Dart dependencies; run clean Windows build/test and Android release checks.
- Ensure analytics/logging do not expose transaction notes or financial details.

## Commercial packaging
Position as a personal ledger, not accounting/tax software. Include a privacy explanation, offline/sync behavior, data export instructions, limitations and supported Android versions.

## Status
**Promising beta; backend deployment and sync/security acceptance still required.** No production Supabase configuration was verified in this audit.
