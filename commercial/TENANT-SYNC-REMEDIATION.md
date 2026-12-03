# Tenant-Scoped Sync Remediation

Branch: `commercial/tenant-safe-sync`

## Implemented

Queued transaction deletions now include both the transaction ID and the active authenticated user's ID in the Supabase delete filter. Ledger writes also reject non-finite, zero, negative, or unsupported transaction values before queueing. Server and local-row decoding rejects invalid amounts so corrupt data cannot enter totals:

```dart
.delete().eq('id', id).eq('user_id', uid)
```

The server fetch already filters by `user_id`, and queued upserts include `user_id` in the row. This change makes the delete path consistent and adds defense in depth alongside Supabase Row Level Security (RLS).

## Changed file

- `lib/services/ledger_service.dart`
- `lib/models/transaction_model.dart`
- `test/logic_test.dart`

## Verification still required

- Confirm RLS is enabled on `transactions`.
- Verify select/insert/update/delete policies restrict rows to `auth.uid() = user_id`.
- Test two accounts: one account must never read, update, or delete the other's rows.
- Test offline delete followed by reconnect and sync.
- Run `flutter test` to execute the added invalid-amount decoding tests.

No Flutter tests or live Supabase checks were run as part of this branch update.
