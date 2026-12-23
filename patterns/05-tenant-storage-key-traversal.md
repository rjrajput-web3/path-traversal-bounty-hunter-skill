# Tenant storage-key traversal (object stores and scoped folders)

## Root cause

Files live under a per-tenant prefix (S3 key `tenants/<id>/...`, a scoped folder, a signed-URL path), and the user-controlled remainder can walk out of the prefix with `../` or an absolute key. The same class covers download endpoints that check the tenant in the URL but build the path from a body field. Impact is another tenant's files, so proof uses two accounts you own.

## Detection

- Map how the tenant prefix is built and which parts of the final key/path the user controls.
- With account A, upload a marker; with account B, request it via traversal out of B's prefix. Also test the reverse direction and list operations.
- Check signed URLs: does the signature cover the full key or only the prefix?

## Proof bar

Account B reading account A's marker through the traversal, with both requests shown. Never touch a real third tenant's data to prove it.

## Fix

Build keys server-side from the authenticated tenant plus an opaque file ID; if names are user-visible, canonicalise and enforce the prefix boundary on the final key, and sign the full key.
