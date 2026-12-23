# Path Traversal Audit Checklist

Run before you report. Every box is a claim your report makes.

- [ ] Path construction mapped: input, base/prefix, join helper,
      decode/normalise order, process user (PATH-MAP).
- [ ] Baseline captured: known-inside file and nonexistent path
      responses recorded (status, size, error text).
- [ ] Marker is yours, harmless, and outside the boundary (or in
      your second tenant account). No real data read or written.
- [ ] One differential at a time: plain `../`, encoding, backslash,
      absolute path, archive entry. Blocked probes noted by layer.
- [ ] Mitigations hunted: canonicalisation, prefix check with
      separator boundary, opaque IDs, container/chroot limits,
      storage policy, signed-URL scope. Each layer that genuinely
      stops you is named in the report.
- [ ] Write claims proven by a new marker file only, never by
      overwriting an existing file; cleanup done and stated.
- [ ] Impact stated as the process's real reach (directories or
      tenants crossed), not "arbitrary file read" in the abstract.
- [ ] Fix is concrete: canonicalise after decode, enforce the base
      boundary, or opaque server-side file IDs, plus a regression
      test per variant that worked.
- [ ] Scope respected: only authorised targets, no other users'
      or tenants' data touched.
