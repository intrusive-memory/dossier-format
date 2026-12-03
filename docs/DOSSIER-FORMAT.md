---
type: specification
state: released
formatVersion: 3
updated: 2026-12-03
---

# The dossier format, version 3

A **dossier** is one dramatic character, as a folder: a `.dossier` bundle
holding the character's description, images, voice and a self-contained HTML
page, inventoried by `manifest.json`. Since 2.1.0 a bundle can hold a **location**
instead: its description and its plates, the empty sets a scene is painted onto (§16).
A project's locations are declared in its `PROJECT.md` and shown together on one
synthesized **LOCATIONS page** (§16.6). Every section but §16 is about a character bundle
unless it says otherwise.

This document is normative. It implements [REQUIREMENTS.md](../REQUIREMENTS.md)
(DF-1 to DF-102); the requirement each section satisfies is cited in brackets.
Decisions D1–D10 and the evidence behind every property are in
[PROPERTY-INVENTORY.md](PROPERTY-INVENTORY.md).

Machine-readable parts: [`schemas/`](../schemas) (JSON Schema 2020-12) and
[`data/`](../data). Where this text and a schema disagree, this text wins and
the schema is a bug.

## 1. Conventions

- **MUST, MUST NOT, SHOULD, MAY** are used as in RFC 2119.
- **Reader** opens and reads a bundle. **Writer** creates or changes one.
  **Validator** reports on one without changing it. **Renderer** produces the
  page. An implementation may be any subset. [§2]
- **Timestamps** are RFC 3339 in UTC with a `Z` suffix and whole seconds:
  `2026-10-19T17:04:00Z`.
- **Hashes** are SHA-256, written as 64 lowercase hexadecimal characters.
  `<sha8>` is the first 8 of them. A file's hash is of its bytes as stored.
- **Metadata** in a PNG means the chunks of type `tEXt`, `zTXt`, `iTXt`, `eXIf` and
  `tIME`. No other chunk is metadata, and those that affect rendering, such as
  `iCCP`, `gAMA` and `sRGB`, are kept. §4 says when it may be removed. [DF-18]
- **Paths** inside the bundle are relative to the bundle directory, use `/`,
  and are stored unencoded (spaces as spaces). A path MUST NOT be empty,
  start with `/`, or contain an empty, `.` or `..` segment. [DF-5, DF-21]
- **Project-relative paths** (in provenance: `copiedFrom`, `source`) are
  relative to the **project directory**: the directory holding `CAST.md`, or, in a
  project with no `CAST.md`, the directory holding `PROJECT.md` (§16.2).
- **No absolute paths** anywhere in a bundle: not in the manifest, not in
  `CHARACTER.md`, not in the page. A path from another machine is noise to
  every other reader.

## 2. Names [DF-1 to DF-6]

A character has **one name**: its screenplay cue, uppercase. The same string
is the `CAST.md` `character:`, the bundle name (without `.dossier`), the
manifest's `character`, the `CHARACTER.md` `character:`, and the
`<CHARACTER>` part of every file name. There are no slugs.

**Canonicalization,** applied to every name read from a screenplay, typed in,
or found in `CAST.md`:

1. Remove a leading Fountain `@`. Then remove, repeatedly and in any order, a
   trailing parenthetical (`(V.O.)`, `(O.S.)`, `(CONT'D)`, …) and a trailing `^`
   (Fountain's dual-dialogue mark), trimming whitespace after each.
2. Trim; collapse every run of whitespace to one space.
3. Uppercase (Unicode default case mapping).
4. Normalize to NFC. Punctuation, digits and accents are kept.

A name that is empty after canonicalization, contains `/` or `:`, or starts
with `.` is an **error** (`E-NAME`). So is a bundle whose manifest `character`
isn't already canonical, which is to say canonicalizing changes it. A `CAST.md`
member without a dossier isn't checked. Nothing is silently substituted. A
writer MUST refuse to create a bundle whose name differs from an existing
bundle's only by case.

| Input | Canonical name |
|-------|----------------|
| `Mitch` | `MITCH` |
| `@McCowley` | `MCCOWLEY` |
| `BILLY (V.O.)` | `BILLY` |
| `BILLY (CONT'D) (O.S.)` | `BILLY` |
| `Aunt   Stanley` | `AUNT STANLEY` |
| `mccowley's wife` | `MCCOWLEY'S WIFE` |
| `CB#1` | `CB#1` |
| `josé` | `JOSÉ` (NFC) |
| `DUKE^` | `DUKE` |
| `DUKE (V.O.) ^` | `DUKE` |
| `AC/DC` | error `E-NAME` |
| `.HIDDEN` | error `E-NAME` |

## 3. Discovery [DF-7 to DF-12, DF-63, DF-80, DF-96]

- **`CAST.md`** is a Markdown file. Its YAML front matter, between `---` lines at
  the top, has `type: cast`, `schemaVersion: 1` and a `cast` list, and each entry
  of the list is a **member**.
- Discovery starts at `CAST.md`. A member with a dossier has a `manifest:`
  path, relative to the directory holding `CAST.md`. Nothing is found by
  scanning directories.
- The bundle is the directory `<CHARACTER>.dossier` containing that
  manifest. The manifest's `character` MUST equal the directory name without
  `.dossier`, and MUST equal the member's `character` (`E-NAME-MISMATCH`).
- **Resolving a pointer.** Split the `manifest:` value on `/`, drop empty and
  `.` segments, and let each `..` remove the segment before it, without reading
  the disk or following links. Compare the result with the bundle manifest's
  path relative to the same directory, as NFC strings, case-sensitively. A
  member **points at** a bundle when they are equal.
- **`W-POINTER`:** a member's `manifest:` doesn't lead to a manifest: its last
  segment isn't `manifest.json`, or neither that file nor its directory exists.
  Where the directory exists but the manifest is missing or unreadable, it is
  `E-MANIFEST`. A pointer that reaches a manifest is never `W-POINTER`, and any other
  fault has its own code: names that disagree are `E-NAME-MISMATCH`, a version 2
  manifest outside a `.dossier` directory is `E-NOT-BUNDLE`, and version 1 is `W-V1`.
- **Names compare exactly,** as NFC strings. `E-NAME-MISMATCH` covers the
  directory name, the manifest's `character`, the `CAST.md` member's `character`
  and `CHARACTER.md`'s `character`. A `CHARACTER.md` with no `character` key has
  nothing to compare, so it isn't `E-NAME-MISMATCH`; a check reports it (§14).
- A member with no `manifest:` has no dossier; that is valid.
- A `.dossier` directory no member points at is an **orphan** (`W-ORPHAN`):
  reported, never loaded, never deleted. A validator looks for orphans only in
  `characters/` beside `CAST.md` and in each directory holding a bundle a member
  points at, not recursively, and for locations as §16.2 says. These are the only
  directory listings the format uses. A `.dossier` directory is an orphan only when no
  entry of either index points at it, so a bundle that `LOCATIONS.md` points at isn't
  one for want of a `CAST.md` member. A writer's *refresh* MAY adopt an orphan whose name equals a member that
  has no `manifest:`, by setting the pointer. It never adopts on a near match.
- Everything for a character lives in its bundle: description, art style
  (§9.1), images, voice and LoRA (§8.4). No copy elsewhere is the authority.
- Where bundles go is the producing tool's setting (conventionally
  `characters/`); the format only requires that `manifest:` points there.

**`CAST.md` fields read** (the format belongs to SwiftReparto): `character`,
`role`, `manifest`, `voicePrompt`, `voices.voxalta`, `language`, `actor`,
`voices.<provider>` for a hosted voice (§7, §8.2), and `displayName` (§5.1).
The format writes none of them except through a `CAST.md` writer.

**Locations** have an index of their own, `LOCATIONS.md`, which `PROJECT.md`'s
`locations` key names (§16.2). Nothing else finds it: not its name, and not its being
beside `CAST.md`. A project's **indexes** are `CAST.md` and, when `PROJECT.md` declares one,
the locations index. A `CAST.md` member points at character bundles only, and a
`LOCATIONS.md` entry at location bundles only (§16.1). Character discovery never reads
`PROJECT.md`.

## 4. The bundle [DF-13 to DF-20, DF-87]

```
<CHARACTER>.dossier/
  manifest.json                     the inventory (§5)
  CHARACTER.md                      the description (§9)
  <CHARACTER>-dossier.html          the page (§11)
  .preview/                         a viewer's previews (§11.1): hidden, outside the inventory
  images/
    portrait-<sha8>.png
    face-<sha8>.png
    view-front-<sha8>.png  view-profile-<sha8>.png  view-back-<sha8>.png
    expression-<variant>-<sha8>.png
  voice/
    <CHARACTER>.vox                 vox-format; holds one or more model sizes
    sample-<variant>[-<model>].m4a  one per sample (§8.2)
    samples.yaml                    optional: the lines to render (§10)
  source/                           sourcePhoto assets
  training/                         training assets
  lora/<CHARACTER>-v<N>.safetensors lora assets
```

- **The bundle is the character's one source of truth,** read and written in
  place. It is not an export.
- **Image names.** A writer names every file it adds under `images/` as
  `<kind>[-<variant>]-<sha8>.png`, from the file's bytes as it adds them. v2 images
  are PNG, except an imported image (one whose `provenance` has `copiedFrom`, §6), which
  keeps the format it was copied in: PNG, named `.png`, or JPEG, named `.jpg`. Re-encoding
  it would change the bytes that `copiedFrom` says were brought in unchanged. [DF-87] A name's `<sha8>` records the bytes when the file was added, and the
  manifest's `sha256` is the authority. So when *refresh* accepts a changed image, the
  file keeps its name and is never renamed, and a name that no longer matches its hash
  isn't a finding (§5.6). [DF-14]
- **Voice names** are the producer's: `voice/<CHARACTER>.vox`,
  `voice/sample-<variant>.m4a`; a sample on a model size other than the
  `.vox`'s default adds `-<model>` (`sample-neutral-0.6b.m4a`). [DF-15]
- **No sidecars.** A generator's sidecar is folded into the asset's
  `provenance` (§6) and stays outside the bundle. A `.json` file in `images/`
  is `W-SIDECAR`. [DF-16]
- **Candidates live outside,** in `<charactersDir>/.generations/<CHARACTER>/`.
  A file enters the bundle when it is selected or explicitly kept. Names in
  `.generations/` that aren't a character name (lowercase, e.g. `scenes`) are
  reserved for other tools. [DF-17]
- **A writer doesn't modify an original** once it is in the bundle, and originals are
  never embedded in the page. The disk is still the truth about an original: a file
  changed by anything else is what the bundle now holds (§5.6). [DF-18]
- **Stripping metadata.** A writer MAY remove metadata (§1) from an image when it
  copies the image in, and at no other time. [DF-18]
  1. It reads any record embedded in the image, for `provenance` (§6), before
     removing anything.
  2. It removes the metadata chunks and keeps every other chunk, its bytes and their
     order. Pixel data is untouched: an image is never decoded and encoded again for
     this.
  3. It takes the `sha256`, `sizeBytes` and the file name's `<sha8>` from the
     stripped bytes.

  A validator doesn't look for metadata, and an image that keeps it is valid. A tool
  sending a reference SHOULD send the bundle's copy, because a hash taken from an
  unstripped copy won't match the file in the bundle (§6, §7).

  Worked example. A 1×1 PNG of 131 bytes, with this signature and these chunks:

  | Chunk | Bytes, in hexadecimal | Kept |
  |-------|-----------------------|------|
  | signature | `89504e470d0a1a0a` | yes |
  | `IHDR` | `0000000d49484452000000010000000108000000003a7e9b55` | yes |
  | `gAMA` | `0000000467414d410000b18f0bfc6105` | yes |
  | `tEXt` | `0000001174455874436f6d6d656e740073796e746865746963f780bf96` | no |
  | `tIME` | `0000000774494d4507ea0b010c0000bd7d3d54` | no |
  | `IDAT` | `0000000a4944415478da6368000000820081da45083b` | yes |
  | `IEND` | `0000000049454e44ae426082` | yes |

  Its hash before is `01cecee74026f0dbcd8435b35b0eb97344413c711d8b1cf727e4e9b493e30f4c`.
  The kept parts are 83 bytes, which hash to
  `6f07d7ae91a541bf681d1acb69834e2f12342c0558b2999d6e7893463c6ce778`. Stored as a
  portrait, the file is `images/portrait-6f07d7ae.png`, and that second hash is what
  `files` records and a reference to it sends.
- **One home for the character's adapter:** `lora/`. A tool that keeps
  adapters elsewhere treats the bundle's as authoritative. [DF-20]
- **Type identifier:** `io.intrusive-memory.dossier`, conforming to
  `com.apple.package`, extension `dossier` (provisional; REQUIREMENTS Q6). A
  bundle shown as a plain folder is still valid. [DF-19]
- **Other files** (any file not listed as an asset) are allowed and
  reported as unclassified (`W-UNCLASSIFIED`), except `samples.yaml`, which
  is a known file without an asset.

## 5. The manifest [DF-21 to DF-31, DF-79, DF-88, DF-89]

`manifest.json` is UTF-8 JSON, pretty-printed with 2-space indentation and
keys sorted, ending in a newline. Schema: [`schemas/manifest-v2.schema.json`](../schemas/manifest-v2.schema.json).

### 5.1 Top level

