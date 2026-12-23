---
name: path-traversal-bounty-hunter
description: Audit path traversal and local file inclusion bugs (dot-dot escapes, encoding differentials, archive extraction, absolute-path joins, tenant storage keys) with own-marker proof.
---

# Path Traversal Bounty Hunter

## When to use

Any feature that turns a request value into a file path: downloads,
exports, report/template selection, language packs, image resizing,
archive import/restore, backup download, static-file serving, and
per-tenant object storage. The sink often sits in a worker or a
storage helper, not the controller.

## Workflow

1. **Map every path construction first.** Input, base directory or
   prefix, join helper, decode/normalise steps in order, and who
   the process runs as. Fill `templates/PATH-MAP.md` before probing.
2. **Plant your own marker.** A harmless file you own, one level
   outside the base (or in your second tenant account). Every proof
   in this kit is that marker, never a real config or credential.
3. **One differential at a time.** Plain `../`, then encoding,
   backslash, absolute path, archive entry. A blocked probe tells
   you which layer works; note it instead of spraying variants.
4. **Check every layer that could stop you.** Canonicalisation,
   prefix checks with separator boundaries, opaque IDs, chroot or
   container mounts, object-store policies, signed-URL scope. If a
   layer genuinely stops exploitation, say so and drop the claim.
5. **State the real reach.** Which directories or tenants the
   process can actually read/write, shown with your marker at the
   boundary you crossed. "Could read /etc/passwd" without proof
   of that reach is a guess.
6. **Report with requests.** Baseline inside-file request,
   traversal request, marker response, mitigations checked. Use
   `templates/REPORT-TEMPLATE.md`.

## Rules

- Own markers only; smallest proof that settles it. Clean up any
  file you wrote and say so.
- Never read real credentials, other users' or tenants' files, or
  overwrite existing files to prove write access.
- A WAF block or a 500 is not a mitigation and not a finding.
  The path construction is.
- Depth-spraying `../../../../` to the filesystem root is noise;
  one controlled step past the boundary proves the class.
