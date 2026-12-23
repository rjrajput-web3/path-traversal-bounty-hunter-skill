# Dot-dot traversal with no canonicalisation

## Root cause

User input is joined onto a base directory and opened without resolving `..` segments, or the check runs on the raw string before decoding/normalisation. Variants: a prefix check on the un-normalised path (`/srv/files/../private` starts with `/srv/files`), a blocklist that removes `../` once so `....//` collapses into `../`, and a check on the filename while the directory part is user-controlled.

## Detection

- Map every file read/write/download/export input and how the final path is built (see PATH-MAP).
- Plant or identify a marker file you own one level outside the base, then request it with one `../` step. Escalate depth only as needed.
- Compare the response for a known-inside file, a known-outside marker, and a nonexistent path: status, size, and error text.

## Proof bar

Your outside-the-base marker returned, tied to the exact request, with the inside-file baseline beside it. A 500 or a generic error page is not impact.

## Fix

Resolve the canonical absolute path after decoding, then require it to stay under the canonical base directory (with a separator boundary). Prefer opaque file IDs mapped server-side. Add regression tests for `../`, `....//`, and encoded forms.
