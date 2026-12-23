# Archive extraction traversal (Zip Slip and friends)

## Root cause

An uploaded archive (zip, tar, jar, docx-as-zip) is extracted entry by entry without checking where each entry lands. Entries named `../../x`, absolute paths, or symlink/hardlink entries followed by files through the link write outside the extraction directory, often into web roots, config dirs, or another tenant's folder.

## Detection

- Check every upload/import/restore flow that unpacks an archive, including background workers.
- Build a test archive with one harmless marker entry one level above the target dir, plus a symlink variant if links are extracted.
- Verify where the marker landed and whether it is reachable; clean it up and say so in the report.

## Proof bar

Your marker written outside the extraction directory, with the entry name and final location shown. Overwriting a real config or code file is never needed to prove it.

## Fix

Resolve each entry against the destination and reject anything escaping it; do not extract symlinks/hardlinks, or validate their targets the same way. Extract into a fresh empty directory with least-privilege ownership.