| Key | Required | Type | Meaning |
|-----|----------|------|---------|
| `manifestVersion` | yes | `2` | The manifest's version (§15). A reader MUST reject an unknown version (`E-VERSION`). |
| `character` | yes | string | The canonical name (§2). In a location bundle, the location's name (§16.1). |
| `dossierType` | no | string | `character` (the default) or `location` (§16). [DF-79] |
| `displayName` | no | non-empty string | How people name the character in prose, captions and prompts (below). [DF-88] |
| `location` | no | object (§16.3) | A location bundle's record. Not defined in a character bundle. [DF-83] |
| `role` | no | tier (§8.3) | A copy of the `CAST.md` role. `CAST.md` wins. |
| `updatedAt` | yes | timestamp | The last write. |
| `generator` | no | `{name, version?}` | The writing tool. |
| `prompts` | no | object (§5.5) | The prompts images are built from. |
| `files` | yes | array (§5.2) | The integrity layer. |
| `assets` | yes | array (§5.4), may be empty | The semantic layer. |
| `manifestChecksum` | yes | hash (§5.3) | |

Unknown top-level keys MUST be preserved by writers and MAY be ignored by
readers. [D10]

**`dossierType`** [DF-79] says which kind of bundle this is. Absent or `character`, it is
a character bundle, and everything in this document applies as written. `location` makes
it a location bundle (§16). Any other value is reserved for a later version, and a reader
reads that bundle as a character bundle, as a 2.0.0 reader would.

**`displayName`** [DF-88] is the name a tool uses for the character in prose, such as
`Agnes` for `AGNES MORROW` or `the captain` for `CAPTAIN`: a caption, a storyboard prompt,
a cast list for people. It is display text. It is never a key, never canonicalized, and
never compared with a file name; the character's one name is still `character` (§2). The
`CAST.md` member's `displayName` wins, as its `role` does, and the manifest's is a copy
for a reader that has no member. When both are present and differ as NFC strings, a
validator reports `W-DISPLAY-NAME`. A member with a `displayName` and no dossier is
nothing to the format. The page doesn't show `displayName` yet (template 0.1.1); as a
member field it is already in the member's hash (§7), so changing it makes the page
stale.

### 5.2 `files`

Every regular file in the bundle except `manifest.json`, hidden files (any
path segment starting with `.`) and symlinks. Each entry has exactly `path`,
`sha256`, `sizeBytes`. Entries are sorted by `path` (byte order of the UTF-8
string). A zero-byte file is refused: a writer MUST NOT write it and a
validator reports `E-ZERO-BYTE`.

This inventory is of the disk, not of `files`. A validator walks the bundle:
`W-UNCLASSIFIED` and `E-ZERO-BYTE` apply to a file in the inventory whether or not
`files` lists it, and neither applies to a hidden file. A file on disk that
`files` doesn't list doesn't change `manifestChecksum`, which is computed from
`files`. An ordinary write doesn't bring a changed or missing listed file back into
line by rewriting its entry, and *refresh* can (§5.6).

**Matching an entry to the disk.** A manifest path compares with a name on disk as
NFC strings, case-sensitively, whatever the file system would open. So an entry in
NFC finds a file whose name on disk is NFD, and an entry that differs from the name
only by case is `E-FILE-MISSING`. A `files` entry for a symlink or for `manifest.json`
is `E-FILE-MISSING`, since neither is in the inventory. A listed hidden file is
checked as any other entry is, for `E-FILE-MISSING` and `E-FILE-HASH`.

**Bundle paths.** Every path recorded in a manifest (`files`, `assets`,
`derivedFrom`, `provenance.references`) is relative to the bundle, with `/` as
its only separator. It is `E-PATH` when it:

- starts with `/`, or has a `:` in its first segment (`C:/x`, `file:///x`), which
  makes it absolute;
- contains a `\`;
- has an empty, `.` or `..` segment (`images//x.png`, `../x`). An empty path is
  an empty segment.

### 5.3 `manifestChecksum`

The SHA-256 of the `files` entries' `sha256` strings, **sorted** (byte order)
and concatenated with no separator, as UTF-8. This is SwiftAcervo's
`CDNManifest.computeChecksum`.

Worked example. Two files:

| path | content | sha256 |
|------|---------|--------|
| `CHARACTER.md` | `# CHARACTER\n` (12 bytes) | `bc987259bf9c3924d17ebcd78cde56315bc965eacc7f8070184b88d35fc845c6` |
| `voice/samples.yaml` | `hello\n` (6 bytes) | `5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03` |

Sorted, `5891…` comes before `bc98…`, so the input is
`5891b5…6be03bc9872…845c6` (128 characters) and
`manifestChecksum` = `a27ac1c9afbdeb3708fd6b86b90977f80d3b01d31bc65a7acb84585c74a30980`.

(Version 1 manifests concatenate in `files` order instead; Appendix A.)

### 5.4 `assets`

A list. Each entry describes one file in `files`, and `path` is unique in the
list. An asset whose `path` has no `files` entry is `E-ASSET-NO-FILE`.

