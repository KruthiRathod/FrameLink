# FrameLink v0.1.0

A conservative, read-only media relink mapper for finding moved/offline footage in explicitly selected folders. A unique full SHA-256 match is the only **verified relink path**. A unique filename and byte count is a tentative candidate, not proof. Identical copies at multiple locations are ambiguous until the editor chooses the intended location.

FrameLink does not edit the source media, project files, timelines, bins, NLE settings, cloud accounts or live DaVinci Resolve sessions. It only produces a report.

## Usage

Python 3.10 or newer; no third-party runtime dependencies. Run from a checkout:

```bash
python -m framelink scan offline.csv --root "/new/media" --root "/backup/media" --output relink-map.json
python -m framelink scan offline.json --root "/new/media" --output relink-map.csv
```

Repeat `--root` to include every intended search area. Existing output files are never overwritten; output must be outside the search roots. Omit `--output` for stdout, optionally select `--format csv` or `--format json`. `--quiet` suppresses per-file hashing progress. Report generation requires no network service. Reading files from an already mounted cloud-drive root may cause that provider to download media; select roots deliberately.

Optional installation with available build-time setuptools: `python -m pip install .`, then `framelink scan ...`.

### Input inventory

CSV with these headings (UTF-8, optional BOM):

```csv
path,basename,size_bytes,sha256
D:/Originals/C001.mov,C001.mov,4096,
D:/Originals/C002.mov,C002.mov,2048,
```

Fill the SHA-256 field with the **original verified** 64-hex digest when available. Blank fields remain unknown; do not invent hashes or compute an expected hash from an unverified found candidate. Basename can be omitted or derived from the original path. Size must be a nonnegative byte count. CSV fields containing commas must be quoted.

JSON is a list of records or an object containing exactly one supported array key: `files`, `items`, `media`, or `records`.

```json
[
  {"path": "D:/Originals/C001.mov", "size_bytes": 4096},
  {"path": "D:/Originals/C002.mov"}
]
```

Aliases: original_path/path/source_path/file_path/absolute_path (or relative_path if these are absent); basename/filename/file_name/name; size_bytes/size/bytes; sha256/sha256sum/hash. Conflicting aliases, invalid hash fields, inconsistent basename and duplicate original paths are rejected. Unknown fields are ignored. The offline original path is opaque text and is never accessed by FrameLink. The inventory itself is excluded from candidates.

### Reading the report

| Status | Meaning |
|---|---|
| strong_hash | Exactly one matching SHA-256 (and size if supplied); verified_relink_path populated. |
| ambiguous_hash | Multiple matching hashes; manually choose intended copy. |
| hash_size_conflict | Hash matches but the recorded byte count disagrees; fix inventory. |
| hash_mismatch | Filename/size candidate has a different hash, not a valid relink. |
| tentative_metadata | Single basename and size match but no original hash. Review manually. |
| ambiguous_metadata | Multiple filename and size matches. |
| tentative_name_only / ambiguous_name_only | No source digest or size. Never verified. |
| metadata_mismatch / missing | No qualifying candidate. |
| hold_incomplete_scan | Read errors or tree changes prevent a complete result; no verified paths. |

The JSON contains report-level scan errors, warnings, counts, each original path, qualifying candidates, the reason, and the verified relink path where applicable. CSV is a flattened mapping with candidates encoded as JSON. Use a CSV viewer or import all columns as text in spreadsheets; filenames and paths are untrusted text, not formulas.

For DaVinci Resolve: preserve a project backup, review the `strong_hash` mappings, then use Resolve's normal media-pool relink controls manually for the intended clips. Folder-level relink can affect many files; confirm what will change before applying it. Verify the timeline’s picture, original audio, source ranges and frame rates afterwards. The CSV is a review/relink plan, not an official Resolve-import format, EDL, or automatic timeline modification. Do not use tentative, ambiguous or held candidates as verified replacements.

Exit code 0 means the scan completed (some mappings may still be missing/ambiguous), 2 means incomplete scan with a HOLD report, 1 means invalid input or operation failure; 130 means interruption.

## Safety and limits

- File hashes use SHA-256 over every byte, not visual/pixel/audio equivalence. A verified hash does not guarantee that the clip belongs to a specific timeline edit.
- If any record has an original SHA-256, all regular selected files are hashed to find renamed copies and duplicate content. Without hashes, only filename and optional byte count are compared.
- Basename comparison is case-insensitive and Unicode NFC-normalized for portability. Metadata comparisons alone remain tentative.
- Symlinks, Windows reparse points/junctions, sockets and other non-regular files are skipped; symlink roots are rejected. No external path is followed merely because it appears in an offline inventory.
- Overlapping selected roots are deduplicated by canonical path. Separate paths to identical content remain ambiguous. A file or directory changed during the scan or a read error holds all verified matches conservatively.
- Source files are not opened for writes. Scanning can take time and produce storage/provider reads; use stable idle media and choose roots deliberately. Not hardened against a hostile local process racing filesystem mutations, and not a filesystem snapshot.
- No GUI, cloud API, automatic relinking, proprietary editor integrations or installer in this version.

## Test

```bash
python -m unittest discover -s tests -v
```

Tests use synthetic local files only. Hosted Windows/Linux CI configuration is included. Actual remote drives, physical media, and Resolve relink behavior are not certified by these tests.
