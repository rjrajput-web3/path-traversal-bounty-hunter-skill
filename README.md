# Path Traversal Bounty Hunter Skill

An agent skill for auditing path traversal and local file inclusion
the way triagers judge it: a `../` in a parameter is a lead, not a
finding. This kit is the proof chain: how the final path is built,
which layer decodes or canonicalises, where the boundary actually
is, and the marker file only you planted that proves you crossed it.

Most traversal reports die as "that path is validated", "the
container has nothing in it", or a screenshot of an error page.
The ones that pay show the exact request, their own marker from
outside the base directory, and the real reach of the process.

## Quickstart

```bash
git clone https://github.com/rjrajput-web3/path-traversal-bounty-hunter-skill.git
cd path-traversal-bounty-hunter-skill
python3 -m unittest discover -s tests -v   # 6 self-tests
```

Then load `SKILL.md` into your agent, fill in
`templates/PATH-MAP.md` for the target, and run
`checklists/PATH-TRAVERSAL-AUDIT-CHECKLIST.md` pattern by pattern.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | Agent workflow: map path construction, plant a marker, prove the crossing, report |
| `patterns/` | 5 path-traversal patterns: root cause, detection, proof bar, fix |
| `checklists/PATH-TRAVERSAL-AUDIT-CHECKLIST.md` | Run-before-you-report checklist |
| `templates/PATH-MAP.md` | Per-input path construction map |
| `templates/REPORT-TEMPLATE.md` | Report shape with request-level proof |
| `tests/` | Self-tests for kit structure |

## The 5 patterns

1. Dot-dot traversal with no canonicalisation (prefix-check bypass)
2. Encoding and normalisation differentials between validator and OS
3. Archive extraction traversal (Zip Slip, symlink entries)
4. Absolute-path and join-semantics escape (base silently dropped)
5. Tenant storage-key traversal (object-store prefix escape)

## License

MIT. Test only systems you own or are authorised to test.
Prove traversal with a marker file you planted yourself. Never
read real credentials or other users' files, never overwrite
existing files, and clean up anything you write.
