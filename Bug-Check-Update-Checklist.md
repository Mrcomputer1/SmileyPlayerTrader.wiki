**Note: This page is only really useful if you are one of the core developers of SmileyPlayerTrader (Mrcomputer1 and Semisol).**

1. Identify versions that are affected.
  - Optional: Mark all potential releases with the bug if you are not sure, only recommended with severe glitches.
2. Generate a random ID
3. Update bugs.json `bugs` with:
```json
"id": {
  "link": "GH issue or other",
  "disable": false, // only for critical,
  "notes": "Notes",
  "fixedVersion": "a.b.c" // can be null if none
}
```
4. For every release affected in `versions`, add the bug ID to the array of bugs.
5. If marking all potential releases without testing/any confirmation, repeat the same steps to add a bug with the ID appended `$NotTested` and disable always being `false`

# Marking Fixed
1. Identify the bug object in the `bugs.json`
2. Set `fixedVersion`
3. Follow the release checklist