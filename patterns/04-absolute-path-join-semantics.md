# Absolute-path and join-semantics escape

## Root cause

Path-join helpers discard the base when the user part is absolute: `path.join(base, '/etc/passwd')`, Python `os.path.join` with a leading `/`, Windows drive (`C:\`) and UNC (`\\host\share`) forms, or a leading `~`/env expansion in a shell-adjacent helper. No `..` is needed; the base is simply never used.

## Detection

- For each path construction, note the language/helper and test an absolute value pointing at your own marker outside the base.
- On Windows targets also try drive-relative (`C:file`) and UNC forms.
- Check URL-style joins too: a user value starting with `//` can turn a relative redirect or fetch into a new host.

## Proof bar

Marker served via an absolute path while relative traversal is blocked, proving the join itself drops the base.

## Fix

Reject absolute user values, strip leading separators/drives, then canonicalise and enforce the base-directory boundary on the final path. Never pass user values to shell-expanding helpers.
