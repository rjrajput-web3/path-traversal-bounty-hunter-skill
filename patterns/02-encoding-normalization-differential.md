# Encoding and normalisation differentials

## Root cause

The validator and the filesystem disagree about the same string: double URL encoding (`%252e%252e%252f`), Unicode overlong or compatibility forms, backslashes treated as separators on Windows but not by the check, trailing dots/spaces stripped by the OS, or a framework that decodes after the route guard ran. Each layer looks correct alone; the gap between them is the bug.

## Detection

- Note every decode/normalise step between the request and the open call, in order.
- Probe one differential at a time against your own marker: double-encoded, backslash, unicode slash/dot forms, trailing dot.
- Record which layer transformed the value (echo in errors/logs) instead of guessing.

## Proof bar

The marker file served through a form the validator explicitly allowed, with the single-encoded control request rejected. That contrast is the finding.

## Fix

Decode once at the edge, canonicalise, and validate the final resolved path in one place. Reject backslashes and control characters in file names unless the product truly needs them.