| Key | Required | Type | Meaning |
|-----|----------|------|---------|
| `path` | yes | path | The file. |
| `kind` | yes | kind (§8) | What it is. |
| `status` | yes | `selected` \| `candidate` \| `rejected` | At most one `selected` per `kind` + `variant`, and for `voiceSample` per `kind` + `variant` + `model` (`E-MULTI-SELECTED`). Selecting one demotes the previous selection of that same combination to `candidate`. Nothing is ever deleted implicitly. [DF-26] |
| `variant` | when the kind has variants | string | §8.1. |
| `label` | no | string | Display text. Never a key; never parsed. |
| `storyboardLabel` | no | string | The phrase a storyboard or image tool uses for this image when it sends it as a reference ("the empty set; paint the people into it"). Display text, like `label`: never a key, never parsed, and nothing in the format reads it. Any kind. [DF-89] |
| `createdAt` | yes | timestamp | When the file was made (a generator's own time where known), not when it was added. |
| `provenance` | yes | object (§6) | How it was made. |
| `derivedFrom` | on derived kinds | array (§7) | Its inputs. |
| `accepted` | no | array (§7) | Mismatches the author accepted, so they don't make the asset stale. Not on a `dossier`. [DF-100] |
| `review` | no | object | `{passed: [id], failed: [id], notes, reviewedAt}`; IDs from [`data/review.json`](../data/review.json). Advisory: never blocks selection. |
| `model` | `voiceSample` | `1.7b`, `0.6b`, … | The model size the sample was rendered with. |
| `language` | no | BCP 47 | On a `voiceSample`. Default: the character's first `languages` entry. |
| `sampleText` | `voiceSample` | string | The words spoken. |
| `lora` | `lora` | object | §8.4. |
| `training` | `training` | object | §8.4. |

Unknown asset keys MUST be preserved by writers and MAY be ignored by readers.

### 5.5 `prompts` [D3]

| Key | Type | Meaning |
|-----|------|---------|
| `identity` | string | Who the character is, visually: build, face, hair, skin, signature features and wardrobe-or-state, ending with what is absent ("no tattoos, no jewelry, no glasses"). No framing, expression, gaze or pose. Every `view` and `expression` prompt is built from it. |
| `portrait` | string | The working portrait prompt. The prompt actually sent for the selected portrait is its `provenance.prompt`. |
| `subject` | `man` \| `woman` \| `boy` \| `girl` \| `person` | The noun prompts use for the character. |

A reader's "identity prompt" is `prompts.identity`. How prompts are composed
is the generating tool's.

### 5.6 Writes [DF-13, DF-29, DF-30]

**The disk is the truth.** The files on disk are the source of truth, and the manifest
is an index of them. An edit isn't an alteration until it's saved and the file in the
directory reflects it. `E-FILE-HASH` means the manifest is behind the disk, not that the
file is wrong. Unsaved in-memory state doesn't count: readers and validators judge only
what's on disk.

Write to a temporary file in the bundle, replace `manifest.json` with it,
re-read it, and verify it parses and matches what was written. Only a
conforming writer changes `manifest.json`. Other tools MAY put files in the
bundle (a voice tool writing `voice/<CHARACTER>.vox`); they are unclassified
until a writer's *refresh* adopts them by these rules. An adopted asset has
`status: candidate`, and its `provenance` has `provider: import`.

- `voice/<CHARACTER>.vox` → `vox`.
- `voice/sample-<name>.m4a` → `voiceSample`. If `<name>` ends in `-` followed by a
  size the selected `vox` holds (§8.3), that is the `model` and the rest is the
  `variant`. Otherwise `<name>` is the `variant`, and `model` is the first size in
  the selected `vox`'s `provenance.models`, as a lowercase size (`1.7b`).
- A sample is adopted only when there is a selected `vox`, which gives its
  `derivedFrom`, and `voice/samples.yaml` has an entry for that `variant` and
  `model` (an entry with no `model` matches any), which gives its `sampleText`.
  Otherwise the file stays unclassified and the writer reports why.

**The rescan.** Each write reads the bundle's files again and updates `files`. It adds
an entry for a file in the inventory that `files` doesn't list (§5.2), unless the file is
zero bytes. For a listed file whose bytes don't match, an ordinary write keeps the
recorded `sha256` and `sizeBytes`, and for a listed file that's missing, it keeps the
entry, unless the write itself changed or removed that file. So `E-FILE-HASH` and
`E-FILE-MISSING` stay after an ordinary write. A write that creates, replaces or removes
a file records that.

**What refresh does with a listed file.** It reports each of these by path.

- **A changed file.** *Refresh* is the one way to accept one. It records the file's new
  `sha256` and `sizeBytes`, in place: the file keeps its name and is never renamed. The
  report says when an image's name no longer matches its hash (§4). A selected asset made
  from that file then reads `W-STALE` (§7). A zero-byte file can't be accepted (§5.2).
- **A missing file with no asset.** Refresh drops the entry.
- **A missing file an asset points at.** Refresh refuses, and the entry stays, because
  dropping it would make the asset `E-ASSET-NO-FILE`. How to resolve this is left to the
  implementation.

A missing file also clears when it's put back or a write removes it. A validator's
results don't change.

### 5.7 Update status [DF-64 to DF-66]

A bundle changes over many steps, and a render can take minutes. An **update
marker** tells every other application that a bundle is being updated. It is a
signal, not a lock: it doesn't stop a second writer, and it doesn't change the
single-writer rule in §5.6.

A marker is a file in the bundle's root directory, named `.update-<id>.json`,
where `<id>` is one or more ASCII letters, digits or hyphens, unique to that
update. Its content is a JSON object
([`schemas/update-marker.schema.json`](../schemas/update-marker.schema.json)):

| Key | Required | Meaning |
|-----|----------|---------|
| `writer` | yes | The name of the tool making the update. |
| `startedAt` | yes | When the update began. |
| `expiresAt` | yes | When this marker stops counting if it isn't renewed. |
| `label` | no | One line for a person: what the update is doing. |

Unknown keys are allowed, and a reader ignores them. Being hidden, a marker is
outside `files` and `manifestChecksum`, and a validator doesn't report it (§5.2).

**A writer** SHOULD hold a marker from before its first change to the bundle
until after its last, with these rules:

- It writes the marker to a temporary name that doesn't match
  `.update-<id>.json`, such as `.update-<id>.json.tmp`, and renames it into
  place. It renews a marker the same way, by replacing it with a later
  `expiresAt`.
- It sets `expiresAt` no more than 3600 seconds ahead, and renews before that
  time for as long as the update runs.
- It removes the marker only after it has replaced `manifest.json` for the last
  time. A reader that sees the marker gone may read the bundle at once.
- It removes the marker when the update fails too. It MAY remove another
  writer's marker only when that marker has expired.

A marker SHOULD be left out of version control. Copying a bundle MAY leave its
markers behind.

**A reader** answers one question: is this bundle being updated at time `now`?
The answer is yes when at least one marker in the bundle's root directory is
**active**. A marker is active when its content is a JSON object whose
`expiresAt` is a valid timestamp (§1) and

```
now < expiresAt <= now + 3600 seconds
```

Every other marker is not active: expired, too far ahead, unreadable, or not
the shape above. A file that doesn't match the name isn't a marker. The limit
means a marker from a crashed writer or a wrong clock can't report an update
forever. A reader checks only `expiresAt`, so a marker missing another required
key is still active.

**Worked example.** At `now` = `2026-10-19T17:00:00Z`:

| `expiresAt` | Active | Why |
|-------------|--------|-----|
| `2026-10-19T17:05:00Z` | yes | Five minutes ahead |
| `2026-10-19T18:00:00Z` | yes | Exactly 3600 seconds ahead |
| `2026-10-19T18:00:01Z` | no | More than 3600 seconds ahead |
| `2026-10-19T17:00:00Z` | no | `now` is not before it |
| `2026-10-19T12:00:00+05:00` | no | Not a timestamp under §1 |

## 6. Provenance [DF-28, DF-75, DF-77, DF-90 to DF-92, DF-95]

`provenance` records how a file was made, well enough to make it again.
Every key except `provider` is optional; producers record what they know.
Unknown keys are preserved.

| Key | Kinds | Type | Meaning |
|-----|-------|------|---------|
| `provider` | all | string | `vinetas`, `echada`, `diga`, `personaje`, `manual`, `import`, … `import` means an existing file brought in. |
| `tool` | all | `{name, version?, binary?}` | The program actually run. `binary` is informational and MUST NOT be relied on. |
| `model` | generated | string | As the tool reports it. Not normalized. |
| `models` | `vox` | array of string | The models the `.vox` holds, as the tool reports them. |
| `prompt` | images | string | The prompt sent, before style is applied. |
| `composedPrompt` | images | string | Style and prompt as the engine received them. |
| `style` | images | string | The full style string sent. |
| `artStyle` | images | string | The character's `artStyle` (§9.1) when the image was made: the staleness key (§7). |
| `negative` | images | string | |
| `negativeApplied` | images | boolean | `false` when the engine ignored `negative`. |
| `seed`, `steps` | images | integer | |
| `guidance` | images | number | |
| `width`, `height` | images | integer | The output size in pixels. |
| `engine`, `mode` | images | string | e.g. `flux2`, `textToImage` / `imageToImage`. |
| `durationSeconds` | generated | number | |
| `loras` | images | `[{path, scale, activationKeyword}]` | `path` is a bundle path when it is this character's `lora` asset. |
| `references` | images | array (below) | Every reference image sent. |
| `round` | `portrait` | string | The prompt round (`v3`, `v3-ref`), which a content-hash file name no longer carries. |
| `box` | `face` | `{x, y, width, height}` | A hand-set **face** box (§8.5), not the crop, in source pixels, origin top-left. Absent when detected. |
| `voicePrompt` | `vox` | string | The voice-design prompt. |
| `copiedFrom` | all | project-relative path | Set when the file was brought in unchanged from elsewhere in the project. A `face`, `view` or `expression` with `copiedFrom` isn't derived (§7), and isn't checked for shape (§8.1). |
| `copiedFromSha256` | with `copiedFrom` | hash | The SHA-256 of the file at `copiedFrom` when it was copied (below). [DF-90] |
| `instruct` | `voiceSample` | string | The delivery instruction sent. |
| `instructMethod` | `voiceSample` | string | How `instruct` reached the engine (below). |
| `instructApplied` | `voiceSample` | `yes` \| `no` \| `unverified` | Whether the delivery was honoured, however it was sent. |
| `voiceId` | `voiceSample` | non-empty string | A hosted voice's identifier as sent to the service, whether it came from the member or from inside a `.vox` (§7). Informational: staleness reads `derivedFrom`, never this. When the sample has a `voice` input, the two SHOULD be equal. [DF-91] |
| `creditsUsed` | generated | number ≥ 0 | What the service charged for this generation, in its own units, as it reports them. `0` when it charged nothing, such as for a cached result or a free preview. Informational. [DF-91] |
| `postProcess` | generated | object (below) | Processing applied to the file after it was generated. [DF-92] |
| `source` | all | string | On a `voiceSample`, where the line comes from: project-relative `file:line[-line]`, or `sampleLine`. On another kind, the project-relative path the content came from, which for an imported file is its `copiedFrom`. Informational. [DF-95] |
| `gateOverridden` | any | string | A producing tool's process gate that was skipped. |
| `notes` | any | string | Free text. |

**`instructMethod`** [DF-75] records how the delivery instruction was sent, and
`instructApplied` whether the engine honoured it. The two are independent: neither
implies a value of the other. The known values of `instructMethod` are:

| Value | Meaning |
|-------|---------|
| `parameter` | The instruction was sent as a separate value alongside the text. |
| `audio-tag` | The instruction was written into the text as inline tags that the engine interprets. |

A tool MAY record a word of its own for another method, and a reader MUST accept any
string. `instruct` holds the instruction as sent, whichever the method. A tool that sends
an instruction as audio tags and doesn't check the result writes
`instructMethod: audio-tag` and `instructApplied: unverified`. A sample with no
`instructMethod` says nothing about how its instruction was sent.

**`copiedFromSha256`** [DF-90] is the hash of the source file's bytes when it was copied
in, recorded next to the path it was copied from. It is valid only with `copiedFrom`
(`E-SCHEMA` without it). The file in the bundle has the same bytes unless the writer
stripped metadata as it copied (§4), so `copiedFromSha256` usually equals the file's
`files` hash. Nothing in the bundle is checked against it, because the source is outside
the bundle. A tool MAY compare it with the source to tell whether the source has changed
since. *Migration:* a writer that recorded this hash as `provenance.sha256` before 2.1.0
moves it to `copiedFromSha256`. Until it does, `provenance.sha256` is an unknown key:
preserved, and read as nothing.

**`postProcess`** [DF-92] records processing a tool applied to a generated file after the
generator made it: an audio effect chain on a voice sample, an upscale or a colour grade
on an image. The file in the bundle is the processed one: its `files` hash, its
`derivedFrom` and the rest of its `provenance` describe it as it is now, and `model`,
`prompt` and the like say how the original was made.

| Key | Required | Type | Meaning |
|-----|----------|------|---------|
| `tool` | yes | `{name, version?, binary?}` | The program that did the processing, as `provenance.tool`. |
| `chain` | yes | non-empty string | The processing applied, as the tool identifies it: a name, or a hash of its settings. A tool compares it with its current settings to tell whether a file was processed with them. |
| `dry` | no | project-relative path | Where the unprocessed original is kept, outside the bundle, conventionally under `<charactersDir>/.generations/<CHARACTER>/` (§4). A reader MUST NOT expect it to exist. |
| `notes` | no | string | Free text. |

Processing changes nothing else: a processed sample is stale or current by its
`derivedFrom` alone (§7), and a validator doesn't compare `chain` with anything.
*Migration:* a writer that recorded this as `provenance.machineVoice: {chain, dry, tool}`
moves it to `postProcess`, with `tool` as an object, `{"name": "<the tool string>"}`.

**`references`** [D8]: one entry per image sent, in the order sent.

| Key | Required | Meaning |
|-----|----------|---------|
| `sha256` | yes | The bytes sent. |
| `path` | when known | The bundle path of the asset with that `sha256` at the time of writing; when none has it and the reference's `role` has a current selection, that selection's path (§7). A reader MUST NOT assume the file at `path` has that `sha256`. Never an absolute path. |
| `source` | no | The project-relative path of the image sent, when it isn't in the bundle: a storyboard panel, a reference drawing. Nothing in the format reads it. [DF-95] |
| `role` | no | Why it was sent: `portrait`, `face`, `view:<variant>`, `expression:<variant>`, `plate:<variant>` (§16.4), or a tool's own word. |
| `originalWidth`, `originalHeight`, `effectiveWidth`, `effectiveHeight` | no | As the engine reports them. |

## 7. `derivedFrom` and staleness [DF-27, DF-46, DF-76, DF-77, DF-93, DF-94, DF-100, D4]

`derivedFrom` is an array of input records. Each is one of:

| Shape | Used for |
|-------|----------|
| `{"role": "<role>", "path": "<bundle path>", "sha256": "<hash>"}` | An asset in the bundle, or one that has left it (below). Roles: `portrait`, `face`, `vox`, `description`. |
| `{"role": "castMember", "sha256": "<hash>"}` | The `CAST.md` member, hashed as its canonical JSON (below). |
| `{"role": "bundle", "sha256": "<hash>"}` | The `manifestChecksum` computed over every file except the page itself. |
| `{"role": "template", "version": "<v>", "sha256": "<hash>"}` | The page template. |
| `{"role": "voice", "provider": "<provider>", "voiceId": "<id>"}` | A hosted voice, named by the `CAST.md` member (below). No `path` and no `sha256`. |

| Kind | `derivedFrom` MUST include |
|------|----------------------------|
| `face` | `portrait`, unless the asset is imported (below) |
| `view` | `portrait`, and `face` when it was sent, unless the asset is imported |
| `expression` | `face`, `portrait`, unless the asset is imported |
| `voiceSample` | `vox` or `voice` |
| `dossier` | `description`, `castMember`, `bundle`, `template` |
| `plate` | nothing: a plate isn't derived and is never stale (§16.4) |

**A hosted voice** [DF-76] is one a service keeps, which a tool names by an identifier
instead of holding a file. A `voice` record names it: `provider` is the member's `voices`
key for that service, lowercased as in the normal form below, and `voiceId` is the
identifier the tool sent, a non-empty string. A sample records a `voice` input when the
member's `voices` entry for that provider is a bare voice ID. It records a `vox` input
when the voice ID lives inside a `.vox` file: vox-format has an entry per provider, so a
`.vox` can carry a hosted voice's ID too, and then the `.vox` is the input. A sample made
from a `.vox` never records a `voice` input for the ID inside it.

**Lowercase** [DF-93], here and in the normal form below, means Unicode's default full
lowercase mapping (toLowercase, applied to the whole string), the counterpart of §2's
uppercasing. So `VocalSmith` becomes `vocalsmith` and `VÖX` becomes `vöx`. A `voice`
record's `provider` MUST be lowercase, which is to say that lowercasing it changes
nothing; otherwise it is `E-SCHEMA`. `vöx` is lowercase and `vÖx` isn't. The schema spells
this rule out as a pattern that excludes every code point lowercasing changes, as of
Unicode 17.0; for a code point assigned later, this text decides.

**A malformed `voice` record** [DF-94] is one the schema rejects: it lacks `provider` or
`voiceId`, one of them isn't a non-empty string, or `provider` isn't lowercase. It is
`E-SCHEMA`, and it is also **stale**: it can't match a normal-form key and an element of
its array, so step 2 below fails. A selected asset with one is `W-STALE` when there is a
member to check it against, and a malformed record never makes a voice hosted (§8.3).
With no member it isn't checked, like any `voice` input.

**An imported asset** [DF-77] is a `face`, `view` or `expression` whose `provenance` has
`copiedFrom` (§6): the file was brought in unchanged from elsewhere in the project, not
made from this bundle's assets. It isn't derived. The table above doesn't apply to it, so
it MAY have no `derivedFrom`, and it is never stale: neither its `derivedFrom`, if it has
one, nor its `provenance.artStyle` is compared. Any other kind with `copiedFrom` is read
as before, and a `voiceSample` still needs its input. **A portrait with `copiedFrom` keeps
its `artStyle` check.**

**The hash of a member** is the SHA-256 of the canonical JSON of its normal form,
so it doesn't depend on how `CAST.md` is written, or change when a writer
normalizes the file.

**Normal form** of a member:

- A legacy `voiceDescription` is dropped. If `voicePrompt` is absent or null, its
  value first becomes `voicePrompt`.
- `voices` is always present, `{}` when the member has none. Provider keys are
  lowercased (above). A single string becomes a one-element array. A value that is
  neither a string nor an array of strings is dropped.
- `character`, `role`, `actor`, `gender`, `language`, `voicePrompt` and `manifest`
  are absent when their value is null.
- Every other key is kept with its value, including null.
- **Values.** `character`, `role`, `actor`, `gender`, `language`, `voicePrompt`,
  `manifest` and everything in `voices` are strings, written as their text in
  `CAST.md` (`language: no` is `"no"`). In any other key, at any depth, a plain
  (unquoted) YAML scalar is:
  - null when it is empty, `~`, or `null`, `Null` or `NULL`;
  - a boolean when it is `true`, `True`, `TRUE`, `false`, `False` or `FALSE`;
  - an integer when it matches `-?(0|[1-9][0-9]*)` and fits in a signed 64-bit
    integer;
  - otherwise a string, as written (`1.5`, `0755`, `yes`, `2026-08-01`).

  A quoted scalar is always a string. A writer that keeps these values keeps the
  hash.

**Canonical JSON:** UTF-8, with object keys sorted at every level by the byte
order of their UTF-8 form and no whitespace outside strings. Inside strings the
only escapes are `\"`, `\\`, `\b`, `\t`, `\n`, `\f` and `\r`, and for any other
character below U+0020, `\u00` and two lowercase hex digits. `/` and non-ASCII
characters are written as themselves. An integer is written in decimal.

```yaml
- character: INÉS
  voiceDescription: A low voice.
  voices: {VoxAlta: a/b.vox}
  bio: null
```

has the canonical JSON

```json
{"bio":null,"character":"INÉS","voicePrompt":"A low voice.","voices":{"voxalta":["a/b.vox"]}}
```

and the hash `bf956f8fe4278f30b800f8899b3a634ef1ac15ad101796b31e9d592fa0b73168`.

A `selected` asset is **stale** when any input's `sha256` differs from the current
selected asset of that role, read from its `files` entry (or the current member,
bundle, template), or when that role has no selected asset, or when a `voice` input
(below) is stale, unless the asset has accepted that mismatch (below). A `candidate` or
`rejected` asset is never reported, and neither is an imported asset (above).
The current template is defined in §11. Changing the character's `artStyle` (§9.1)
also makes its images stale: a selected image with a `provenance.artStyle` that differs from the current
front-matter `artStyle` is stale, unless it has accepted that `artStyle` (below). An image
with no `provenance.artStyle` isn't compared. No other character is affected. Stale assets
are flagged (`W-STALE`), never deleted or demoted.

**An input that has left the bundle.** An input's `sha256`, and a reference's (§6), is
the hash of the bytes actually sent. When a required input's bytes are no longer in
the bundle, a writer records that hash, with the path of the current selection for
that role, so a selected asset reads `W-STALE`. A reader MUST NOT assume the file at
`path` has that `sha256`: the hash says what was used, and the path says what holds
that role now.

Worked example (`examples/warnings/W-STALE-input-left-bundle`). A front view was made
from a portrait hashing to `d379657057035f271a8a801d8e5615ab941d4723a3388407b96af712c0d0928a`,
whose file is gone. The selected portrait is now `images/portrait-b4ea7922.png`. The
view records

```json
{"role": "portrait", "path": "images/portrait-b4ea7922.png", "sha256": "d379657057035f271a8a801d8e5615ab941d4723a3388407b96af712c0d0928a"}
```

The selected portrait's `files` entry has the hash
`b4ea7922e4584d539d0db374f8380c3ee7ba42b3f070f080fe296a262d959bfb`. It differs from the
input's, so the view is stale.

**Inputs read from the member.** A `castMember` input and a `voice` input are checked
against the member, not the bundle: the one in the project's `CAST.md` whose `manifest:`
points at the bundle (§3). When there is no member, because the bundle was opened without
a `CAST.md` or no member points at it, neither is checked, and neither makes the asset
stale. A `castMember` input is current when its `sha256` is the member's hash (above).

**A `voice` input**, when there is a member:

1. Take the member's normal form (above) and its `voices` map.
2. The input is current when that map has the key equal to the input's `provider` and
   that key's array has an element equal to the input's `voiceId`. Both compare exactly,
   as strings.
3. Otherwise it is stale. That includes a member whose `voices` has no key for that
   provider.

Only the member's `voices` is read. A change to any other field of the member, such as
`voicePrompt`, doesn't make a sample with a `voice` input stale.

Worked example (`examples/valid/hosted-voice` and
`examples/warnings/W-STALE-input-voice`). A sample of THE NIGHT CALLER records

```json
{"role": "voice", "provider": "vocalsmith", "voiceId": "FIXTURE0VOICE0000001"}
```

and `CAST.md` has

```yaml
- character: THE NIGHT CALLER
  voices: {VocalSmith: FIXTURE0VOICE0000001}
```

The normal form lowercases the key and makes the scalar an array:
`{"vocalsmith": ["FIXTURE0VOICE0000001"]}`. The key `vocalsmith` is there, and its array
holds `FIXTURE0VOICE0000001`, so the input is current. When the member is changed to
`voices: {VocalSmith: FIXTURE0VOICE0000002}`, the array no longer holds the input's
`voiceId`, so the selected sample is stale (`W-STALE`). When the member is changed to
`voices: {}` (`examples/warnings/W-STALE-input-voice-provider-absent`), there is no
`vocalsmith` key, so it is stale too. Opened without a `CAST.md`, the same bundle has no
member, the input isn't checked, and the sample isn't stale.

**Accepting a stale asset** [DF-100]. A person may judge that a stale asset is still right:
the portrait was reselected, and the front view made from the old one still fits. An input's
`sha256` is the hash of the bytes sent (above), so rewriting `derivedFrom` to the new
selection would record something that never happened. Instead, a selected asset's optional
`accepted` array records the judgement, one entry per accepted mismatch. Accepting never
changes `derivedFrom` or `provenance`, and it deletes and demotes nothing. (This isn't
*refresh* accepting a changed file, §5.6, which changes `files`.)

| Entry | Accepts |
|-------|---------|
| `{"role": "<role>", "sha256": "<hash>", "acceptedAt": "<timestamp>"}` | The inputs of that role. `role` is `portrait`, `face`, `vox` or `description`. `sha256` is the hash of that role's selected asset, from its `files` entry, when the acceptance was made. |
| `{"artStyle": "<style>", "acceptedAt": "<timestamp>"}` | The `artStyle` comparison. `artStyle` is the front-matter `artStyle` (§9.1) when the acceptance was made, a non-empty string. |

`acceptedAt` is a timestamp (§1): when the person accepted. Neither shape has any other key.

When the staleness of a selected asset is computed:

1. An input of role R whose `sha256` differs from R's current selection is treated as
   current when the asset has an entry with role R whose `sha256` equals the current
   selection's hash. A role with no selected asset has no current hash, so no entry
   matches it.
2. A `provenance.artStyle` that differs from the front-matter `artStyle` is treated as
   current when the asset has an entry whose `artStyle` equals the front-matter `artStyle`.
   Both compare exactly, as strings. With no front-matter `artStyle`, no entry matches.
3. Nothing else changes. An entry only ever makes a mismatch current: an entry that matches
   nothing has no effect, and an entry never makes an asset stale.

So an acceptance is of a value, not of a change. When the selection or the front matter
changes again, the entry no longer matches, and the asset is stale again until it is
accepted again.

**What can't be accepted.** There is no entry for a `castMember`, `bundle`, `template` or
`voice` input, and an entry of any other shape or role is `E-SCHEMA`. The first three are a
page's inputs: a page is a render, made again from the bundle (§11), so its staleness is a
reason to render, not a judgement to record. A `voice` input names the voice a sample *is*:
the member no longer naming it means the sample is of another voice, and whether the voice is
hosted (§8.3) reads that comparison. A `dossier` asset MUST NOT have `accepted`
(`E-SCHEMA`).

**Where it applies.** Only a `selected` asset's entries are read. A `candidate` or `rejected`
asset is never stale, and an imported asset (above) or a plate (§16.4) never is either, so
their entries have no effect and aren't an error. A writer keeps an asset's entries when it
demotes the asset, so selecting it again restores the acceptance while the entries still
match.

**Writers.** Acceptance is the author's judgement. A writer MUST NOT add an entry except at
a person's request. To accept a stale asset, it adds one entry for each role whose inputs
make the asset stale, with the current selection's hash, and one `artStyle` entry when the
`artStyle` comparison does, each with the time of the request as `acceptedAt`. A writer MAY
drop an entry that no longer matches, and MUST otherwise preserve the entries. The order of
the entries has no meaning. Accepting changes only `manifest.json`, which isn't in `files`, so
it doesn't change the `bundle` input of the page (§11).

**Validators.** An accepted mismatch isn't a finding: the asset isn't stale, and no `W-STALE`
is reported for it. There is no code for an acceptance. A tool MAY show that a selected asset
stands by acceptance, from the manifest. A reader of a version before 2.2.0 ignores `accepted`
as an unknown asset key (§5.4) and reports the asset `W-STALE`, as it did before.

Worked example (`examples/valid/accepted-stale-view` and
`examples/warnings/W-STALE-accepted-older-portrait`). A front view was made from the
portrait `images/portrait-f65b324c.png`, which is now a candidate. The selected portrait is
`images/portrait-3d7967cf.png`, with the `files` hash
`3d7967cf98c8f532ba194c4bb1d9ba6a641b2fb7c84f8de9e427f8651086c394`. The view's input differs,
so the view is stale, and the author accepts it. Its entry is now

```json
{
  "accepted": [
    {"acceptedAt": "2026-11-20T09:30:00Z", "role": "portrait", "sha256": "3d7967cf98c8f532ba194c4bb1d9ba6a641b2fb7c84f8de9e427f8651086c394"}
  ],
  "derivedFrom": [
    {"path": "images/portrait-f65b324c.png", "role": "portrait", "sha256": "f65b324c40943eced863282c9f4c8eda7433c4d71d4416e7353fab242ea506d4"}
  ],
  "kind": "view",
  "variant": "front"
}
```

(other keys left out). The entry's role is `portrait` and its hash is the selected portrait's,
so the input is treated as current, and the view isn't stale. Later a third portrait,
`images/portrait-cfe63dbc.png`, is selected. Its hash,
`cfe63dbcb1a796828def1a5a1bad79d2546ca4b4833ecb979de568f23bf17a97`, is neither the input's nor
the entry's, so the view is stale again (`W-STALE`).

Likewise for the art style (`examples/valid/accepted-art-style`): the images were made in
`flat placeholder shapes`, the front matter now says `woodcut`, and each image has the entry
`{"artStyle": "woodcut", "acceptedAt": "2026-11-20T09:30:00Z"}`, so neither is stale. Change
the front matter to `linocut` (`examples/warnings/W-STALE-accepted-art-style-changed-again`)
and the entries match nothing.

## 8. Kinds

### 8.1 Kinds and variants [DF-32 to DF-34, DF-85, DF-86]

| `kind` | `variant` | Shape | Notes |
|--------|-----------|-------|-------|
| `description` | — | `CHARACTER.md` | Always at path `CHARACTER.md`. |
| `portrait` | — | 9:16 | Head to mid-chest, three-quarter. The anchor; it *is* the three-quarter view. |
| `face` | — | square | §8.5. Stands for the neutral expression. |
| `view` | `front` \| `profile` \| `back`, or a family below | 9:16 | Framed like the portrait. Profile faces screen-left. |
| `expression` | `happy` \| `sad` \| `frightened` \| `mad` | square | Framed like the face. Another variant is allowed with `W-VARIANT` (character-specific expressions come after v2). |
| `vox` | — | `.vox` | Always at `voice/<CHARACTER>.vox`. |
| `voiceSample` | `neutral`, or any register name | `.m4a` | §8.2. |
| `dossier` | — | HTML | Always at `<CHARACTER>-dossier.html`. |
| `sourcePhoto` | — | image | A real photo the character is based on. |
| `lora` | — | `.safetensors` | §8.4. |
| `training` | — | image | §8.4. |
| `crowdRef` | — | image | A reference for a background character. |
| `plate` | a slug (§16.4) | 16:9 | Only in a location bundle (§16.4). |

**View variant families** [DF-85]. Besides `front`, `profile` and `back`, a `view`
variant may be one of two families. A **slug** is one or more runs of lowercase ASCII
letters and digits joined by single hyphens (`^[a-z0-9]+(-[a-z0-9]+)*$`): `evening`,
`brass-armor`, `s01-04`.

| Variant | What it is |
|---------|------------|
| `storyboard`, `storyboard-<slug>` | A storyboard's reference image of the character: the design a storyboard keeps the character on-model with, or a second one for a particular state or prop, which the slug names. Usually imported (§7), and then any shape. |
| `look-<slug>` | The character in another look, which the slug names: a costume, a disguise, an outfit for a scene, another body. Framed like the portrait and made from it as any view is. |

Any other variant is `W-VARIANT`, and so are `look` and a family name followed by a
hyphen and no slug, or by anything that isn't a slug (`look-Evening`, `storyboard--x`).
The vocabulary stays closed: a one-off, such as a character's second body, is a look
(`look-second-body`), not a variant of its own. A family variant is never required by a
tier (§8.3) and never stands in for `front`, `profile` or `back`.

**Shapes** are width to height, in pixels as stored in the file. For each
`selected` `portrait`, `view`, `face`, `expression` and `plate`, let *r* be width ÷ height
and *t* be 9 ÷ 16, 1 or 16 ÷ 9. It is `W-SHAPE` when |*r* − *t*| ÷ *t* is over 0.01, computed
in exact or 64-bit arithmetic, or when a file that exists has no readable
dimensions. A missing file is only `E-FILE-MISSING`. 179×320 passes and 178×320 doesn't; for a plate, 2752×1536 passes (0.8% from 16:9) and 240×180 doesn't.

**An imported image isn't checked for shape** [DF-86]. A selected `face`, `view`,
`expression` or `plate` whose `provenance` has `copiedFrom` (§6) was brought in unchanged,
so its shape is what it was made at, and it is never `W-SHAPE`, as it is never stale
(§7). **A portrait with `copiedFrom` keeps its shape check**, as it keeps its `artStyle`
check: the face crop (§8.5) and every view are made from it. The page still makes its
copies by template rule 5, which scales an image to cover and crops the centre, so a
square imported view is cropped to 9:16 on the page.

**Retired kinds** (`turnaround`, `faceSheet`, `expressions`, `wardrobe`,
`palette`): a version 1 reader recognizes them; a writer MUST NOT produce
them. Wardrobe and palette are a project's scene style, not a character's.

**The lookup.** "The selected asset for (kind, variant)" is the asset with
that `kind`, that `variant` (or no `variant`, when none is asked for) and
`status: selected`. Readers find assets this way, never by file name.

### 8.2 Voice [DF-38, D5]

- **Which voice to play** is `CAST.md` `voices.voxalta`: every audio tool
  reads it; its paths are relative to the directory holding `CAST.md`. **What's
  in the bundle** is the manifest. When the member's
  `voices.voxalta` has no entry that resolves as in §3 to the bundle's selected
  `vox`, the validator
  reports `W-VOICE-ELSEWHERE`; when `voicePrompt` differs from the selected
  vox's `provenance.voicePrompt`, `W-VOICE-PROMPT`. A bundle with no selected `vox`
  has neither.
- **A hosted voice** is named in the member's `voices` under its provider's key, as a
  bare voice ID. A sample made with it records a `voice` input (§7), and `vox` isn't
  needed for it. Whether the voice ID is still the member's is §7's staleness rule, not
  `W-VOICE-ELSEWHERE`.
- The sizes a `.vox` holds are in `provenance.models`; the file itself
  (vox-format) is authoritative.
- **Samples:** a `neutral` read for each model size the tier requires (one, whatever its
  model, for a hosted voice: §8.3), plus
  three or more range samples from the character's own lines. Range variants
  are any names except `neutral`. Each sample records `model` and `sampleText`,
  and `language` when it isn't the default (§5.4).

### 8.3 Tiers [DF-35 to DF-37, DF-78, DF-101, DF-102]

Tiers: `lead`, `supporting`, `guest`, `narrator`, `costar`, `underfive`,
`background`. They fall into three classes, after SAG-AFTRA's:

| Class | Tiers | Who |
|-------|-------|-----|
| **Principal** | `lead`, `supporting`, `guest`, `narrator`, `costar` | A speaking role beyond the under-five limit. |
| **Under-five** | `underfive` | A speaking role with five lines or fewer, and under 50 words in all. |
| **Background** | `background` | No lines. |

**Only a principal gets a dossier.** A writer MUST NOT create a bundle for an under-five
or background member. Co-star and guest star are billing labels on principal roles, not
classes of their own. `data/tiers.json` lists the principal tiers under `principal`, so a
reader doesn't restate the list. Before 3.0.0 the list was `major` and left out `costar`
(§15).

What each tier needs is [`data/tiers.json`](../data/tiers.json). Each row is
either an **asset** row (a selected asset of a kind, optionally a count of
variants) or a **check** row (a named test, defined below). Each cell is
`required`, `recommended` or `none`. **Complete** means every `required` row
for the tier is satisfied. Implementations read the table; they don't
restate it.

A character's tier is its `CAST.md` member's `role`. The manifest's `role` is only
a copy and doesn't supply one: a member with no `role` is `W-ROLE`, and its
completeness isn't defined.

**Where a row is checked.** For a principal, every row is checked against the member and
the bundle its `manifest:` points at, as the definitions below say. For an under-five or
background member, every row but the voice rows (`voicePrompt`, `vox.1.7b`, `vox.0.6b`,
`sample.neutral.1.7b`, `sample.neutral.0.6b`) is `none`, and the voice rows are checked
against `CAST.md` and the **minor-cast folder** (below), never against a bundle. A bundle
such a member already has is read and validated as any bundle is, but its assets don't
count toward completeness, and its page shows no completeness (`page.completeness` in
`data/fields.json`).

| Check ID | Satisfied when |
|----------|----------------|
| `description.full` | `CHARACTER.md` is selected and has every full section (§9.2). |
| `description.short` | `CHARACTER.md` is selected and has Logline, Appearance, Voice & Speech. |
| `voicePrompt` | The `CAST.md` member has a non-empty `voicePrompt`. |
| `vox.1.7b`, `vox.0.6b` | The selected `vox` holds that size: an entry of its `provenance.models` contains the size, compared case-insensitively (`Qwen3-TTS-12Hz-1.7B-Base-bf16` holds `1.7b`). Or the voice is hosted (below). |
| `sample.neutral.1.7b`, `sample.neutral.0.6b` | A selected `voiceSample` with variant `neutral` and that `model`. Or the voice is hosted, and a selected `voiceSample` with variant `neutral` has a current `voice` input, whatever its `model`. |
| `sample.range` | Three or more selected `voiceSample`s with variants other than `neutral`. |
| `pronunciation` | `CHARACTER.md` has a non-empty Pronunciation section. |
| `training.withLora` | When a `lora` is selected, at least one `training` asset exists. |

**A hosted voice** [DF-78] meets the voice rows without a `vox`. The character's voice
is **hosted** when at least one selected `voiceSample` has a `voice` input (§7) that is
current: the member's normal-form `voices[provider]` holds its `voiceId`. Completeness is
only defined with a member, so a hosted voice always has one to check. Then:

- `vox.1.7b` and `vox.0.6b` are satisfied. A hosted service has no model sizes for the
  bundle to hold.
- `sample.neutral.1.7b` and `sample.neutral.0.6b` are both satisfied by one selected
  `neutral` sample with a current `voice` input, whatever its `model`. A neutral sample
  made from a `vox` still satisfies only the row for its own size.
- `sample.range` is unchanged: it never depended on the model.
- `voicePrompt` is unchanged and still required where the table says so.

The existing rows take the hosted case, rather than new model-free rows, because the
table has no way to say "this row or that one": a new required row would fail every
character with a local voice, and making it conditional would need a new kind of cell
that every reader implements. `data/tiers.json` keeps its rows and IDs, and only the
check definitions above change.

Worked example (`examples/valid/hosted-voice-supporting`). NELL TARRANT is
`supporting`. Her member has `voices: {VocalSmith: FIXTURE0VOICE0000003}`, and there is no
`vox`. Her selected samples are `neutral` and `wry`, both with model
`fixture-hosted-tts` and the input
`{"role": "voice", "provider": "vocalsmith", "voiceId": "FIXTURE0VOICE0000003"}`. The
normal form's `voices.vocalsmith` is `["FIXTURE0VOICE0000003"]`, which holds the ID, so the
voice is hosted. `vox.1.7b` and `vox.0.6b` are satisfied; the `neutral` sample satisfies
`sample.neutral.1.7b` and `sample.neutral.0.6b`; `sample.range` is only recommended for
`supporting`. With every other row met, she is complete. Remove the `neutral` sample
(`examples/warnings/W-INCOMPLETE-hosted-no-neutral`) and the `wry` sample still makes the
voice hosted, so the `vox` rows stay satisfied, but both neutral rows fail: `W-INCOMPLETE`
lists `sample.neutral.0.6b` and `sample.neutral.1.7b`. Change the member's ID instead and
no input is current, so the voice isn't hosted, the `vox` and neutral-sample rows fail,
and the samples are `W-STALE` too.

**The minor-cast folder** [DF-102] holds the voices of the under-five and background
members: the directory `characters/minor-cast/` beside `CAST.md`. It isn't a bundle and has
no manifest; its files are found by name. For a member whose canonical name (§2) is
`<NAME>`:

| Path, relative to the directory holding `CAST.md` | What |
|------|------|
| `characters/minor-cast/voice/<NAME>.vox` | The member's `.vox` (vox-format). |
| `characters/minor-cast/voice/sample-<NAME>-neutral.m4a` | A neutral sample, model not named. |
| `characters/minor-cast/voice/sample-<NAME>-neutral-<model>.m4a` | A neutral sample made with `<model>`. |

`<model>` is a non-empty name with no `/`, conventionally the size (`1.7b`) or the model's
full name. A sample's name is read by taking off the prefix `sample-<NAME>-neutral` and the
suffix `.m4a`: nothing left is the first form, and `-` followed by a non-empty rest is the
second, whose `<model>` is that rest. Since `<NAME>` is known, a name with a hyphen in it is
read correctly. Names compare as NFC strings, case-sensitively, as a bundle's paths do
(§5.2). Any other file in the folder means nothing to the format. The folder is not a
`.dossier` directory, so it is never an orphan (§3). The minor-cast page, which will show
these members, is not yet defined.

For an under-five or background member, the voice rows are satisfied as follows. The voice
is **hosted** when the member's normal form (§7) has a `voices` key other than `voxalta`
whose array isn't empty.

| Check ID | Satisfied when |
|----------|----------------|
| `voicePrompt` | The `CAST.md` member has a non-empty `voicePrompt` (as for a principal). |
| `vox.1.7b`, `vox.0.6b` | `<NAME>.vox` exists and holds that size: the `model` of an entry of its `embeddings` (vox-format's manifest) contains the size, compared case-insensitively. Or the voice is hosted. |
| `sample.neutral.1.7b`, `sample.neutral.0.6b` | A `sample-<NAME>-neutral-<model>.m4a` exists whose `<model>` contains the size, compared case-insensitively. Or the voice is hosted and any neutral sample of the member exists, in either form. |

An unhosted voice's sample without `<model>` satisfies neither neutral row, since nothing
says which size made it.

Worked example (`examples/valid/minor-cast`). `NIGHT PORTER` is `underfive`, with a
`voicePrompt`, `voices: {voxalta: [characters/minor-cast/voice/NIGHT PORTER.vox]}`, and in
the folder `NIGHT PORTER.vox` (embeddings for `Qwen3-TTS-12Hz-1.7B-Base-bf16` and
`Qwen3-TTS-12Hz-0.6B-Base-bf16`), `sample-NIGHT PORTER-neutral-1.7b.m4a` and
`sample-NIGHT PORTER-neutral-Qwen3-TTS-12Hz-0.6B-Base-bf16.m4a`. Every voice row is met, so
he is complete. `RADIO VOICE` is `underfive` with `voices: {VocalSmith: …}` and only
`sample-RADIO VOICE-neutral.m4a`: the voice is hosted, so both `vox` rows are met, and the
one sample meets both neutral rows. `DOCK HAND` is `underfive` with a `voicePrompt` and
nothing in the folder: `vox.1.7b` and `sample.neutral.1.7b` fail, and he isn't complete.
`PASSERBY` is `background`: nothing is required, so he is complete with nothing at all.

### 8.4 LoRA and training [D7]

`lora` assets live at `lora/<CHARACTER>-v<N>.safetensors`; the selected one
is the character's adapter. Its `lora` object:

| Key | Type |
|-----|------|
| `triggerWord` | string. Authoritative for this character; a tool's own default (such as a slug) does not apply to a character with a dossier. |
| `baseModel` | string |
| `version` | integer `N` |
| `rank`, `steps` | integer |
| `defaultScale` | number |
| `trainedAt` | timestamp |
| `compatibleEngines` | array of string |

`training` assets carry `training: {caption, view, isSynthetic}`.

### 8.5 The face crop [DF-41]

A square centred on the largest detected face in the selected portrait, never
upscaled, saved as PNG. A hand-set face box replaces the detected one and is
recorded as `provenance.box`. How a face is detected is the implementation's.

For a face box `(x, y, w, h)` in an image `W` × `H`, origin top-left, with
values rounded half away from zero:

1. `side` = round(min(1.8 × max(w, h), W, H))
2. `left` = round(min(max(x + w/2 − side/2, 0), W − side))
3. `top` = round(min(max(y + h/2 − side/2, 0), H − side))

A crop that would pass an edge moves inward; it shrinks only when it is larger
than the image.

Worked example. Face box `(50, 60, 80, 100)` in a 180 × 320 portrait:
`side` = min(180, 180, 320) = 180, `left` = min(max(0, 0), 0) = 0,
`top` = min(max(20, 0), 140) = 20. The crop is 180 × 180 at (0, 20).

## 9. CHARACTER.md [DF-39, DF-40, D9]

UTF-8 Markdown with YAML front matter.

### 9.1 Front matter

| Key | Required | Type | Meaning |
|-----|----------|------|---------|
| `type` | yes | `character` | |
| `character` | yes | string | The canonical name. |
| `role` | no | tier | A copy; `CAST.md` wins. |
| `aliases` | no | array of string | Other names the script uses. |
| `age` | no | string | Free text: `39`, `late 20s`, `unknown`. |
| `pronouns` | no | string | |
| `occupation` | no | string | |
| `languages` | no | array of BCP 47 | First is primary. |
| `artStyle` | no | string | The character's art style, sent with every image prompt for this character. A producing tool starts a new character with the project default; a character may differ from the rest of the cast (Personaje APP-UI UD20). |
| `sampleLine` | no | string | One of the character's own lines, word for word: the neutral sample's text. |
| `draft` | no | object | `generatedBy`, `generatedAt` (timestamp or date string), `sources` (array), `reviewedAt` (date string), `generated` (array of section names or front-matter keys still as generated; a writer removes an entry when a person edits it). |

A missing required key is for a check to report (§14). It isn't a validation result,
and a missing `character` isn't `E-NAME-MISMATCH` (§3).

Dates in front matter are quoted strings. Unknown keys are preserved, and a
writer preserves the text of keys it doesn't change. **No data lives in
YAML comments;** comments may be lost by any writer.

### 9.2 Body

`##` sections, in this order:

1. Logline
2. Appearance
3. Personality
4. Backstory
5. Arc
6. Relationships
7. Voice & Speech
8. Pronunciation
9. Wardrobe
10. Canon & Guardrails
11. Open Questions

A heading matches a section by its name, optionally followed by a space and
a parenthetical (`## Arc (Season 1)`). **Full** (`lead`, `supporting`, `guest`,
`narrator`) has 1–9; **short** (`costar`) has Logline, Appearance, and Voice &
Speech. An under-five or background member has no bundle, so no `CHARACTER.md` (§8.3). Canon & Guardrails and Open Questions are optional in both.

**Open Questions** uses `###` groups. The standard groups are
`Needed before Portrait / Views`, `Needed for Voice`, `Optional` and
`Deferred`; others are allowed. A producing tool MAY gate image generation
on the first being empty.

**Other characters** are named by their exact canonical name, and SHOULD be
in bold (`**SHANE**`) so a reader can find them. They are plain text, never
links (§11).

### 9.3 Footnotes and claims

Every claim about the character SHOULD be footnoted. A footnote is
`[^<label>]` in the text and `[^<label>]: <class>. <text>` at the end, with
`<class>` one of:

- **Stated.** The script or bible says it; cite `file:line`.
- **Inferred.** Reasoned from the material; give the reasoning.
- **Author.** The author said so; give the date.

Every reference MUST have a definition and every definition MUST be
referenced (`W-FOOTNOTE`). Labels are free; `e<episode>-<line>`,
`pm-<line>`, `inf-<slug>`, `a-<slug>` are the recommended conventions.

## 10. `samples.yaml` [D6]

Optional. The lines a voice tool renders as samples, and why each was
chosen. A YAML list; schema [`schemas/samples.schema.json`](../schemas/samples.schema.json).

| Key | Required | Meaning |
|-----|----------|---------|
| `variant` | yes | The sample's variant (§8.2). |
| `text` | yes | The words, exactly as spoken. |
| `model` | no | Model size; default the `.vox`'s default. |
| `language` | no | BCP 47; default the character's primary language. |
| `instruct` | no | Delivery instruction. |
| `source` | no | Project-relative `file:line[-line]`, or `sampleLine`. |

It is a known file without an asset entry.

## 11. The dossier page [DF-42 to DF-53]

`<CHARACTER>-dossier.html` is the only HTML file in the bundle's inventory (§5.2)
and is registered as `kind: dossier`. A location bundle has no page of its own; a project's
locations share one LOCATIONS page, which isn't in any bundle (§16.6). A viewer's previews (§11.1) are hidden, so
they are outside the inventory and aren't the page.

- **Self-contained.** Styles, scripts, fonts, images and samples are
  embedded as `data:` URIs or inline. No network request, no reference to
  another file.
- **Page copies, not originals:** portrait and views as JPEG 720×1280, face
  and expressions as JPEG 512×512, quality 80. Samples and subset fonts as
  they are. Copies are not stored.
- **The record** is embedded as
  `<script type="application/json" id="character-record">`, matching
  [`schemas/record.schema.json`](../schemas/record.schema.json):
  `{formatVersion, character, castMember, frontMatter, body, manifest}`.
  Every `<` in the JSON is written `\u003c`, so the text can't close the script.
- **The embedded manifest is the manifest without the page,** since a file
  can't contain its own hash: no `files` or `assets` entry for the page, and
  `manifestChecksum` computed over the remaining files, which is the value of
  the page's `bundle` input (§7). Its `updatedAt` is the latest `createdAt` of
  its assets, not the last write, so rendering twice gives the same bytes. It
  otherwise matches `manifest.json`.
- **Template:** `<meta name="dossier-template" content="<version> <sha256>">`,
  with the same values as the page's `template` input (§7). The **current
  template** is the one the validator or renderer carries, by the version and
  `sha256` published with it, a hash that `template/README.md` rule 1 defines. The
  page is stale (`W-STALE`) when the `sha256` in
  either place differs from the current template's; versions aren't ordered, so
  an older template is stale too. A validator that carries no template makes no
  template comparison.
- **Stable output:** the same inputs and template give the same bytes, per
  implementation. A renderer MUST NOT write the render time.
- **Content:** only `selected` assets; missing required rows listed by name;
  an integrity banner for errors and stale selections; a provenance line per
  tab; the footnotes as a sources list in citation order, on the Profile tab. Other characters
  are plain text. The tabs and fields are `data/fields.json`.
- **A broken inventory refuses a render.** A renderer MUST refuse a bundle with
  `E-FILE-HASH` or `E-FILE-MISSING` on any file but the page being replaced, and
  change nothing, so a page is never made from a bundle whose manifest is behind its
  disk. It refuses until the finding clears, which for a changed file means until
  *refresh* has run (§5.6). Other errors and stale selections still go on the banner.
  This rule is the page's. A preview (§11.1) is built from such a bundle anyway.
- **Filling the template:** the sections "Template rules" and "Field rules" of
  [`template/README.md`](../template/README.md) are normative, as part of this
  section.
- A complete lead's page should be about 3 MB; over 10,000,000 bytes is
  `W-PAGE-SIZE`.

**`W-PAGE-EXTERNAL`.** A validator reads the page as HTML. Comments, text and the
contents of `<script>` elements are not searched. The page's references are:

- the attributes `src`, `srcset` (each candidate, parsed as HTML parses it, so a
  comma inside a `data:` URI doesn't split one), `href`, `xlink:href`, `poster`,
  `data`, `action`, `formaction` and `background`, on any element;
- every `url(...)` and `@import` in `<style>` elements and `style` attributes.

A reference is allowed when, after trimming whitespace, it is empty, starts with
`#`, or starts with `data:` (in any case). So is the `href` of an `<a>` element
with the scheme `http`, `https` or `mailto`: nothing loads unless the reader
follows it, and a source can be cited by its address. Anything else is
`W-PAGE-EXTERNAL`, including a relative `<a href>`. A script that makes a request
can't be detected this way, and is still forbidden.

### 11.1 The preview [DF-68 to DF-74]

A **preview** is the page as a **viewer** builds it to show a bundle, from the bundle as
it is on disk. It is how a host (§12) shows a dossier, whether or not the bundle has a
page, and whether or not that page is current. A viewer is any tool that builds
previews; a host, a writer or both can be one.

Previews are for character bundles. A viewer builds none for a location bundle and
writes nothing in one; a host shows it as §16.7 says.

A preview isn't the page. It isn't registered as an asset, it is outside `files` and
`manifestChecksum`, and a validator doesn't report it, because it lives in a hidden
directory (§5.2).

**The store.** A bundle's previews are kept in `.preview/`, a directory in the bundle's
root. A **preview file** is a regular file directly in `.preview/` named `<key>.html`,
where `<key>` is 64 lowercase hexadecimal characters (below). Nothing else in `.preview/`
is a preview. The store SHOULD be left out of version control. A viewer SHOULD write
`.preview/.gitignore` with the one line `*`, which keeps the store out of git with no
change to the project. A viewer MUST NOT put anything in the bundle outside `.preview/`,
except through a rebuild (below).

**The key** names the preview that matches the bundle now. It is the SHA-256 (§1) of
the UTF-8 text of these five lines, each ending in one LF (U+000A):

```
dossier-preview
1
<the SHA-256 of manifest.json, its bytes as stored>
<the CAST.md member's hash (§7), or nothing when there is no member>
<the current template's sha256 (§11)>
```

The second line is this section's version. It changes when the rules for building a
preview change, and every key changes with it. The member is the one in the project's
`CAST.md` whose `manifest:` points at the bundle (§3). When the viewer has no `CAST.md`,
or no member points at the bundle, there is no member, and the fourth line is empty.

Computing the key reads `manifest.json` and `CAST.md` and no other file, so it costs
little enough to do every time a bundle is shown.

**What the key doesn't see.** Only a writer changes `manifest.json` (§5.6). An edit made
some other way, such as `CHARACTER.md` saved from a text editor or an image replaced in
a file manager, leaves the key as it was, so the preview a viewer shows is the one from
before the edit. A rebuild (below) brings it up to date. This is deliberate: comparing
every file's bytes on every showing costs about as much as building the preview.

**Showing a bundle.** A viewer does this each time it shows a bundle, and again when
`manifest.json` changes:

1. If the bundle is being updated (§5.7), it shows the preview file in the store, if
   there is one, and goes no further until no marker is active.
2. It computes the key.
3. If `.preview/<key>.html` exists, it shows that file and writes nothing.
4. Otherwise it builds a preview, stores it (below) and shows it.

**Building.** A preview is the page §11 describes, filled from the template by the same
rules, with these differences, so that it can be built from any bundle that has a
description:

- **The disk is read as a render reads it.** The embedded manifest is the one §11 gives
  for a render at that moment: the manifest after a rescan (§5.6), leaving out every
  `dossier` asset, the page, and every other HTML file in the bundle's root.
- **A broken inventory doesn't stop it.** `E-FILE-HASH`, `E-FILE-MISSING` and
  `E-ZERO-BYTE` go on the banner with the other findings, where a render refuses (§11).
- **A file that can't be read is left out.** An image or a sample that is missing or
  can't be decoded isn't shown, and its field shows its empty text, as if no asset were
  selected.
- **The member may be absent.** The record's `castMember` is then `null`, and the fields
  that come from the member are empty.
- **The description is `CHARACTER.md`** in the bundle's root, whether or not a
  `description` asset is selected. Front matter that isn't a YAML mapping is read as
  empty, and the body is shown.
- **Any page in the bundle is neither read nor shown.**

A viewer can't build a preview when `CHARACTER.md` is missing or isn't UTF-8. It says so
where the preview would be, as a host shows a finding (§12).

On a bundle a render accepts, with its member, a preview SHOULD be the same bytes as the
page the same implementation renders, by §11's stable output.

**Storing.** A viewer writes the preview to a temporary file in `.preview/` whose name
isn't a preview file's, such as `<key>.html.<id>.tmp`, and renames it to `<key>.html`.
Only after the rename succeeds does it remove everything else in `.preview/` except
`.gitignore`: older previews, temporary files left by an earlier write, and anything
else. If the build or the write fails, it removes nothing, so the last preview is still
there to show. A viewer that can't write the store, on a read-only volume for example,
MAY show the preview it built without storing it.

**Viewers at the same time.** There is no lock. When two viewers build at once, each
writes its own file, and the clean-up after the later rename removes the other's. If the
file that's left was built from an older manifest, its name doesn't match the key, and
the next showing builds again.

**Rebuild.** A viewer MAY offer a **rebuild**, an action a person asks for, which makes
the preview from what the bundle holds now. A rebuild writes `manifest.json`, so only a
conforming writer does it, holding an update marker (§5.7) from step 1 to the end.

1. Refresh (§5.6). This brings the manifest up to the disk, so an edit that the key
   didn't see now changes it. If refresh refuses (a missing file that an asset points
   at), the rebuild goes on with the manifest as it was, and reports the refusal.
2. Compute the key, build the preview and store it as above, even when
   `.preview/<key>.html` already exists.

**Showing a preview.** A viewer shows a preview read-only. Nothing is loaded from
outside the file. The links §11 allows (`http`, `https`, `mailto`) open outside the
viewer, if at all. A click on a name or a field is handled as on a page (DF-51).

**Worked example** (`examples/valid/preview-current`). THE GLASSBLOWER's `manifest.json`
is 3039 bytes and hashes to
`6fbd3b74b3d5fd170ed9bc8052a1a4f9fd99ef94b6b79dc03f9d9173aebe68fa`. Its member

```yaml
- character: THE GLASSBLOWER
  role: background
  voices: {}
  manifest: characters/THE GLASSBLOWER.dossier/manifest.json
```

has the canonical JSON
`{"character":"THE GLASSBLOWER","manifest":"characters/THE GLASSBLOWER.dossier/manifest.json","role":"background","voices":{}}`
and the hash `b365a7e8d729791828a10dff1411ad0dde19c4408d84f2c8338d12e90313aa05`. The
current template's `sha256` is
`8819dcefe82728a9a407707195af5277527a65e842db63a831587d062ffad76c`. The key is the
SHA-256 of these 213 bytes:

```
dossier-preview
1
6fbd3b74b3d5fd170ed9bc8052a1a4f9fd99ef94b6b79dc03f9d9173aebe68fa
b365a7e8d729791828a10dff1411ad0dde19c4408d84f2c8338d12e90313aa05
8819dcefe82728a9a407707195af5277527a65e842db63a831587d062ffad76c
```

which is `b80f93f3d11e71c07f87d7bf8d80da2bd3a16aec33f3253cde51597400d34f81`. So a viewer
shows `.preview/b80f93f3d11e71c07f87d7bf8d80da2bd3a16aec33f3253cde51597400d34f81.html`,
which is in the store, and writes nothing. With no member, the fourth line is empty, the
text is 149 bytes, and the key is
`96453d851afc67817e647ba4426e3b2c7756d31f4080c6122791f13a829b50c5`.

## 12. Hosting [DF-58 to DF-63, DF-67, DF-74, DF-99]

A host (a project browser, a scene tool's cast view) presents a `.dossier`
as one item and finds the face through a reader's lookup (§8.1). It shows a
version 2 bundle as a viewer does, through its preview (§11.1), and a version 1
bundle's page read-only with the bundle as its base. It shows the validator's
finding above the preview, or in its place when no preview can be built. It never repairs or
deletes a bundle. The only thing it writes in one is the preview store (§11.1),
and it changes `manifest.json` only through a rebuild, which a conforming writer
does. A host that can't build a preview shows the stored one when its name matches
the key, and otherwise says that no current preview is stored. A host that links a
conforming writer MAY offer a rebuild. A bundle found on disk is not a cast member
unless `CAST.md` says so. A location bundle is an item too, shown as §16.7 says, and it is
a location only when the index `PROJECT.md` declares says so (§16.2).

A host that shows update status does this while a bundle is being updated
(§5.7):

- It indicates the update on the bundle's item.
- It keeps showing the preview or page it last loaded, if it has one, because a bundle
  being updated may be between consistent states. It doesn't report a problem
  it finds during the update.
- When no marker is active, it reads the bundle again and shows the result,
  once.

It never creates, renews or removes a marker. It has to notice a marker that
expires with no change on disk, so it can't rely on file events alone.

## 13. Identity across tools

**A tool refers to a file by the SHA-256 the manifest records for it.** A file's name
doesn't do this: a new image has a new name, and a changed one keeps its old name when
*refresh* accepts it (§4, §5.6). So a tool that records which dossier files it used (a
storyboard panel recording its references) records their `sha256`, and finds them again
by `sha256` through the manifest. A recorded hash names those bytes, so after refresh
accepts a change to the file, that hash no longer finds it.

## 14. Validation [DF-54 to DF-57, DF-80, DF-88, DF-96, DF-100, DF-101]

A validator never changes anything. Each finding has a stable code. A fault
that a specific code below names may also break the schema; the specific code
MUST be reported and `E-SCHEMA` MAY be reported with it.

| Code | Level | Finding |
|------|-------|---------|
| `E-VERSION` | error | Unknown `manifestVersion` |
| `E-NAME` | error | Name invalid (§2) |
| `E-NAME-MISMATCH` | error | Bundle name, manifest `character`, `CAST.md` member and `CHARACTER.md` disagree (§3), or, for a location, bundle name, manifest `character`, `LOCATIONS.md` entry and `LOCATION.md` (§16.1) |
| `E-CAST` | error | `CAST.md` can't be read: its YAML doesn't parse, or a member has no `character`, a `role` that isn't a tier (§8.3), a `gender` other than `M`, `F`, `NB` or `NS`, or a `voices` that isn't a map. Or `PROJECT.md` can't be read for its `locations` key, or the locations index it names can't be read (§16.2). No other check of that index is possible. |
| `E-MANIFEST` | error | A directory a member points at has no `manifest.json`, or it isn't a JSON object. No other check of that bundle is possible. |
| `E-NOT-BUNDLE` | error | A version 2 manifest in a directory without `.dossier` |
| `E-TYPE-MISMATCH` | error | A `CAST.md` member points at a location bundle, or a `LOCATIONS.md` entry at a character bundle (§16.1) |
| `E-PATH` | error | A path in the manifest breaks §5.2's rules |
| `E-FILE-MISSING` | error | A `files` entry has no file, or names a symlink or `manifest.json` (§5.2) |
| `E-FILE-HASH` | error | A file's hash or size doesn't match its entry: the manifest is behind the disk (§5.6) |
| `E-ZERO-BYTE` | error | A zero-byte file |
| `E-CHECKSUM` | error | `manifestChecksum` doesn't match |
| `E-ASSET-NO-FILE` | error | An asset with no `files` entry |
| `E-ASSET-DUPLICATE` | error | Two assets with the same `path` |
| `E-MULTI-SELECTED` | error | In a version 2 manifest, more than one `selected` for a `kind` + `variant` (`voiceSample`: + `model`) |
| `E-KIND-RETIRED` | error | A retired kind in a version 2 manifest |
| `E-SCHEMA` | error | The manifest fails its schema |
| `W-UNCLASSIFIED` | warning | A file with no asset entry |
| `W-STALE` | warning | A derived asset's inputs changed, or the member no longer names its hosted voice, and the change isn't accepted (§7) |
| `W-SHAPE` | warning | Wrong aspect ratio for the kind, on an asset that isn't imported (§8.1) |
| `W-VARIANT` | warning | An `expression` variant outside the standard set, or a `view` variant outside the standard set and its families (§8.1) |
| `W-SIDECAR` | warning | A `.json` sidecar in `images/` |
| `W-ORPHAN` | warning | No index entry points at the bundle (§3, §16.2) |
| `W-POINTER` | warning | The member's or entry's `manifest:` doesn't point at this bundle (§3), or `PROJECT.md`'s `locations` reaches no file (§16.2) |
| `W-ROLE` | warning | A member with a `manifest:` has no `role` |
| `W-DISPLAY-NAME` | warning | The manifest's `displayName` differs from the member's (§5.1) |
| `W-VOICE-ELSEWHERE` | warning | `voices.voxalta` doesn't name the selected `vox` |
| `W-VOICE-PROMPT` | warning | `voicePrompt` differs from the vox's |
| `W-FOOTNOTE` | warning | An undefined or unused footnote |
| `W-PAGE-SIZE` | warning | The page is over 10,000,000 bytes |
| `W-PAGE-EXTERNAL` | warning | The page references something outside itself (§11) |
| `W-INCOMPLETE` | warning | A principal's bundle lacks a required tier row (listed by row ID) (§8.3) |
| `W-V1` | warning | A version 1 manifest (readable; migrate it) |

**Report:** the findings, and completeness against the tier: every row with
its state. For each under-five and background member, the report also gives that member's
completeness, checked against `CAST.md` and the minor-cast folder (§8.3). It is not a
finding: an incomplete under-five member is never `W-INCOMPLETE`, and changes no verdict.

**Check findings.** A *check* is a read-only report on a bundle's `CHARACTER.md` that
a tool MAY offer beside validation. These codes are for a check only, and are outside
validation results: a validator doesn't report them, and they change no verdict. A
bundle with either can be valid.

| Code | Finding |
|------|---------|
| `C-NO-DESCRIPTION` | The bundle has no `CHARACTER.md`. |
| `C-KEY-MISSING` | `CHARACTER.md` lacks a key §9.1 requires: `type` or `character`. |

## 15. Versions

The format version is the major number of a release: 3 since 3.0.0. A release is major
when a reader written for the previous one would read something wrongly. Two numbers
inside the format say what changed:

- **`manifestVersion`** is the manifest's version. A change that makes a valid bundle
  invalid raises it. It is 2 since 2.0.0; 3.0.0 doesn't change it, since no 2.x bundle
  becomes invalid.
- **`formatVersion`** in each file of `data/` and in `examples/conformance.json` is the
  version of that file's shape. A change that would make a reader of the file misread it,
  such as a renamed key, raises it to the format version of the release. In 3.0.0 that is
  `data/tiers.json` (3) and `examples/conformance.json` (3); the other files keep 2, and so
  does the page's embedded record (§11).

The dossier template and the LOCATIONS page template
(§16.6) are each versioned separately. Changes are
listed in `CHANGELOG.md`. A minor release (2.1.0) adds only what is optional, so a
2.0.0 reader still opens every 2.1.0 character bundle that uses nothing new; it reports a
location bundle's plates as `E-SCHEMA`, which is why §16 marks location bundles with
`dossierType`. Likewise 2.2.0 adds `accepted` (§7), which an older reader ignores, so it
reports an accepted asset as `W-STALE`.

**Migrating from 2.x to 3.0.** No bundle or `CAST.md` changes. A reader of
`data/tiers.json` changes in three ways:

1. The key `major` is now `principal`, and it lists `costar` too. Code that asked "is
   this tier major?" asks "is it principal?", and now answers yes for `costar`.
2. For `underfive` and `background`, every row but the voice rows is `none`. In 2.x an
   under-five needed a short `CHARACTER.md`, a dossier page and the bundle's voice, and was
   recommended a portrait and a face; a background character needed `training.withLora` and
   was recommended a `crowdRef`.
3. The voice rows of an under-five or background member are checked against `CAST.md` and
   the minor-cast folder (§8.3), not a bundle, and an incomplete one is never
   `W-INCOMPLETE`. A 2.x under-five bundle is still valid; its voice moves to
   `characters/minor-cast/voice/` to count. Neither class gets a page's completeness.

`costar`'s own cells are unchanged: it already had a dossier in 2.x.

## 16. Location bundles [DF-79 to DF-84, DF-96 to DF-99]

A **location** is a place a story happens in, kept as a `.dossier` bundle the way a
character is. Its main job is to hold **plates**: empty sets, one per camera setup (a
**view** of the location), that an image tool paints a scene's people onto. A location
bundle is a version 2 bundle, and §1 and §4 to §7 apply to it as written, except where
this section says otherwise: names, paths, `files`, `manifestChecksum`, assets and
statuses, provenance, the writes, update markers and the validation codes. A project
declares its locations in `PROJECT.md` (§16.2), and they share one synthesized page (§16.6).

### 16.1 Telling the bundle types apart [DF-79, DF-80]

A manifest whose `dossierType` is `location` is a **location bundle**. Every other
manifest is a character bundle (§5.1). Nothing else decides it: not the directory the
bundle is in, its name or its files.

- **The name** is the location's, canonical by §2: `HARBOR-LIGHT`, `THE SALT FLATS`. It is
  the directory name without `.dossier`, the manifest's `character`, the `LOCATIONS.md`
  entry's `location` and `LOCATION.md`'s `location:`. A location's name is held in
  `character` so that the manifest keeps the shape every 2.0.0 reader expects; there it
  names the bundle, not a character. Names compare exactly (§3), and any disagreement is
  `E-NAME-MISMATCH`.
- **The two indexes don't cross.** A `CAST.md` member that points at a location bundle,
  or a `LOCATIONS.md` entry that points at a character bundle, is `E-TYPE-MISMATCH`, and
  that bundle isn't checked further from that index. A character and a location may
  have the same name, in different bundles.

### 16.2 Finding locations: `PROJECT.md` and the index [DF-80, DF-96]

Discovery of locations starts at **`PROJECT.md`**, as discovery of characters starts at
`CAST.md` (§3). `PROJECT.md` is the project's own description; its format belongs to
SwiftProyecto. It is read from the project directory: the directory holding `CAST.md`, or,
in a project with no `CAST.md`, the directory a tool opens as the project.

**`PROJECT.md` fields read** (the format belongs to SwiftProyecto): `locations` and `title`.
The format writes neither of them except through a `PROJECT.md` writer.

| Key | Type | Required | Meaning |
|-----|------|----------|---------|
| `locations` | string | no | The project's **locations index**, a path relative to the directory holding `PROJECT.md`. `LOCATIONS.md` by convention, and any name is allowed. |
| `title` | string | no | The project's title. Only the LOCATIONS page shows it (§16.6). |

The front matter is YAML between `---` lines at the top of the file, as in `CAST.md`.
Nothing else in `PROJECT.md` is read. A reader finds a project's locations this way, and
the outcome is one of five:

1. **No key.** When there is no `PROJECT.md`, when it has no front matter, or when its front
   matter has no `locations` key, the project has **no locations**. Nothing more happens:
   no index is read, no directory is listed, and nothing is reported. A file named
   `LOCATIONS.md` and a `locations/` directory are then ordinary files, and a location bundle
   in them is neither a location nor an orphan. (A `CAST.md` member that points at a location
   bundle is still `E-TYPE-MISMATCH`, §16.1.)
2. **`PROJECT.md` can't be read** for the key: it isn't UTF-8, its front matter doesn't parse
   as YAML or isn't a mapping, or `locations` is present and isn't a **valid index path**. A
   valid index path is a non-empty string that doesn't start with `/` and that, resolved as
   §3 resolves a pointer, against the project directory, neither ends empty nor has a `..`
   left over that would leave it. This is `E-CAST`. The project's locations are unknown: no
   index is read and nothing is listed.
3. **No file.** The path is resolved as in case 2. When nothing is there, or a directory is,
   it is `W-POINTER`, and the project has no locations, as in case 1.
4. **The index can't be read:** it isn't UTF-8, its front matter doesn't parse as YAML, its
   `type` isn't `locations`, it has no `locations` list, or an entry has no `location`. This
   is `E-CAST`. No location is checked from it, and nothing is listed.
5. Otherwise the file is the project's locations index, and the rest of this section applies.

`E-CAST` and `W-POINTER` here are about the project's locations. Character discovery doesn't
read `PROJECT.md`, so none of these outcomes changes a character bundle's findings. Below,
`LOCATIONS.md` means the locations index, whatever its name.

**The index** is a Markdown file. Its YAML front matter
([`schemas/locations.schema.json`](../schemas/locations.schema.json)) has:

| Key | Required | Meaning |
|-----|----------|---------|
| `type` | yes | `locations` |
| `schemaVersion` | yes | `1` |
| `locations` | yes | A list. Each entry is one location. |

| Entry key | Required | Meaning |
|-----------|----------|---------|
| `location` | yes | The location's name, canonical by §2. |
| `manifest` | no | The bundle's `manifest.json`, relative to the directory holding `LOCATIONS.md`. An entry with none has no bundle, which is valid. |

Other keys are allowed. They are copies for people (a name, a theme, a list of views),
the manifest is the authority, and a reader doesn't compare them with it. The body is
free Markdown. This standard defines `LOCATIONS.md`, and a writer that changes location
bundles SHOULD rewrite it from them.

An entry is read as a `CAST.md` member is for discovery: resolving its pointer,
`W-POINTER`, `E-MANIFEST`, `E-NOT-BUNDLE` and `W-V1` are §3's, with "entry" for
"member". **Orphans:** once the index has been read, a validator looks in `locations/`
beside `LOCATIONS.md` and in each directory holding a bundle an entry points at. A location
bundle no entry points at is `W-ORPHAN`. A validator lists no directory for locations in any
other case. A location bundle that only a directory listing finds is never one of the
project's locations.

A location has no member, so nothing is checked against one: a location bundle has no
`castMember` or `voice` input, no `role` or `W-ROLE`, no voice and no `W-VOICE-*`.

**Worked example** (`examples/valid/locations-index-elsewhere`). `PROJECT.md` has
`locations: world/PLACES.md`. That file is the index, and its entry's
`manifest: locations/HARBOR-LIGHT.dossier/manifest.json` is relative to `world/`, so the
bundle is `world/locations/HARBOR-LIGHT.dossier`. Orphans are looked for in
`world/locations/`. A `DRY-DOCK.dossier` in the project directory's own `locations/` isn't
listed, so it isn't `W-ORPHAN`.

### 16.3 The manifest and `LOCATION.md` [DF-81, DF-83]

The manifest is §5's, with `dossierType: "location"`. `role`, `prompts` and `displayName`
aren't defined for a location: a writer doesn't write them, and a reader ignores them.
The **`location`** object is the location's record. Every key is optional, and unknown
keys are preserved.

| Key | Type | Meaning |
|-----|------|---------|
| `name` | string | The location's name for people: `The harbor light at the end of the mole`. |
| `description` | string | One line about the place. |
| `theme` | string | The producing tool's name for the look the location shares with others, such as a colour script. |
| `views` | object | The camera setups, keyed by the plate variant each one names (§16.4). Keys are slugs (§8.1). |

Each entry of `views` is the producing tool's recipe for that view's plate, kept beside
the plate so a tool can make another take. Every key is optional, and how a tool uses
them is its own (§5.5):

| Key | Type | Meaning |
|-----|------|---------|
| `prompt` | string | The prompt the plate is made from. |
| `rule` | string | What the view asks of a scene painted onto its plate ("keep it unmirrored"). |
| `refs` | array of string | The images the plate is painted from, in the tool's own notation. |
| `exterior` | boolean | `true` for an outdoor view. |
| `theme` | string | Overrides `location.theme` for this view. |

The record and the plates aren't compared: a view with no selected plate isn't a finding,
and neither is a plate whose variant has no `views` entry.

**`LOCATION.md`** is the location's description, the `description` asset, always at path
`LOCATION.md`. It is UTF-8 Markdown with YAML front matter:

| Key | Required | Type | Meaning |
|-----|----------|------|---------|
| `type` | yes | `location` | |
| `location` | yes | string | The canonical name. |
| `theme` | no | string | A copy of `location.theme`. |

Unknown keys are preserved, as in §9.1. The body is free Markdown for people: the layout,
and how to block a scene in it. A `#` heading with the location's name, a `## Blocking`
section and a `## Views` section with one row per view are recommended, not required.
There is no full or short form. Footnotes follow §9.3 and are checked for `W-FOOTNOTE`
as in `CHARACTER.md`. A missing `location` key isn't `E-NAME-MISMATCH`. The check
findings of §14 apply with `LOCATION.md` for `CHARACTER.md` and `location` for
`character`.

### 16.4 Kinds and plates [DF-82]

A location bundle holds these kinds, and any other is `E-SCHEMA`:

| `kind` | `variant` | Shape | Notes |
|--------|-----------|-------|-------|
| `description` | — | `LOCATION.md` | Always at path `LOCATION.md`. |
| `plate` | a slug (§8.1) | 16:9 | An empty set for one view. |
| `view` | as §8.1 | any | A reference image of the place, always imported: its `provenance` MUST have `copiedFrom` (`E-SCHEMA` otherwise). |
| `sourcePhoto` | — | image | A real photo the location is based on. |

A `plate` is `E-SCHEMA` in a character bundle.

**A plate** is the empty set for one view: the place as that camera sees it, with no
people in it. Its `variant` names the view, as a slug (`dock`, `lamp-room`,
`stair-from-below`), and is required (`E-SCHEMA` otherwise). There is no standard set
and no `W-VARIANT` for plates. Its file is `images/plate-<variant>-<sha8>.png` (§4). At
most one plate per variant is `selected` (`E-MULTI-SELECTED`), and the others are takes,
`candidate` or `rejected`. A tool finds a view's plate by the lookup (§8.1), never by
file name.

A plate is 16:9 (`W-SHAPE`, §8.1, unless it is imported). It isn't derived: it needs no
`derivedFrom`, and it is never stale. A plate painted from other images records them in
`provenance.references` (§6): another plate of the same location with the role
`plate:<variant>` and its `path`, and an image outside the bundle with its `source`.

**Views** in a location bundle use §8.1's vocabulary and families, with `W-VARIANT`
outside them: a storyboard's design drawing of the place is `storyboard` or
`storyboard-<slug>`. Being imported, they are never stale and never `W-SHAPE`.

**No tiers.** A location has no `role` and no tier, so completeness isn't defined for
it, there is no completeness report, and `W-INCOMPLETE` is never reported for it.
`data/tiers.json` is about characters only.

### 16.5 Worked example

`examples/valid/location`. `PROJECT.md` has `locations: LOCATIONS.md`, and `LOCATIONS.md` has

```yaml
locations:
- location: HARBOR-LIGHT
  name: The harbor light at the end of the mole
  manifest: locations/HARBOR-LIGHT.dossier/manifest.json
```

The bundle's manifest has `"character": "HARBOR-LIGHT"`, `"dossierType": "location"` and a
`location` record with two views, `dock` and `lamp-room`. `LOCATION.md` has
`type: location` and `location: HARBOR-LIGHT`. The `dock` view has two plates, 320×180
each, one `selected` and one `candidate`; `lamp-room` has one, painted from the selected
`dock` plate, which its `references` names with the role `plate:dock`. A 200×100
`storyboard-design` view is a JPEG copied from a storyboard. 320 ÷ 180 is within 1% of
16 ÷ 9, and the 2:1 view is imported, so nothing is `W-SHAPE`, nothing is stale, and
there is no completeness to report. The project's `CAST.md` has a member whose bundle is
in `characters/`; it plays no part in the location's findings.

### 16.6 The LOCATIONS page [DF-84, DF-97, DF-98]

A location bundle has no page and no preview of its own: `dossier` isn't one of its kinds,
the dossier template and `data/fields.json` are about characters, and a viewer builds no
preview of one (§11.1). Instead a project's locations share **one page**, the **LOCATIONS
page**, which shows every location in the index.

The LOCATIONS page is **synthesized**: a viewer builds it from `LOCATIONS.md` and the
bundles its entries point at. Nobody writes it by hand, and it is never the authority for
anything. It isn't in any bundle, in any manifest or in any index, and a validator neither
reads nor reports it.

**Content.** The page is filled from the LOCATIONS page template,
[`template-locations/`](../template-locations), by the rules in its README, which are
normative as part of this section. It has the project's `title` from `PROJECT.md`, when that
is a non-empty string, and a section per entry of the index, in the index's order. Each
section shows, in this order:

1. the location's name: `location.name`, or the entry's `location` when there is none, with
   the entry's `location` above it;
2. `LOCATION.md`'s body, as Markdown, and its footnotes as a numbered list of sources;
3. each selected plate, labelled with its variant, in the order of the keys of
   `location.views` as they are written in `manifest.json`, then the remaining variants in byte
   order;
4. each selected view, labelled with its variant, in byte order of `variant`.

A reader that doesn't keep the order of a JSON object's keys as written can't follow step 3,
and MUST read `location.views` with one that does.

An entry with no `manifest:` has a section that says it has no bundle yet. An entry whose
pointer doesn't reach a `manifest.json` that is a JSON object with `manifestVersion` 2 and
`dossierType` `location`, in a `.dossier` directory, has a section that says the bundle can't
be shown. The page is built from the bundle as it is on disk, as a preview is (§11.1): its
`manifest.json` as stored says which assets are selected; a broken inventory doesn't stop
it; a file that is missing or can't be decoded is left out, with its step left out when
nothing in it remains; and a `LOCATION.md` that is missing or isn't UTF-8 is left out. The
page has no findings banner: a host shows the validator's findings beside it (§16.7).

**The page** follows §11's rules for a page where they apply. It is self-contained, with
images as `data:` URIs and no reference outside itself (§11's `W-PAGE-EXTERNAL` rules
describe what it MUST NOT have, though no validator checks it). It has no script. Images are
copies: a plate is a JPEG of 1280×720, the 16:9 counterpart of the portrait's 720×1280, and
a view is a JPEG that fits inside 1280×720, keeping its shape, both at quality 80
(`template-locations/page-copies.json`). The copies are not stored. Its output is **stable**,
as DF-45 says: the same inputs and template give the same bytes, per implementation, and a
renderer MUST NOT write the time. The page records its template, as
`<meta name="dossier-locations-template" content="<version> <sha256>">`, and its key, as
`<meta name="dossier-locations-key" content="<key>">`.

A page of many locations is large. Each plate copy is about 100 to 300 KB, so a project with
fifty plates has a page of about 10 MB. `W-PAGE-SIZE` is about a bundle's page and doesn't
apply to it.

**The store.** The page is built on demand, as a preview is, and kept beside the index, in
`.locations-page/`, a directory in the directory holding `LOCATIONS.md`. A **page file** is a
regular file directly in `.locations-page/` named `<key>.html`, where `<key>` is 64
lowercase hexadecimal characters. Nothing else in the store is a page. The store SHOULD be
left out of version control, and a viewer SHOULD write `.locations-page/.gitignore` with the
one line `*`. A viewer writes nothing for the page anywhere else, and nothing at all in a
bundle.

**The key** is the SHA-256 (§1) of the UTF-8 text of these lines, each ending in one LF:

```
dossier-locations-page
1
<the SHA-256 of LOCATIONS.md, its bytes as stored>
<the SHA-256 of PROJECT.md's title as UTF-8, or nothing when it has no title>
<one line per entry of the index, in its order: the SHA-256 of the manifest.json its manifest: reaches, its bytes as stored, or nothing when it has no manifest: or no file is there>
<the current LOCATIONS page template's sha256>
```

The second line is this section's version. It changes when the rules for building the page
change. The number of entry lines is the number of entries in the index, which the third
line fixes. The template's `sha256` is the one `template-locations/README.md` rule 1 defines
and `template-locations/VERSION.json` publishes. It covers `template/dossier.css` and
`template/fonts.css` too, because the page carries them, so a change to how dossier pages
look changes the key as well.

Computing the key reads `PROJECT.md`, `LOCATIONS.md` and each entry's `manifest.json`, and no
image or description. As with a preview, an edit that no writer recorded in a `manifest.json`,
such as `LOCATION.md` saved from a text editor, leaves the key as it was until a rebuild.

**Showing the page.** A viewer does this each time it shows the page:

1. If a bundle an entry points at is being updated (§5.7), it shows the page file in the
   store, if there is one, and goes no further until no marker is active in any of them.
2. It computes the key.
3. If `.locations-page/<key>.html` exists, it shows that file and writes nothing.
4. Otherwise it builds the page, stores it and shows it.

**Storing** is §11.1's, with `.locations-page/` for `.preview/` and a page for a preview: a
temporary file renamed into place, and only then everything else in the store removed
except `.gitignore`; nothing removed when the build or the write fails; no lock; and a
viewer that can't write the store MAY show the page it built without storing it.

**Rebuild.** A viewer MAY offer a rebuild, which builds and stores the page even when
`.locations-page/<key>.html` exists. It writes nothing in a bundle, so any viewer may do it. A
conforming writer MAY first refresh each bundle (§5.6), holding its marker (§5.7), so that
edits no writer recorded reach the key.

**Export.** A viewer MAY copy the page anywhere a person asks, to hand on as one file. The
copy is an ordinary file. The format gives it no meaning, nothing reads it, and its
`dossier-locations-key` says which inputs it was built from.

**Worked example** (`examples/valid/locations-page-current`). `PROJECT.md` has
`title: The Fixture Coast` and `locations: LOCATIONS.md`. `LOCATIONS.md`, 376 bytes, hashes to
`f143de63336a65c049bd24a3cbe24dbe715155455d2128228786fe1016accbb1` and has three entries:
HARBOR-LIGHT, whose `manifest.json` hashes to
`7ad512c25aa81918dc40517f7d661aa6c78fb4da2cf9176d6f28c7bd00e9d37d`; THE OLD QUAY, with no
`manifest:`; and SALT-STORE, `a7dceaa556aa7de428b846386825a1a1ab047bd0d7be79677e54c2c86aba0ba6`.
The title hashes to `f7edce5619feb31b32ba5fd687d2b8c9abee1407543092b97da76004108ea4e5`, and the
current LOCATIONS page template's `sha256` is
`effb622f4b8cb19f9b64363b74f341c7df1300bccddb043f8b86ac1d2c45c90f`. The key is the SHA-256 of
these 351 bytes, the fifth line empty:

```
dossier-locations-page
1
f143de63336a65c049bd24a3cbe24dbe715155455d2128228786fe1016accbb1
f7edce5619feb31b32ba5fd687d2b8c9abee1407543092b97da76004108ea4e5
7ad512c25aa81918dc40517f7d661aa6c78fb4da2cf9176d6f28c7bd00e9d37d

a7dceaa556aa7de428b846386825a1a1ab047bd0d7be79677e54c2c86aba0ba6
effb622f4b8cb19f9b64363b74f341c7df1300bccddb043f8b86ac1d2c45c90f
```

which is `95898bc7b519d3d5437542fe6d66f8666c7738cb22d1c49ad3d0bd49914c85a6`. The store holds
that file, so a viewer shows it and writes nothing. Its sections are HARBOR-LIGHT
(`id="location-64a891cc"`: `LOCATION.md`, one source, the `dock` and `lamp-room` plates and the
`storyboard-design` view), THE OLD QUAY (no bundle yet) and SALT-STORE.

### 16.7 Hosting locations [DF-99]

A host (§12) shows the LOCATIONS page read-only, as it shows a preview (§11.1, "Showing a
preview"), and writes nothing but the page's store.

- **Selecting `LOCATIONS.md`,** the file `PROJECT.md`'s `locations` names, or the
  `locations/` directory beside it, shows the LOCATIONS page. The validator's findings about
  the index and its entries go above it. When the index can't be read (§16.2, `E-CAST`), there
  is no page, and the finding goes in its place.
- **Selecting a location bundle** an entry points at shows the LOCATIONS page at that
  location's section, whose `id` is `location-` and the first 8 hexadecimal characters of the
  SHA-256 of the entry's `location` as UTF-8. That bundle's findings go above it. The bundle
  is one item, as a character's is (DF-58).
- **A location bundle no entry points at,** an orphan or a bundle in a project with no
  locations, is still one item. The host shows its finding, if it has one, and says it isn't
  one of the project's locations. It builds no page for it.
- A host MAY use a location's first selected plate, in the page's order, as its item's icon.
  The default icon is a place.

How a host lays out its findings and its items is its own. Selecting `PROJECT.md` itself is
outside this format.

---

## Appendix A. Version 1 [D2]

A reader MAY read version 1; a writer MUST NOT write it. Two shapes exist:

1. **Version 1 as specified** (SwiftSemblanzas §5): `characters/<CHARACTER>/`,
   `dossier.html`.
2. **Version 1 contents in a `.dossier` directory** (the shape of every
   bundle produced by Personaje's pilot tools as of 2026-10-07): a v1
   manifest, v1 kinds, sidecars and free-form names, inside
   `<CHARACTER>.dossier/`. Valid as version 1, reported `W-V1`.

Schema: [`schemas/manifest-v1.schema.json`](../schemas/manifest-v1.schema.json).
A validator reports `W-V1` and doesn't apply what only version 2 requires: the
differences below, completeness, staleness and `E-MULTI-SELECTED`.
Differences from version 2:

| Version 1 | Version 2 |
|-----------|-----------|
| `manifestChecksum` concatenates `sha256` strings in `files` (path) order | sorted by hash (§5.3) |
| Kinds `turnaround`, `faceSheet`, `expressions`, `wardrobe`, `palette` | `view`, `face`, `expression`; the last two removed |
| View and expression variant in `label` (`front`, `happy`) | in `variant` |
| `derivedFrom` a path string (samples) or an object `{CHARACTER.md, castMember, assetsChecksum}` (page) | an array (§7) |
| `provenance.references` absent, or path strings | `[{sha256, path, role}]` |
| `provenance.tool` a string | an object |
| Candidates and their sidecars inside `images/` | in `.generations/` |
| Free-form image names (`portrait-v3-photo-s133.png`, `face.png`, `view-front-s21.png`) | `<kind>[-<variant>]-<sha8>.png` |
| `dossier.html`, relative links | `<CHARACTER>-dossier.html`, self-contained |
| `createdAt` sometimes absent | required |

**Migration** is an implementation's tool. So that every migrator produces the
same bundle, it takes these steps, in this order:

1. Rename `<CHARACTER>/` to `<CHARACTER>.dossier/` if needed.
2. Fold each sidecar into its asset's provenance, mapping `references[].source`
   to bundle paths by `sha256` and dropping the absolute path. Record the round
   and seed from the old file name in `provenance.round` and `provenance.seed`.
3. Move candidates and sidecars to `.generations/<CHARACTER>/`.
4. Map retired kinds: `turnaround` + `label` → `view` + `variant`, `expressions`
   + `label` → `expression` + `variant`, `faceSheet` → `face`.
5. Rename selected images to content names.
6. Rewrite `derivedFrom` in the §7 shape.
7. Update `CAST.md` pointers through its writer.
8. Write the version 2 manifest.
9. Render the new page, which hashes the manifest's files, and delete
   `dossier.html`.
10. Validate.

**An asset step 4 can't map** is a `turnaround` or `expressions` with no `label`,
or a `wardrobe` or `palette`, which have no version 2 kind. The migrator MUST NOT
guess: it drops the asset entry, leaves the file where it is under its old name,
and reports it. The file stays in `files` and is `W-UNCLASSIFIED`.
