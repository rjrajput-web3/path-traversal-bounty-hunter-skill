# Path traversal in <feature>

## Summary
One or two sentences: which input, which boundary crossed, what
your marker proved.

## Affected input and path construction
Endpoint/field, base directory or prefix, join helper, and the
decode/normalise order that lets the value escape.

## Steps
1. Baseline request for a known-inside file and response.
2. Traversal request (exact value) and response.
3. Marker observed: your file from outside the base / your other
   tenant account, with the control request that was rejected.

## Impact
The process's real reach: directories or tenants actually crossed,
read vs write, and honest limits (container, read-only mounts,
storage policy).

## Mitigations checked
Canonicalisation, prefix checks, WAF, opaque IDs, signed-URL scope:
what was tested and what each layer did or did not stop.

## Fix
Canonicalise after decoding and enforce the base-directory
boundary on the resolved path, or map opaque file IDs server-side.
Add a regression test with the exact value that worked.
