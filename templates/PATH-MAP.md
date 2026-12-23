# Path Map

One row per input that becomes a file path or storage key.

| Input (endpoint/field) | Base dir / prefix | Join helper | Decode/normalise steps (in order) | Process user | Read or write | Notes |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

## Per-sink notes

- Canonicalisation present? Prefix check on raw or resolved path?
  Separator boundary enforced (`/srv/files2` vs `/srv/files`)?
- Absolute values rejected? Backslashes, drives, UNC handled?
- Archive extraction: entry names and symlink targets checked?
- Tenant prefix built from session or from a request field?
  Signed URL covers the full key or only the prefix?
- Your marker location and cleanup status:
