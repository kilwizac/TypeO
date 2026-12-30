# TypeO Clean-Room Binary Format & CAD Exchange Specification

> **Audience**: TypeO implementation modules (`typeo_container`, `typeo_sw`, `typeo_parasolid`, `typeo_export`, and `app`).
> **Scope**: Pure-Blood, zero-FFI parsing of native SOLIDWORKS parts, assemblies and drawings across classic MS-CFB v3/v4 and modern chunk containers. STEP AP214/AP242 uses the stored B-Rep including fitted procedural geometry. Display and regenerated mesh outputs include GLB, binary STL, OBJ + MTL and 3MF. These are observations on specific records, not compatibility guarantees by release year.
> **Clean-Room Policy**: Derived solely from open standards (`[MS-CFB]`, `[MS-OLEPS]`, ISO 10303-21, Khronos glTF 2.0, public Parasolid XT format documentation) and permissively licensed open research. Never bundle proprietary schema files, vendor SDKs, or copyrighted CAD models.

---

## Table of Contents

1. [MS-CFB v3/v4 & `[MS-OLEPS]` Specification](#1-ms-cfb-v3v4--ms-oleps-specification)
2. [Modern SOLIDWORKS chunk container](#2-modern-solidworks-chunk-container)
3. [SOLIDWORKS Document Streams & Metadata](#3-solidworks-document-streams--metadata)
4. [Tessellation & DisplayList Binary Specification](#4-tessellation--displaylist-binary-specification)
5. [Parasolid XT Binary Transmit (`x_b` / `p_b`) Specification](#5-parasolid-xt-binary-transmit-x_b--p_b-specification)
6. [Pure-Blood Exporter Specifications](#6-pure-blood-exporter-specifications)
7. [Permissive Real-World Sample Corpus & Validation](#7-permissive-real-world-sample-corpus--validation)
8. [High-Risk Edge Cases & Defensive Parsing Checklist](#8-high-risk-edge-cases--defensive-parsing-checklist)

---

## 1. MS-CFB v3/v4 & `[MS-OLEPS]` Specification

Used natively by classic SOLIDWORKS files (through SW 2014, internal build `< 8000`) and as an outer wrapper on certain hybrid files. All multi-byte integers in MS-CFB and `[MS-OLEPS]` are **little-endian**.

### 1.1 Compound File Header (512 Bytes at Offset `0x0000`)

In **v3**, the header is 512 bytes and Sector 0 begins at offset `0x0200` (512).
In **v4**, the header fields occupy bytes `0x0000..0x01FF`, followed by 3,584 zero-padding bytes; Sector 0 begins at offset `0x1000` (4096).

| Offset | Size | Field | Required / Interpretation |
|---:|---:|---|---|
| `0x00` | 8 | `HeaderSignature` | `D0 CF 11 E0 A1 B1 1A E1` |
| `0x08` | 16 | `HeaderCLSID` | Usually all zeros (ignore on read) |
| `0x18` | 2 | `MinorVersion` | Typically `0x003E` (ignore strict equality) |
| `0x1A` | 2 | `MajorVersion` | `0x0003` (v3) or `0x0004` (v4) |
| `0x1C` | 2 | `ByteOrder` | Must be `0xFFFE` (little-endian) |
| `0x1E` | 2 | `SectorShift` | `0x0009` (512B for v3) or `0x000C` (4096B for v4); `sector_size = 1 << SectorShift` |
| `0x20` | 2 | `MiniSectorShift` | Must be `0x0006` (`mini_sector_size = 64` bytes) |
| `0x22` | 6 | `Reserved` | Zeroes |
| `0x28` | 4 | `NumberOfDirectorySectors` | `0` in v3; count of directory sectors in v4 |
| `0x2C` | 4 | `NumberOfFATSectors` | Total FAT sectors |
| `0x30` | 4 | `FirstDirectorySectorLocation` | Starting SID of directory sector chain |
| `0x34` | 4 | `TransactionSignatureNumber` | Usually `0` |
| `0x38` | 4 | `MiniStreamCutoffSize` | Standard `0x00001000` (4,096 bytes) |
| `0x3C` | 4 | `FirstMiniFATSectorLocation` | Starting SID of MiniFAT chain (`ENDOFCHAIN` if empty) |
| `0x40` | 4 | `NumberOfMiniFATSectors` | Count of MiniFAT sectors |
| `0x44` | 4 | `FirstDIFATSectorLocation` | Starting SID of overflow DIFAT chain (`ENDOFCHAIN` if `<= 109` FAT sectors) |
| `0x48` | 4 | `NumberOfDIFATSectors` | Count of overflow DIFAT sectors |
| `0x4C` | 436 | `DIFAT[109]` | First 109 FAT sector IDs (`u32 LE` each) |

### 1.2 Sector Math, Special SIDs, DIFAT, FAT, and MiniFAT

- **Physical offset of sector `sid`**: `offset = (u64(sid) + 1) * u64(sector_size)`.
  - Bounds check: `offset + sector_size <= file_len` (allow tolerant truncation on the final sector only if stream size fits, emitting a warning).
- **Special Sector IDs (Sentinels)**:

| Constant | Value | Meaning |
|---|---:|---|
| `MAXREGSECT` | `0xFFFFFFFA` | Maximum valid regular sector ID (`sid <= 0xFFFFFFFA`) |
| `DIFSECT` | `0xFFFFFFFC` | Sector holds overflow DIFAT entries |
| `FATSECT` | `0xFFFFFFFD` | Sector holds FAT entries |
| `ENDOFCHAIN` | `0xFFFFFFFE` | End of sector chain |
| `FREESECT` | `0xFFFFFFFF` | Unallocated / unused entry |
| `NOSTREAM` | `0xFFFFFFFF` | Null directory entry ID (`Left`/`Right`/`Child`) |

- **Building the DIFAT → FAT Table**:
  1. Collect non-`FREESECT` entries from header `DIFAT[0..109]`.
  2. While `difat_sid != ENDOFCHAIN && difat_sid != FREESECT` and overflow count `< NumberOfDIFATSectors`:
     - Guard against cycles using a visited set and `steps <= max_sectors`.
     - Read `(sector_size / 4) - 1` `u32 LE` FAT SIDs from `difat_sid` (`127` in v3, `1023` in v4).
     - The final `u32 LE` in the DIFAT sector is the next `difat_sid`.
  3. Truncate collected FAT SIDs to `NumberOfFATSectors` (warn if mismatch).
  4. Concatenate all FAT sectors into a single `Vec<u32>` (`fat`); each FAT sector provides `sector_size / 4` entries (`128` in v3, `1024` in v4).
- **Following a FAT Chain (`read_chain`)**:
  - Maintain a `visited` bitset or step cap `min(fat.len(), expected_sectors + 1)`.
  - Reject any `sid > MAXREGSECT` (other than `ENDOFCHAIN`) or `sid >= fat.len()` with `ContainerError` (cycle or out-of-bounds).
  - Copy bytes up to exact declared `stream_size` (never return trailing sector padding).
- **MiniStream & MiniFAT**:
  - Any **non-root** stream with `stream_size < MiniStreamCutoffSize` (strictly `< 4096`) is stored in the **MiniStream** (NOT regular sectors!).
  - The **Root Entry** (Directory Entry `0`, `ObjectType == 0x05`) stores the MiniStream in **regular FAT sectors** starting at `root.start_sector`, with length `root.stream_size`.
  - Read the MiniFAT chain from regular FAT sectors starting at `FirstMiniFATSectorLocation` into `minifat: Vec<u32>`.
  - Mini-sector `msid` lives at offset `u64(msid) * 64` inside the assembled MiniStream buffer. Follow `minifat` with the same cycle/bounds guards.

### 1.3 Directory Entries (128 Bytes Each) & Tree Traversal

Read all sectors in the Directory chain starting at `FirstDirectorySectorLocation`. Each sector contains `sector_size / 128` entries (`4` in v3, `32` in v4).

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| `0x00` | 64 | `DirectoryEntryName` | UTF-16LE, NUL-terminated; max 31 UTF-16 code units + NUL |
| `0x40` | 2 | `DirectoryEntryNameLength` | Byte length **including** trailing `0x0000` NUL (`2..=64`, must be even) |
| `0x42` | 1 | `ObjectType` | `0x00` Unknown/Empty, `0x01` Storage, `0x02` Stream, `0x05` Root Storage |
| `0x43` | 1 | `ColorFlag` | `0x00` Red, `0x01` Black |
| `0x44` | 4 | `LeftSiblingID` | Directory entry index or `NOSTREAM` (`0xFFFFFFFF`) |
| `0x48` | 4 | `RightSiblingID` | Directory entry index or `NOSTREAM` |
| `0x4C` | 4 | `ChildID` | Root of child RB-tree for Storage/Root entries, else `NOSTREAM` |
| `0x50` | 16 | `CLSID` | Mixed-endian MS GUID (`u32 LE, u16 LE, u16 LE, [u8; 8] BE`) |
| `0x60` | 4 | `StateBits` | User-defined state flags |
| `0x64` | 8 | `CreationTime` | Windows `FILETIME` (100ns ticks since 1601-01-01 UTC) |
| `0x6C` | 8 | `ModifiedTime` | Windows `FILETIME` |
| `0x74` | 4 | `StartingSectorLocation` | Regular SID (Root or `size >= 4096`) or MiniSID (`size < 4096`) |
| `0x78` | 8 | `StreamSize` | `u64 LE`. **v3 critical rule**: mask upper 32 bits (`size & 0xFFFF_FFFF`)! |

- **Tree Traversal**:
  - Start at Directory Entry `0` (`ObjectType == 0x05`, Root Storage).
  - For each Storage (`0x01` or `0x05`), traverse the red-black binary search tree rooted at `ChildID` via an explicit iterative stack (avoid deep recursion) tracking a `visited` set (`entry_id < dir_entries.len()`).
  - Join path segments with `/` (e.g., `Contents/Config-0-Partition`, `SwXmlContents/COMPINSTANCETREE`). Strip leading `/` from root.
  - **Malformed RB-tree guard**: Some third-party OLE writers produce unbalanced or slightly broken sibling links; never fail if colors are invalid, only guard against cycles and out-of-range IDs.

### 1.4 `[MS-OLEPS]` Property Set Streams

Applies to `\x05SummaryInformation` and `\x05DocumentSummaryInformation` (note leading `0x05` control byte in stream name!).

#### Well-Known FMTIDs (Mixed-Endian 16-Byte GUIDs)

| Property Set | Stream Name | FMTID GUID |
|---|---|---|
| `SummaryInformation` | `\x05SummaryInformation` | `{F29F85E0-4FF9-1068-AB91-08002B27B3D9}` |
| `DocumentSummaryInformation` | `\x05DocumentSummaryInformation` (Section 0) | `{D5CDD502-2E9C-101B-9397-08002B2CF9AE}` |
| `UserDefinedProperties` | `\x05DocumentSummaryInformation` (Section 1) | `{D5CDD505-2E9C-101B-9397-08002B2CF9AE}` |

> **Important**: `DocumentSummaryInformation` and `UserDefinedProperties` share the single `\x05DocumentSummaryInformation` stream (`NumPropertySets == 2`).

#### Stream Header (`PropertySetStream`, 28 Bytes + Section Table)

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| `0x00` | 2 | `ByteOrder` | Must be `0xFFFE` (little-endian) |
| `0x02` | 2 | `Version` | `0x0000` or `0x0001` |
| `0x04` | 4 | `SystemIdentifier` | OS version/kind |
| `0x08` | 16 | `CLSID` | Mixed-endian GUID |
| `0x18` | 4 | `NumPropertySets` | `1` or `2` (cap at reasonable max e.g. `16`) |
| `0x1C` | `20 * N` | `FormatIDAndOffset[N]` | Repeated: `FMTID (16B)` + `Offset (u32 LE, from stream start)` |

#### Section Packet (`PropertySet`, at `section_offset`)

| Rel. Offset | Size | Field | Notes |
|---:|---:|---|---|
| `+0x00` | 4 | `Size` | Total byte size of this section (including `Size` field) |
| `+0x04` | 4 | `NumProperties` | Number of `(PID, Offset)` pairs |
| `+0x08` | `8 * M` | `PropertyIdentifierAndOffset[M]` | Each: `PID (u32 LE)` + `Offset (u32 LE, relative to section_offset, 4-byte aligned)` |

#### Dictionary Property (`PID == 0`, in `UserDefinedProperties`)

At `section_offset + offset`: **NO `TypedPropertyValue` header!** Begins directly with:
- `NumEntries (u32 LE)`
- For each entry: `PID (u32 LE)` + `Length (u32 LE)` + string bytes:
  - If section `CodePage` (`PID == 1`) == `1200` (`0x04B0`, UTF-16LE): `Length` is in **UTF-16 code units** (bytes = `Length * 2`), padded to a 4-byte boundary!
  - Otherwise (ANSI / UTF-8 / Windows-1252, e.g., `1252` or `65001`): `Length` is in **bytes** (includes NUL terminator), **not** padded between dictionary entries in v0 (respect exact `Length` bytes).

#### Standard Property Value (`TypedPropertyValue`, at `section_offset + offset`)

- `+0x00` (`u16 LE`): `Type` (`VT_*`)
- `+0x02` (`u16 LE`): `Padding` (must ignore / zero)
- `+0x04` (variable, 4-byte aligned): Value payload:

| `VT_*` Tag | Hex | Wire Encoding |
|---|---:|---|
| `VT_EMPTY` / `VT_NULL` | `0x0000` / `0x0001` | 0 bytes |
| `VT_I2` | `0x0002` | `i16 LE` + 2B pad |
| `VT_I4` / `VT_INT` | `0x0003` / `0x0016` | `i32 LE` |
| `VT_R4` | `0x0004` | `f32 LE` |
| `VT_R8` | `0x0005` | `f64 LE` |
| `VT_BOOL` | `0x000B` | `u16 LE` (`0xFFFF` = true, `0x0000` = false) + 2B pad |
| `VT_UI2` / `VT_UI4` | `0x0012` / `0x0013` | `u16 LE` (+2B pad) / `u32 LE` |
| `VT_I8` / `VT_UI8` | `0x0014` / `0x0015` | `i64 LE` / `u64 LE` |
| `VT_LPSTR` (`CodePageString`) | `0x001E` | `Size (u32 LE)` (byte count incl. NUL) + `Size` bytes (decode via section CodePage; UTF-8/CP1252) + zero pad to 4B |
| `VT_LPWSTR` (`UnicodeString`) | `0x001F` | `Length (u32 LE)` (UTF-16 code unit count incl. NUL) + `Length * 2` bytes UTF-16LE + zero pad to 4B |
| `VT_FILETIME` | `0x0040` | `u64 LE` (100ns ticks since 1601-01-01 UTC) |
| `VT_BLOB` | `0x0041` | `Size (u32 LE)` + `Size` raw bytes + zero pad to 4B |
| `VT_VECTOR \| T` | `0x1000 \| T` | `Count (u32 LE)` + `Count` consecutive elements of type `T` |

#### Key Standard PIDs

- **`SummaryInformation`**: `1` CodePage, `2` Title, `3` Subject, `4` Author, `5` Keywords, `6` Comments, `7` Template, `8` LastAuthor, `9` RevNumber, `12` CreateDTM (`VT_FILETIME`), `13` LastSaveDTM (`VT_FILETIME`), `18` AppName.
- **`DocumentSummaryInformation`**: `1` CodePage, `2` Category, `14` Manager, `15` Company.

---

## 2. Modern SOLIDWORKS chunk container

This family, seen in files from the 2015 era onward, uses raw DEFLATE compression, CRC-32 checksums and per-file byte-rotated stream names. Detect the container from its signatures rather than relying on a year or filename.

### 2.1 File Format Auto-Detection Order

Inspect the raw file bytes `buf` in strict order:

1. **Classic MS-CFB / OLE2 (`Ole2V3` / `Ole2V4` or `HybridOle2Modern`)**:
   - `buf.len >= 8` and `buf[0..8] == [0xD0, 0xCF, 0x11, 0xE0, 0xA1, 0xB1, 0x1A, 0xE1]`.
   - Parse with MS-CFB reader (§1). If any extracted OLE stream itself contains modern `14 00 06 00 08 00` chunks or GUID-wrapped Parasolid blobs (§3.5), classify as `HybridOle2Modern` and surface inner payloads cleanly.
2. **ZIP / OPC**:
   - `buf.len >= 4` and `buf[0..4] == [0x50, 0x4B, 0x03, 0x04]` (`PK\x03\x04`).
   - Read single-disk ZIP with 32-bit sizes and offsets, stored or raw-DEFLATE entries, and no encryption. Report `container.zip_opc` under `ModernSw`. This is a container reader, not an implementation of all 3DEXPERIENCE documents.
   - Locate the end record including its declared comment. Require an exact central directory length and entry count. Check local names, flags, methods and payload bounds **before** filtering. CRC and sizes must match either the local header or, for flag bit 3, the signed or unsigned data descriptor. Without a directory, accept only a complete sequence of self-contained local records.
   - Reject empty names and collisions after slash normalization, leading slash removal and ASCII case folding. Directory entries must represent empty content. Check extracted lengths and IEEE CRC-32 under the per-stream and total output limits; metadata-only enumeration does not inflate or verify the payload bytes.
3. **Modern SOLIDWORKS Chunk Container (`ModernSw`, SW 2015–2026+)**:
   - `buf.len >= 22`, NOT OLE2 and NOT ZIP/OPC.
   - Bytes `0..3` vary per file; bytes `4..7` typically follow `00 00 00 <key>` (e.g., `00 00 00 04`), where **`key = buf[7] & 7`** is the per-file ROL bit-rotation shift!
   - **Reliable Format Discriminator**: The 6-byte chunk marker **`14 00 06 00 08 00`** appears within the first **64 bytes** of the file (empirically at offsets `13..21`).
4. Otherwise: return `ContainerError.TooShort` for fewer than 22 bytes, or `ContainerError.BadMagic`.

### 2.2 ROL Bit-Rotation Algorithm for Stream Names

Modern SOLIDWORKS obfuscates inline stream names by rotating each byte right/left by a file-wide shift derived from header byte 7:

- **Per-file shift key**: `shift = (buf[7] & 7)` (integer in `0..=7`).
- **Decode function** (using `typeo_core.rol_u8`):
  ```
  decoded_byte = rol_u8(encoded_byte, shift)
               = (encoded_byte << shift) | (encoded_byte >> (8 - shift))   // if shift == 0, unchanged
  ```
- **Validation**: Every decoded byte in a valid stream name must be printable ASCII (`0x20 <= b && b <= 0x7E`, non-empty, length `1..=512`).
- Note: Stream names in modern containers are **UTF-8 / ASCII** (e.g., `Contents/Config-0-Partition`, `docProps/custom.xml`, `swXmlContents/COMPINSTANCETREE`, `_MO_VERSION_17000/...`), NOT UTF-16LE! (UTF-16LE is used inside MS-CFB directory entries and inside binary payloads like `ExternalReferences` / body names).

### 2.3 Modern Chunk Framing & Stream Extraction Loop

Scan linearly from `search_pos = 0` for the 6-byte marker `MARKER = [0x14, 0x00, 0x06, 0x00, 0x08, 0x00]`:

| Offset from Marker | Size | Field | Type / Rule |
|---:|---:|---|---|
| `+0x00` | 6 | `Marker` | `14 00 06 00 08 00` |
| `+0x06` | 4 | `TypeId` | `u32 LE` |
| `+0x0A` | 4 | `ExpectedCrc32` | `u32 LE` — IEEE 802.3 / ISO 3309 CRC-32 over **uncompressed** payload |
| `+0x0E` | 4 | `CompressedSize` (`csz`) | `u32 LE` (sanity cap: `<= 64 MiB`) |
| `+0x12` | 4 | `UncompressedSize` (`usz`) | `u32 LE` (sanity cap: `<= 200 MiB`) |
| `+0x16` | 4 | `NameSize` (`nsz`) | `u32 LE` (`1..=512`) |
| `+0x1A` | `nsz` | `EncodedName` | ROL-encoded ASCII/UTF-8 stream path |
| `+0x1A + nsz` | `csz` | `CompressedPayload` | **Raw DEFLATE** (RFC 1951 — NO zlib header, use `std.compress.deflate.inflate_raw`) |

**Validation & Cursor Advancement Rules**:
1. Check header bounds (`marker_pos + 0x1A <= buf.len`), `nsz in 1..=512`, `csz <= 64 MiB`, `usz <= 200 MiB`, `name_end = marker_pos + 0x1A + nsz <= buf.len`, `data_end = name_end + csz <= buf.len`.
   A complete marker followed by an incomplete header, name, or declared payload raises `modern.truncated_chunk`. Do not present earlier surviving streams as a complete conversion. A cut **between** complete records without a following marker cannot be detected from this framing alone.
2. Decode `name = rol_decode(buf[name_start..name_end], key)`. Verify `is_valid_stream_name(name)`.
3. Inflate `buf[name_end..data_end]` via **raw DEFLATE** with `max_out = usz` (plus small safety margin or exact check).
4. Verify **`decompressed.len == usz`** AND **`crc32_ieee(decompressed) == expected_crc32`**!
5. **If valid**: Store stream in `ContainerArchive` and advance `search_pos = data_end`.
   - **Duplicate stream name policy**: If `name` already exists, keep the first valid stream as primary AND record a `Warning` diagnostic (and retain duplicate offsets/metadata for `Partition` inspection so duplicate partitions are never silently hidden!).
6. **If invalid** (non-stream index record or incidental byte sequence):
   - Optionally classify non-stream index records sharing the `14 00 06 00 08 00` marker for diagnostics:
     - **Cache cell record**: `usz > 0`, `u32(+0x0A) == usz * 2`, `u32(+0x0E) == usz / 2`, valid ROL name at `+0x1A`.
     - **Directory entry record**: `u32(+0x0A) == 0`, `u32(+0x12) == 0`, `nsz` at `+0x16` (`1..500`), 40-byte header (`+0x00..+0x28`), ROL name at `+0x28..+0x28+nsz`, 6-byte trailer.
   - Advance `search_pos = marker_pos + 6` and continue scanning.

---

## 3. SOLIDWORKS Document Streams & Metadata

### 3.1 Document Kind & Version Decoding

- **Document Kind (`SwFileKind`)**:
  - Primary: file extension (`.SLDPRT` → `Part`, `.SLDASM` → `Assembly`, `.SLDDRW` → `Drawing`, case-insensitive).
  - Content heuristics when extension is unavailable: presence of `swXmlContents/COMPINSTANCETREE` with `<swReference>` → `Assembly`; `SheetPreviews/SheetNames` or `swXmlContents/KeyWords` containing `<Sheet>` → `Drawing`; `Contents/Config-0-Partition` or `FeatureBodies/LocalBodies` → `Part`.
- **Version Decoding**:
  1. **Modern Stream Prefix `_MO_VERSION_<N>/...`**: Scan all stream names for prefix `_MO_VERSION_`, parse decimal integer up to `/`, take the **maximum** value across all streams.
  2. **Legacy / Auxiliary Sources**: `Header2`, `ISolidWorksInformation` (UTF-16LE text / version markers), `docProps/ISolidWorksInformation.xml`, `\x05SummaryInformation` `AppName` / `RevNumber`.
  3. **SOLIDWORKS Commercial Year ↔ Internal Major Build Code Table**:

| Build Code | SOLIDWORKS Release | Build Code | SOLIDWORKS Release |
|---:|---|---:|---|
| `1500` | SOLIDWORKS 2000 | `9000` | SOLIDWORKS 2016 |
| `1750` | SOLIDWORKS 2001 | `10000` | SOLIDWORKS 2017 |
| `1950` | SOLIDWORKS 2001Plus | `11000` | SOLIDWORKS 2018 |
| `2200` | SOLIDWORKS 2003 | `12000` | SOLIDWORKS 2019 |
| `2500` | SOLIDWORKS 2004 | `13000` | SOLIDWORKS 2020 |
| `2800` | SOLIDWORKS 2005 | `14000` | SOLIDWORKS 2021 |
| `3100` | SOLIDWORKS 2006 | `15000` | SOLIDWORKS 2022 |
| `3400` | SOLIDWORKS 2007 | `16000` | SOLIDWORKS 2023 |
| `3800` | SOLIDWORKS 2008 | `17000` | SOLIDWORKS 2024 |
| `4100` | SOLIDWORKS 2009 | `18000` | SOLIDWORKS 2025 |
| `4400` | SOLIDWORKS 2010 | `19000` | SOLIDWORKS 2026 |
| `4700` | SOLIDWORKS 2011 | *(formula >= 2012)* | `year = 2012 + (code - 5000) / 1000` |
| `5000` | SOLIDWORKS 2012 | | |
| `6000` | SOLIDWORKS 2013 | | |
| `7000` | SOLIDWORKS 2014 | | |
| `8000` | SOLIDWORKS 2015 *(modern container)* | | |

> **Note**: `_MO_VERSION_<N>` stream numbers track internal serialization schema milestones (e.g., `2070` = `CMgrHdr`→`CMgrHdr2` switch; modern files reach `15000+`). Store both raw build/MO code and inferred `major_year` (`Option<u32>`).

### 3.2 Document & Custom Properties (Dual-Era Strategy)

Parse from **both** modern XML streams (SW 2015+) and classic `[MS-OLEPS]` streams (OLE2), merging with config-level overrides taking precedence over file-level properties:

- **Modern XML Streams (`docProps/*`)**:
  - `docProps/core.xml` (`<cp:coreProperties>`): Dublin Core mappings:
    - `dc:creator` → `Author`, `dc:lastModifiedBy` → `LastSavedBy`, `dc:title` → `Title`, `dc:subject` → `Subject`, `dc:keywords` → `Keywords`, `dc:description` → `Comments`, `dcterms:created` → `CreateDateTime`, `dcterms:modified` → `LastSaveDateTime`.
  - `docProps/custom.xml` (file-level) and `docProps/Config-<N>-Properties.xml` (config-level):
    - Root contains `<propertySection name="UserDefinedProperties">`, children `<property name="KEY">`, value inside first child among `vt:lpstr`, `vt:lpwstr`, `vt:i4`, `vt:i2`, `vt:ui4`, `vt:ui2`, `vt:r8`, `vt:bool`, `vt:date`, `vt:filetime`.
    - **SW 2024 system-PID quirk**: Real SW 2024 XML property streams include OLE system PIDs with empty `name=""` (e.g., `pid="1"` CodePage `65001`, `pid="22"` `LinksDirty`). Skip `<property>` elements whose `name` attribute is empty when populating user custom properties.
  - `docProps/ISolidWorksInformation.xml`:
    - Contains `SW-Configuration Name` and mass properties string: **14 comma/space-separated `f64`s** (SI units: meters, m³, m², kg, kg·m²):
      `[cog_x, cog_y, cog_z, volume, surface_area, mass, Ixx, Iyy, Izz, Ixy, Ixz, Iyz, ...]` (minimum 12 parsed doubles).
  - `docProps/Config-<N>-Cutlist-Properties.xml` (weldment parts):
    - `<Configuration Name="..."><Feature Name="..."><CustomProperty Name="QUANTITY">N</CustomProperty></Feature></Configuration>`.
- **Classic OLE2 Streams**:
  - `\x05SummaryInformation` and `\x05DocumentSummaryInformation` via §1.4 `[MS-OLEPS]`.

### 3.3 Preview Thumbnail Extraction (`PreviewPNG` / `Preview`)

- **Lookup order**:
  - Parts/assemblies: prefer the selected slot's `Config-<N>-PreviewPNG` or nested `Config-<N>/PreviewPNG` over a document-wide `PreviewPNG`. Never borrow a different slot's preview. A requested assembly configuration that is not confirmed active cannot use a shared preview.
  - Drawings (`.SLDDRW`): match sheet name index from `SheetPreviews/SheetNames` → `Images/Sheet_<idx>`, fallback `PreviewPNG`.
- **Critical Parsing Rule**: SOLIDWORKS sometimes prepends binary wrapper bytes before the PNG header!
  - Scan the stream for the 8-byte PNG signature: `89 50 4E 47 0D 0A 1A 0A`.
  - For named sheets and model-based views, do not treat a signature as proof of a decodable image. Validate IHDR dimensions (1–32,768 per axis), 8-bit noninterlaced grayscale, grayscale+alpha, RGB or RGBA, chunk framing/order and CRCs, IDAT zlib consumption, exact scanline sizes, filter bytes and IEND. Limit each encoded PNG to 32 MiB and charge expanded scanlines against the shared preview budget.
  - `SheetPreviews/SheetNames` starts with a little-endian `u16` count followed by MFC UTF-16LE strings and a zero-based `u32` active index. Pair each slot with `Images/Sheet_N`. Never substitute another sheet on an explicit request. `ModelBasedImages/ModelBasedImageN` is a separate, zero-based index, not a camera transform or semantic PMI record.

### 3.4 `SwXmlContents` XML Streams

> **Leading-byte quirk**: Streams under `swXmlContents/` (especially `KeyWords`) may begin with a non-XML serialization tag byte (e.g., `0x56`) or UTF-8 BOM (`EF BB BF`) before `<?xml` or `<`. Always skip bytes until the first `<` (`0x3C`) before XML parsing!

#### `swXmlContents/COMPINSTANCETREE` (Assemblies `.SLDASM`)

Root element: `<swSolidWorks>` (namespace `http://www.solidworks.com/sw2003/schema` may be present/prefixed; match local tag names).

```xml
<swSolidWorks>
  <swHeader>
    <!-- First <swFile> entry is the top-level document itself -->
    <swFile id="f0" swPath="C:\Projects\TopAsm.SLDASM" />
    <swFile id="f1" swPath="C:\Projects\Parts\Bracket.SLDPRT" />
  </swHeader>
  <swConfigurationList>
    <swConfiguration swModelRef="m0" swMostRecentConfiguration="YES" />
  </swConfigurationList>
  <swModelList>
    <swModel id="m0" swFileRef="f0" swConfigurationId="0"
             swConfigurationName="Default" swMostRecentConfiguration="YES">
      <swReference swName="Bracket-1" swModelRef="m1"
                   swConfigurationName="Default"
                   swComponentReference="B1"
                   swSuppressed="NO" swHidden="NO" swExcludeFromBOM="NO"
                   swTransform="1 0 0 0 0 1 0 0 0 0 1 0 0.05 0 0 1" />
    </swModel>
    <swModel id="m1" swFileRef="f1" swConfigurationId="0" swConfigurationName="Default" />
  </swModelList>
</swSolidWorks>
```

- **Selecting the top-level assembly model**:
  1. Index `<swFile>` by ID and `<swModel>` by ID. The first file is the root owner. A reused part name is not an occurrence key.
  2. Prefer the selected `swConfiguration` declaration and its `swModelRef`; use `swMostRecentConfiguration="YES"` for the default, not slot zero. Use an explicit declaration’s `swName` even when several flexible snapshots point at the same model or have the same underlying `swConfigurationName`. Validate that the model belongs to the root file.
  3. In older trees without a named declaration, consider the root model’s configuration name or slot. Do not use a child model with the same slot. Unknown or ambiguous explicit choices are errors.
  4. Visit each reference path, retaining `swReferenceNumber`, `swID`, `swComponentReference`, model/file binding, flags and the child model’s `swLastModifiedStamp`. `bom --format tree` emits parent IDs plus row-major local and world matrices for column vectors. A missing transform makes the world placement unknown below it; do not substitute identity.
  5. A reference with `swZone="YES"` is an [envelope](https://help.solidworks.com/2025/english/solidWorks/sldworks/t_Creating_Assembly_Envelopes.htm), even when `swExcludeFromBOM="NO"`. Keep this occurrence-level `envelope` flag distinct from `exclude_from_bom`, visibility and suppression. Skip the whole reference branch in grouped quantities, not other uses of the same model. Retain the branch in the occurrence tree and warn when exporting its geometry to STEP.
- **Abbreviated / Suppressed `<swReference>` Rule**:
  - When `swSuppressed` attribute is **absent**, SOLIDWORKS wrote an abbreviated entry for a **suppressed** component → treat as `is_suppressed = true`, `is_hidden = true`, `exclude_from_bom = true`, fall back to `model_config_names[swModelRef]` for configuration name, and default transform to Identity.
  - Boolean attributes accept `"YES"`, `"TRUE"` (case-insensitive) as `true`.
- **`swTransform` Matrix Layout (16 space-separated `f64`s, units = meters)**:
  - A homogeneous 4×4 matrix for **row vectors** (`p' = p * M`), written row by row:
    - `[0..3]`, `[4..7]`, `[8..11]`: images of the local X, Y and Z axes. `[3]`, `[7]`, `[11]` are `0`.
    - `[12..15]`: translation `[tx, ty, tz]` in **meters**.
    - `[15]`: `1`.
  - Transpose it to get a column-vector matrix.
  - This is not the `IMathTransform.ArrayData` layout (3×3 basis rows, translation at `[9..12]`, scale at `[12]`, zeros after). The parser accepts that one too, because it always has `arr[15] == 0`.
  - Require nonsingular, mutually orthogonal basis columns after conversion. Preserve mirrors and axis scales in saved-display exports. Compose nested sub-assemblies via `T_world = T_parent * T_local`; composing rotation and nonuniform scale can give a non-orthogonal world matrix even when each local placement is valid.

#### `swXmlContents/MATERIALTREE` (Materials & Appearances)

- Stores per-configuration and per-body material links, database path (e.g., `solidworks materials.sldmat`), material name, physical density (`DENS` in kg/m³), and visual shader/color properties (`RGB` diffuse/ambient/specular/transparency).
- Extract `<material>` / `<classification>` / `<property name="DENS" value="..."/>` elements defensively; populate `MaterialInfo` with optional fields when partial.

#### `swXmlContents/KeyWords` (Config Slots & Drawing Sheets)

- **Parts/Assemblies**: `<Configuration SourceIndex="<partition_idx>" id="<resolved_features_idx>"/>` maps configurations to partition indices.
- **Drawings (`.SLDDRW`)**: `<Keywords><Sheet Type="Sheet|Blatt|List" Name="Sheet1"><View Name="Drawing View1" Description="Default">Part1.SLDPRT</View></Sheet></Keywords>`. Skip template/format nodes (which lack `<View>` children and carry localized multi-word `Type` like `"Sheet Format"`).
  - Additional drawing records can occur in `SW-All Sheet Format Data` (groups of 8 or 11 `@`-delimited fields per sheet, including size in meters and scale) and `SW-Config-Model-View-Sheet-List`. Bind these by sheet; an absent view or configuration is not a default model selection.

#### `swXmlContents/Features`, properties and tables

- Match `swConfiguration/@swID` and `swName` to a known slot and exact saved name, not a generated fallback. Read `swConfigurationNeedsUpdate` as a nullable flag during configuration discovery, even without loading Parasolid. A positive flag in either `Features` or `COMPINSTANCETREE` for the selected assembly configuration blocks STEP and mesh gap filling. An inactive configuration's flag does not block the selected one.
- Follow `swModelRef` to a unique `swModel/@id`, and require matching `swConfigurationId` and `swConfigurationName` before exposing a numeric `swLastModifiedStamp`. An invalid stamp leaves the revision unknown, not the model identity. A stamp is a saved revision hint, not a content hash.
- Resolve `SW-MassProp-Config-N` by **slot**, not array position. The saved values are center of mass (m), volume (m³), area (m²), mass (kg) and inertia terms. Leave ambiguous, invalid or missing caches unknown. Unqualified mass is not copied to every configuration.
- `swXmlContents/Tables` contains authored data, independent of the assembly tree. Read `Table_Type`, `Display_Name`, `Num_Rows`, `Num_Cols`, optional `ReferencedDocument` and `ReferenceConfigurations`. Keep numbered `Row` / `Column` coordinates and ordered `Cell/Text_Element/@Text` runs. For rectangular tables only, emit CSV with embedded lines between runs. A title block with extra slots must not be shifted to fit its declared column count.

### 3.5 `ExternalReferences` & Windows→POSIX Path Resolution

- **Stream Locations**: `ExternalReferences`, `ReferenceData`, `Contents/ExternalReferences`, plus `<swHeader>/<swFile swPath="..."/>` in `COMPINSTANCETREE`.
- **Binary Extraction Pattern**:
  - Scan stream bytes for UTF-16LE Windows drive-letter starts (`[A-Za-z]\0:\0\\\0`) or UNC starts (`\\\0\\\0`), reading UTF-16LE code units (`>= 0x0020 && != 0xFFFF`) until a path ends with `.sldprt` or `.sldasm` (ASCII case-insensitive). Deduplicate case-insensitively.
  - Also scan MFC length-prefixed UTF-16LE strings: `FF FE FF <u8 unit_count> <2 * unit_count bytes UTF-16LE>`.
- **Read policy**: library parsers report paths; only the CLI resolves files. Normalize Windows separators and rooted prefixes, reject traversal and invalid segments, then apply an explicit basename map if supplied. Such a map replaces **all** references to that filename. `IC~~` addresses `ImportedComp/<filename>` in the saved package, not a search for a newer import in an external parent.
- Match embedded component names by Unicode lowercase within their chosen archive. Multiple streams matching the same name are ambiguous even if one matches the saved spelling exactly. A mapping splits at the first case-insensitive `.SLDPRT=` so a filename such as `Pin_L=20.SLDPRT` can be mapped. Case and slash aliases may reuse a definition, never the placement itself.
- Distinct saved paths cannot claim the same embedded stream, including an imported subassembly used as a virtual owner. Keep each parent archive's stream names separate. Strip `__ZLB` from a physical entry only when the container registered a decoded alias; a literal modern stream can have that suffix.
- `VC~~` or the virtual-component flag addresses `VirtualComp/<stem before ^>`. **Before definition reuse**, match a nested virtual part's `^owner` suffix case-insensitively against its saved ancestors, including the root. Only a unique root or immediate-parent owner is supported. A missing nested suffix or multiple matches blocks STEP, even with matching revision stamps or when only one payload is available. For a parent-owned stream verify the owner's manifest and include the parent's saved path and virtual flag in the definition key. Two same-named siblings in different directories can embed different parts at the same stream path.
- Use the same owner scope for grouped BOM quantities and inferred display reuse. Normalize case and path separators for saved paths, not configuration names. Repeated occurrences of one owner can share an identity. Keep ambiguous virtual occurrences separate; never combine them with an external file of the same name.
- Otherwise compare suffixes of the saved path, **longest first across all enabled roots**. Resolve each path segment within its directory. Reject ambiguity, links on traversed components and distinct saved paths that silently collapse to one candidate. Compare resolved file identities where available, not just the spelling of the search roots. Search beside the assembly unless `--no-local` is set, plus repeated `--search-dir` roots. Do not search arbitrary subtrees or automatically open the saved drive/UNC path.
- `inspect` and `bom` do not resolve external geometry. STEP requires every nonsuppressed part, even if hidden or excluded from the grouped BOM. A nonexistent reference blocks the entire export. `--match-revisions` additionally requires known equal source/expected stamps.

### 3.6 Configuration Discovery & Parasolid Blob Extraction

- **Configuration Discovery**:
  - Collect unique integer indices `N` from stream names matching `Contents/Config-<N>`, `Contents/Config-<N>-*`, or `docProps/Config-<N>-*`.
  - Resolve the slot name from `CMgrHdr2`, the root component tree, `KeyWords`, cutlist properties, then the `"Configuration"` custom property. For a single slot numbered zero, also try `ISolidWorksInformation.xml` `"SW-Configuration Name"`. Otherwise use `"Config-<N>"`.
  - For default selection, prefer the selected assembly tree, active `CMgrHdr2` entry, then the information property. Before falling back to the first name, accept a unique `swMostRecentConfiguration` from a single reliable `Features` stream only if its slot and name are unambiguous and any referenced model agrees. Use the same selection for bodies, displays and previews. A first-name fallback alone does not select a numbered display among multiple slots.
- **`Contents/CMgrHdr2` layout** (little-endian):
  - The class name `dmConfigMgrHeader_c` is followed by a `u16` configuration count.
  - Each entry is a `u32` active flag (`0` or `1`), an MFC UTF-16 name (`FF FE FF`, length, code units), then the `u32` `N` of its `Config-<N>` streams. The first entry follows the class name `dmConfigHeader_c`; later ones follow the MFC class tag `03 80`.
  - Exactly one entry is active. Ignore the list if that does not hold or the entry count differs from the stored count.
- **Parasolid Stream Selection Order (CRITICAL!)**:
  1. **Primary (Native SOLIDWORKS parts)**: `Contents/Config-<N>-Partition` (or `Config-<N>-Partition`).
  2. **Fallback (Imported STEP/IGES/Vendor parts)**: `Contents/Config-<N>-FeatureBodies/LocalBodies` and `Contents/Config-<N>` — imported parts frequently leave `Config-<N>-Partition` empty and store their solid bodies as part transmits under `LocalBodies`!
  3. **Both present**: Keep the partition and current imported bodies. A deleted or suppressed import can still have a complete transmit, and distinct current bodies can be coincident. Use saved body state where available. Only for imports without directory state, treat at least 50% shared vertices with the partition as evidence of an earlier version.
  4. **One configuration**: Never combine bodies from different `Config-<N>` streams. Each holds the whole part in one configuration.
  5. **Exclude**: Never select `Config-<N>-GhostPartition` as primary model geometry (report only in stream diagnostics).
  6. **Linked imports**: an empty active partition may be accompanied by one `Multi_CAD_Imported` feature. Require a clean, unique saved configuration and linked model/path binding, an unambiguous `mbBodyImportIDMaps_c`-associated record in the matching resolved features and a single supported part body. Do not load an external CAD file merely because its name appears in an XML attribute.
- **Named `LocalBodies` directories** (observed layouts, little-endian):
  - A `u32` group count precedes nonempty MFC UTF-16 names (`FF FE FF`, `u8` length or `FF` then `u16` length, in code units). In the older layout one body follows each name. In the grouped layout each name is followed by `u32 0`, a positive `u32` body count and that many records. Require the same layout throughout.
  - Each record is `u32 inactive`, `u8 0`, `u32 outer`, `u8 0`, `u32 size`, then exactly `size` bytes beginning at the GUID below. Require `outer == size + 5`, complete chunk framing and exact consumption of the directory. Never recover a partial model by scanning past a damaged recognized directory.
  - `inactive == 0` selects a current body, including a hidden one. `inactive == 1` retains the raw transmit for inspection and extraction only. Reject other values. Charge all records, including history, against the extraction budget. This is not feature-tree evaluation.
  - `extract-xt --bodies-dir` is narrower than raw extraction. Require an exact, non-derived part configuration explicitly marked `swConfigurationNeedsUpdate="NO"`, an empty binary partition containing only `WORLD`, and one indexed directory with known state for every record. Reject ambiguous paths, including case-only duplicates. Warn if the active configuration's display and model stamps differ. Each active binary part transmit must parse through its terminator without trailing bytes, pass the pointer checks and have a single root `BODY`, face records and no assembly, instance or world nodes. Validate the set before writing. Do not infer activity from filenames, vertex overlap or body order.
  - Output `body-N.x_b` uses the original zero-based blob index `N`, including gaps. `bodies.json` records the configuration, skipped partition and inactive indices, and the filename, blob index, byte length and face record count for each current body. Write it only after the individual files have been published without overwriting. Incomplete I/O can leave a directory without a manifest; discard it. Bytes are copied as saved, with no fabricated wrapper or cross-body renumbering. This is not a geometric validity check.
- **GUID-Wrapped Parasolid Blob Format** (inside both OLE2 and modern streams):
  - Scan stream bytes for the 16-byte marker:
    `BLOB_GUID = 23 1D D5 71 DA 81 48 A2 A8 58 98 B2 1B 89 EF 99`

| Offset from Marker | Size | Field | Notes |
|---:|---:|---|---|
| `-0x04` | 4 | `BlobSize` | `u32 LE` total record byte budget (if 0, scan to stream end) |
| `+0x00` | 16 | `Marker` | `23 1D D5 71 DA 81 48 A2 A8 58 98 B2 1B 89 EF 99` |
| `+0x10` | 4 | `DecompressedSize` (`dsz`) | `u32 LE` of chunk 0 |
| `+0x14` | 4 | `CompressedSize` (`csz`) | `u32 LE` of chunk 0 |
| `+0x18` | `csz` | `ZlibChunk[0]` | **RFC 1950 zlib** stream (first byte `0x78`; use `std.compress.deflate.inflate_zlib`) |
| *repeat* | `8 + csz_k` | `ContinuationChunk[k]` | `u32 LE dsz_k`, `u32 LE csz_k`, `csz_k` RFC 1950 bytes. Charge the full expansion, require exact compressed consumption and output size, and respect the declared record boundary. A zero-size pair may terminate the record. |

  - **Optional SolidWorks Body Name**: Within the 200 bytes immediately preceding `Marker`, find the last occurrence of `FF FE FF <u8 n> <2*n bytes UTF-16LE>` and decode as the body label (e.g., `"Imported1"`, `"Boss-Extrude1"`).
  - **Transmit classification**: binary `PS` or text `**` payloads can be retained for raw extraction. Distinguish `(partition)`, full part transmits and rollback `(deltas)`; never count deltas as another body. `--to x_b` requires binary. XT decoding for STEP uses neutral binary. Truncation, a failed checksum or an over-budget sibling is not permission to export just the other bodies.
  - **Classic `__ZLB`**: the outer CFB stream starts with `BLOB_GUID` at offset zero, followed by little-endian `(dsz, csz)` and exactly `csz` RFC 1950 bytes per block. A final `(0, 0)` must end the stream. Expose a suffix-free decoded stream only if its name does not collide and every block verifies. Do not confuse this layer with embedded XT records in its decoded contents.

#### Assembly-specific replacements

A saved assembly edit can replace one occurrence but not another occurrence of the same part. For the supported one- and two-level case, cross-check `swAssemblyFeatureEffectedComponents`, `swUserComponent/@swReference`, numbered component IDs, the affected file, feature ID and owner-local `swBodyXform` against the composed placement. The transform is evidence, **not** an extra placement. Bind the typed `Contents/Config-N-Attachment` record to the exact target. In classic files the named `Config-N_caBody_K` stream contains a length wrapper and a GUID record at offset 9; modern `Config-N_caBodyPartition_<hex>` names require the saved mapping, never lexical or spatial order.

Require a fresh, matching original part revision and one closed replacement solid. Check overlap with the original and the replacement vertices against the occurrence’s own saved display. Split the product definition and affected ancestors only on that path. Missing, inconsistent, nested-owner or ambiguous evidence blocks STEP rather than substituting an unedited part.

### 3.7 Equation-driven return bends

The following is an observed subset of saved records, not a general SOLIDWORKS feature interpreter. Check a single active, up-to-date, non-derived part configuration with one matching partition. Limit the configuration and resolved-feature streams to 2 MiB each and each XML input to 256 KiB. Only load the resolved features on demand when the configuration contains a relation, a two-entity reference dimension, an arc handle and a point-to-plane distance.

1. Require one `moRelMgr_c` relation with a `moLengthParameter_c` target, two consistent copies of the left side, and a single input from the same named sketch. Cross-check the serialized operator, decimal and reference tokens, UTF-16 positions, reference context, expression text and redundant right side. Parse at most 48 tokens with nesting bounded at 12. Allow only arithmetic yielding a finite affine length with nonzero slope and constant divisors. Never execute expressions. Substituting the cached input must reproduce the saved target.
2. Bind the 3D sketch and sweep by name and ID to `KeyWords`. Require millimeter document units. Check each active dimension against the displayed decimal precision; do not take rounded XML as the working dimension. Walk the counted sketch distances, including inactive entries and the target's parameter back-reference. Verify the three perpendicular distances anchoring one port, the other port's measured distance to a base plane, the target's two point handles, both line axes, both arc tangencies, and coincidence and concentricity with the saved external references. Do not resolve external files. Reject extra active constraints or mismatches.
3. Check the saved body against the sketch before changing any coordinates. Require a single untransformed hollow solid, two annular ends, four straight cylinders, two concentric toroidal patches and eight circular edges with consistent incidence and orientation. Check both radii, diameter, wall, endpoints, joins, center, axis and positive leg lengths. The evaluated length must already match the saved length or be independently corroborated by the target wrapper. The wrapper alone is not a current length.
4. By default, report the discrepancy without changing geometry. With `--resolve-bends`, translate only the bend and its two tangent stations by the evaluated minus saved length along the leg direction. Keep both ports fixed. Apply requested export scaling afterwards. Never apply the adjustment to a saved assembly replacement, a raw transmit or a mesh. A recognized but unverified candidate blocks the opt-in export, as does a selection without any verified match.

`parts[].bend` records the dimension names, cached and current inputs, saved and evaluated target, corroboration and applied delta in source millimeters. `verified_bend_instances` and `adjusted_bend_instances` count placed occurrences, not unique definitions. The method does not solve in-context references, general sketches or mates.

---

## 4. Tessellation & DisplayList Binary Specification

Used for fast mesh extraction (`STL`, `OBJ`, `glTF`/`GLB`) without evaluating B-Rep surfaces. Coordinates are stored in **meters** (`f32 LE`).

### 4.1 Modern `uoTempFaceTessData_c` / `FaceTessellations` Table Layout

Appears inside `FaceTessellations/*` (SW 2023–2024+ assemblies/parts) and inside modern `Contents/DisplayLists*` / drawing tessellation streams.

1. **Class-marked streams (`Contents/DisplayLists*`)**: Scan the inflated stream for the ASCII class marker `"uoTempFaceTessData_c"` and optionally collect preceding MFC model-reference strings (`FF FE FF <u8 len> <utf16le>` ending in `.sldprt`/`.sldasm`) to associate each table with its owning part stem.
2. **Headerless `FaceTessellations/*` streams (SW 2023–2024+ assemblies)**: Real SW 2024 `.SLDASM` files store packed 6-descriptor face-tessellation blocks inside `FaceTessellations/*` sub-streams (e.g., `FaceTessellations/000-000-001`, excluding `FaceTessellations/Directory`) **without** any `"uoTempFaceTessData_c"` ASCII marker! Scan these streams directly for the validated `(4, 8, 2, S) + strip_lengths + (12, 100, 2, V)` 6-descriptor signature (advancing past each matched table end).
3. Within each candidate region (between consecutive `"uoTempFaceTessData_c"` markers or directly across a headerless `FaceTessellations/*` stream), validate the **6-descriptor table** (each descriptor is 16 bytes immediately followed by its packed array payload):

```
Descriptor (16 bytes LE):
  +0x00  item_size : u32 LE   // byte width of one element
  +0x04  kind      : u32 LE   // SOLIDWORKS internal type tag
  +0x08  flags     : u32 LE   // must equal 2
  +0x0C  count     : u32 LE   // element count (cap <= 20_000_000)
  +0x10  payload   : [u8; item_size * count]
```

| Index | `item_size` | `kind` | `flags` | Payload Meaning & Invariants |
|---:|---:|---:|---:|---|
| `0` | `4` | `8` | `2` | `strip_lengths: [u32 LE]`. Every `L_i >= 3`. Let `V = sum(L_i)`, `E = sum(2*L_i - 2)`. |
| `1` | `12` | `100` | `2` | `vertices: [f32x3 LE]`. Must satisfy `count == V`; all components finite. |
| `2` | `12` | `100` | `2` | `normals: [f32x3 LE]`. Must satisfy `count == 0 || count == V`; all finite. |
| `3` | `4` | `8` | `2` | `endpoint_params: [f32 LE]`. Must satisfy `count == 0 || count == E`; all finite. |
| `4` | `4` | `8` | `2` | `strip_endpoint_counts: [u32 LE]`. `count == Desc0.count`; `val[i] == 2*L_i - 2`. |
| `5` | `1` | `8` | `2` | `endpoint_flags: [u8]`. Must satisfy `count == 0 || count == E` (matches Desc3 emptiness). |

Check gaps between decoded tables for evidence of an unread face: paired vector arrays followed by the endpoint header, or a vector header preceding endpoint counts and byte flags. Vector arrays alone, even with preceding strip lengths, also occur in other records. Do not count them as missing faces. This is a diagnostic, not a proof of completeness. Indexed slots must also satisfy their explicit face counts.

4. **Triangle Strip Unpacking** (preserves consistent outward winding):
   - Maintain running `base = 0`. For each strip length `L` in `strip_lengths`:
     - For `i` in `0..(L - 2)`:
       - If `(i & 1) == 0`: emit triangle `(base + i, base + i + 1, base + i + 2)`.
       - If `(i & 1) == 1`: emit triangle `(base + i, base + i + 2, base + i + 1)`.
     - `base += L`.
   - After assigning strip parity, a scene may omit duplicate-point or exactly collinear triangles with a warning. Three points with two identical coordinates across all three lie on an axis-parallel line. Otherwise require reversible binary32 edge differences (their products are exact in binary64) and a zero cross product; never use an area epsilon. Compact spans without changing the surviving index order. Do not drop an entire collapsed mesh silently.

### 4.2 Classic / Pre-2023 `DisplayLists__ZLB` / `DisplayLists__Zip` / `DisplayLists`

- **Decompression Framing**:
  - In **Modern SW 2015+**: `Contents/DisplayLists*` is already inflated by the modern container's raw DEFLATE layer.
  - For **classic OLE2**, the verified GUID-framed `__ZLB` format is described in §3.6. Standalone zlib and short legacy length prefixes can also occur in display data. `__Zip` is not assumed to have the same framing as `__ZLB`.
- **MFC `CArchive` Header Markers & Defensive Parsing**:
  - MFC serializes class descriptors as `FF FF <u16 LE schema_ver> <u16 LE name_len> <ASCII class name>` (e.g., `uoTempFaceTessData_c`, `moTess...`, `moBodyDisp...`).
  - **Parser priority**:
    1. Prefer the six-descriptor table scanner with the `V`/`E` cross-checks above. A valid table alone says nothing about the occurrence that owns it.
    2. Fallback for legacy pre-2015 display lists lacking `uoTempFaceTessData_c`: scan for contiguous `(u32 count, [f32; 3*count])` vertex/normal blocks and `(u32 strip_count, strip_lengths...)` structures guarded by strict sanity checks: finite floats, bounding-box extent `1e-7 < diag < 1e4` m, non-degenerate triangles, unit-ish normals (`0.5 < |n| < 1.5`). Emit a `Warning` diagnostic whenever heuristic fallback is triggered.
  - **Availability**: a display is optional even for the active configuration. Verify revision and configuration evidence when available.

### 4.3 Display revisions

Two independently stored markers were consistent across the tested part and assembly files:

- The second little-endian `u32` of the 12-byte root `ModelStamps` matched the active model's `swLastModifiedStamp`. For the tested parts it also matched the first `u32` of `Contents/Config-<slot>-LWDATA`.
- The six-byte `_DL_VERSION_<digits>/DLUpdateStamp` holds a little-endian `u32` followed by a zero `u16` in the observed layout. This revision can differ from the active model.

Only use a single recognized, nonzero value of each kind. For classic compound files, count physical `__ZLB` entries under their logical names and read only their verified decoded payloads. Plain and compressed copies of the same stamp are ambiguous. Do not choose the highest version directory when more than one is present. A difference on a nonempty cached scene warrants `sw.tess_document_revision_mismatch`, independent of the component stamps below. It does not establish what geometry changed or authorize replacing individual assembly parts.

### 4.4 Occurrence binding

- When loading a document, distinguish a missing assembly slot from a declared zero. Use the root declaration, or the model's ID if no slot was declared. Without numeric evidence, match the selected tree name to a unique saved slot. Reject contradictory name and slot evidence. Do not pick the first of several when the active choice is unknown.
- For a sole slot zero, consider the saved configuration name in `ISolidWorksInformation.xml` before matching the tree. Never infer a match from a generated fallback name.
- Choose the display scope before resolving occurrence links. Prefer a matching numbered display over unscoped streams and warn if both exist. For a numbered assembly cache, require one inline stream with reliable links; do not mix its records with an unscoped index. An explicit non-active assembly configuration must not inherit shared display data. The low-level `build_scene` API retains its all-stream behavior for callers supplying their own archive.
- For legacy filename labels, match only a unique saved path, configuration, virtual flag and revision identity. Repeated placements may share that identity. Report any visible leaf without a mesh, including unexpanded subassemblies. Without an assembly hierarchy, local coordinates are not a verified placement.
- For an unchanged indexed occurrence, compare the directory stamp to the display's, or directly to the component tree when no display record is available. A conflict is a stale-display warning even if the other two stamps agree.
- `uoTempAssemblySHDData_c` records carry MFC paths such as `Holder-1@Cell/Pin-4@Holder` and can include component ID, configuration and stamp. Normalize occurrence paths, not basenames. A renamed part needs a unique ID within the same parent in both the display and the tree, an exact nonempty configuration and matching revision evidence. The directory stamp, when present, must agree with the display. Reject any conflicting tree stamp. If the tree lacks a stamp, only an indexed record with an unchanged saved file path and matching directory and display stamps can recover the renamed occurrence. Omit wrong-configuration data and diagnose stale or unmatched records.
- For version-2 `FaceTessellations/Directory`, bind direct geometry records and aliases to the named chunk, slot, face count and occurrence. Check an alias against the direct source's display configuration as well as its own, regardless of record order or source visibility. Never place an anonymous face table at an arbitrary matching transform. For inline displays, reuse only an unambiguous already-seen model/configuration/stamp mesh. Hierarchical visibility excludes hidden and suppressed branches.
- If the active part slot is known and marked for rebuild, warn with `sw.tess_configuration_needs_update` when using its cache. `--strict-mesh` rejects both that preview and regeneration from the flagged saved bodies.
- For virtual parts, scope inline reuse, indexed aliases and legacy labels to the same saved part and unique owner. Sibling placements of the same owner may share. A directly linked display is not proof that another branch owns the same geometry. If the owner is ambiguous, leave the inferred placement empty and report the visible gap.
- `--fill-missing` checks every missing visible leaf and requires a complete rigid hierarchy, no unresolved body replacements, and an allowed local part with the exact configuration and matching revision. Never reuse a local mesh for a virtual occurrence. Use the part display only for a sole active configuration without conflicting stamps. Exact zero-area strip cleanup is allowed when both document and display stamps match the requested revision; the warning still blocks `--strict-mesh`. Otherwise try to regenerate the selected solids. Do not clear a mismatch for an unrelated node.

---

## 5. Parasolid XT Binary Transmit (`x_b` / `p_b`) Specification

SOLIDWORKS embeds Siemens Parasolid **Neutral Binary** transmit streams (`PS\0\0`).
**CRITICAL ENDIANNESS RULE**: Parasolid Neutral Binary (`PS\0\0`) is **BIG-ENDIAN** (`u16_be`, `i16_be`, `i32_be`, `f64_be`), even though MS-CFB and SW container headers are little-endian!

### 5.1 Neutral-Binary Header Layout (`PS\0\0`)

| Order | Type | Field | Notes |
|---:|---|---|---|
| 1 | `[u8; 2]` | `Magic` | Must be `"PS"` (`0x50, 0x53`) |
| 2 | `[u8; 2]` | `FlavourFlag` | Must be `0x00, 0x00` (Neutral Binary). Reject non-zero native-machine binary. |
| 3 | `i16 BE` + bytes | `ModellerString` | Length-prefixed Latin-1 string (e.g., `"Parasolid (partition) version 36.0..."`). Check `"partition"` substring; parse trailing digits for modeller version. |
| 4 | `i32 BE` + bytes | `SchemaString` | Length-prefixed Latin-1 string: `SCH_<modeller>_<schema>[_<base>]`, e.g., `SCH_3600000_36000_13006`. |
| 5 | `u16 BE` *(conditional)* | `MaxNodeTypes` | Present **iff** `SchemaString` has 4 `_`-separated components naming an embedded base schema (e.g., `base == 13006`). |
| 6 | `i32 BE` | `UserFieldSize` | `USFLD_SIZE` (in `i32` words; standard SOLIDWORKS parts write `0`). If non-zero, skip `usfld_size * 4` bytes per topology node or return unsupported diagnostic. |

> *(Note on standalone ASCII `.x_t` files: delimited by `**ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz**************************`, semicolon-separated `PART1`/`PART2`/`PART3` key=value lines including `SCH=SCH_...`, ending at `**END_OF_HEADER`. TypeO targets embedded binary `PS\0\0` first.)*

### 5.2 Binary Primitive Encodings & Null Sentinels

| Kind | Bytes | Big-Endian Wire Format |
|---|---:|---|
| `u` | 1 | `u8` unsigned byte |
| `c` | 1 | `u8` ASCII character (e.g., `'+'`, `'-'`, `'S'`, `'V'`) |
| `l` | 1 | `u8` boolean (`0` = false, non-zero = true) |
| `n` | 2 | `i16 BE` signed short |
| `w` | 2 | `u16 BE` UTF-16 code unit |
| `d` / `t` | 4 | `i32 BE` signed int / entity tag |
| `f` | 8 | `f64 BE` IEEE 754 double |
| `i` | 16 | `2 × f64 BE` parameter interval `[low, high]` |
| `v` / `h` | 24 | `3 × f64 BE` 3D vector / position (`hvec` writes only the 3D position) |
| `b` | 48 | `6 × f64 BE` 3D axis-aligned bounding box |
| `p` | 2 or 4 | **Compact Pointer Index / Positive Int** (see below; `0` = null pointer) |

- **Compact Pointer Index (`p`) & Positive Int (`posint`) Decoding**:
  ```
  r: i16 = read_i16_be()
  q: i16 = 0
  if r < 0:
      q = read_i16_be()
      r = -r
  index: i32 = i32(q) * 32767 + i32(r) - 1   // 0 means NULL pointer!
  ```
- **Short String** (in embedded schema definitions): `len: u8`, followed by `len` Latin-1 bytes (no NUL).
- **Null Value Sentinels**:
  - `NULL_INT = -32764`
  - `NULL_DOUBLE = -3.14158e13` (test `abs(x - (-3.14158e13)) < 1e6`).

### 5.3 Node Stream & Embedded Schema Delta Engine (`SCH_13006` + Edit Scripts)

Modern SOLIDWORKS (2015–2026) embeds schema deltas relative to base schema **`SCH_13006`** directly on the **first occurrence** of each node type! This makes a schema-table-driven reader completely resilient to SW version drift across decades.

**Main Read Loop**:
1. Read `ntype: u16 BE`.
2. **Terminator check**: If `ntype == 1`, read next `u16 BE` (must equal `1`, encoding index `0`) and stop cleanly!
3. **Layout lookup**: If `ntype` has NOT been seen yet in this stream, parse its embedded schema info and cache in `layouts[ntype]`:
   - Read `first: u8`.
   - If `first == 0xFF`: `layouts[ntype] = clone(BASE_SCHEMA[ntype])` (identical to `SCH_13006`).
   - Otherwise `nfields = first`. Peek next byte `nxt`:
     - **Edit Script** (when `ntype` exists in `BASE_SCHEMA` AND `nxt` is one of `'C'` `0x43`, `'D'` `0x44`, `'I'` `0x49`, `'A'` `0x41`, `'Z'` `0x5A`):
       - Initialize `out = []`, cursor `bi = 0`.
       - Loop reading `op: u8`:
         - `'Z'`: break (any remaining trailing base fields are implicitly dropped).
         - `'C'`: copy `BASE_SCHEMA[ntype][bi]` to `out`; `bi += 1`.
         - `'D'`: delete (skip) `BASE_SCHEMA[ntype][bi]`; `bi += 1`.
         - `'I'` or `'A'`: read inline `FieldDef` and append to `out`.
       - Assert `out.len == nfields`!
     - **Full Definition** (when `ntype` is absent from `BASE_SCHEMA` or `nxt` is not an edit op):
       - Read `type_name = short_string()`, `type_desc = short_string()`.
       - Read `nfields` inline `FieldDef` records.
   - **Inline `FieldDef` format**:
     - `field_name = short_string()`
     - `ptr_class = u16 BE`
     - `n_elts = read_posint()`
     - If `ptr_class == 0`: `tstr = short_string()`, `kind = last ASCII byte of tstr` (default `'d'`). Else: `kind = 'p'`.
     - Array multiplicity: if `n_elts == 1`, read 1 dummy `u8` (`xmt_code`) and mark field as **`VAR`** (variable-length tail); else if `n_elts == 0`, scalar (`n = 1`); else fixed array of `n = n_elts`.
4. **Variable-length prefix**: If `layout` is non-empty and its last field has `n == VAR`, read `var_count: i32 BE` (must be `>= 0`).
5. Read `node_index = read_index()`. Reject duplicate `node_index`; record the first node's index as `root_index`.
6. Read every field in `layout` order using `var_count` for any `VAR` field and `fld.n` otherwise.

### 5.4 Verified `SCH_13006` Base Schema Node Table

Common geometry prefix `_common` (7 fields):
`[node_id:d, attributes_features:p, owner:p, next:p, previous:p, geometric_owner:p, sense:c]`

#### Topology & Root Nodes

| Type ID | Name | `SCH_13006` Exact Field Order (`name:kind[n]`) |
|---:|---|---|
| `10` | `ASSEMBLY` | `highest_node_id:d, attributes_features:p, attribute_chains:p, list:p, surface:p, curve:p, point:p, key:p, res_size:f, res_linear:f, ref_instance:p, next:p, previous:p, state:u, owner:p, type:u, sub_instance:p` |
| `11` | `INSTANCE` | `node_id:d, attributes_features:p, type:u, part:p, transform:p, assembly:p, next_in_part:p, prev_in_part:p, next_of_part:p, prev_of_part:p` |
| `12` | `BODY` | `highest_node_id:d, attributes_features:p, attribute_chains:p, surface:p, curve:p, point:p, key:p, res_size:f, res_linear:f, ref_instance:p, next:p, previous:p, state:u, owner:p, body_type:u, nom_geom_state:u, shell:p, boundary_surface:p, boundary_curve:p, boundary_point:p, region:p, edge:p, vertex:p` |
| `13` | `SHELL` | `node_id:d, attributes_features:p, body:p, next:p, face:p, edge:p, vertex:p, region:p, front_face:p` |
| `14` | `FACE` | `node_id:d, attributes_features:p, tolerance:f, next:p, previous:p, loop:p, shell:p, surface:p, sense:c, next_on_surface:p, previous_on_surface:p, next_front:p, previous_front:p, front_shell:p` |
| `15` | `LOOP` | `node_id:d, attributes_features:p, halfedge:p, face:p, next:p` |
| `16` | `EDGE` | `node_id:d, attributes_features:p, tolerance:f, halfedge:p, previous:p, next:p, curve:p, next_on_curve:p, previous_on_curve:p, owner:p` |
| `17` | `HALFEDGE` (FIN) | `attributes_features:p, loop:p, forward:p, backward:p, vertex:p, other:p, edge:p, curve:p, next_at_vx:p, sense:c` |
| `18` | `VERTEX` | `node_id:d, attributes_features:p, halfedge:p, previous:p, next:p, point:p, tolerance:f, owner:p` |
| `19` | `REGION` | `node_id:d, attributes_features:p, body:p, next:p, previous:p, shell:p, type:c` (`'S'`=solid, `'V'`=void) |
| `101` | `WORLD` | `assembly:p, attribute:p, body:p, transform:p, surface:p, curve:p, point:p, alive:l, attrib_def:p, highest_id:d, current_id:d` |

#### Exact Analytic Geometry, Points & Transforms

| Type ID | Name | `SCH_13006` Exact Field Order |
|---:|---|---|
| `29` | `POINT` | `node_id:d, attributes_features:p, owner:p, next:p, previous:p, pvec:v` |
| `30` | `LINE` | `_common + [pvec:v, direction:v]` |
| `31` | `CIRCLE` | `_common + [centre:v, normal:v, x_axis:v, radius:f]` |
| `32` | `ELLIPSE` | `_common + [centre:v, normal:v, x_axis:v, major_radius:f, minor_radius:f]` |
| `50` | `PLANE` | `_common + [pvec:v, normal:v, x_axis:v]` |
| `51` | `CYLINDER` | `_common + [pvec:v, axis:v, radius:f, x_axis:v]` |
| `52` | `CONE` | `_common + [pvec:v, axis:v, radius:f, sin_half_angle:f, cos_half_angle:f, x_axis:v]` |
| `53` | `SPHERE` | `_common + [centre:v, radius:f, axis:v, x_axis:v]` |
| `54` | `TORUS` | `_common + [centre:v, axis:v, major_radius:f, minor_radius:f, x_axis:v]`. `major_radius` can be negative with `abs(major_radius) < minor_radius`: the surface is then the inner, lens-shaped part of a self-intersecting torus. STEP requires a positive major radius, so export it as a revolved arc. |
| `100` | `TRANSFORM` | `node_id:d, owner:p, next:p, previous:p, rotation_matrix:f[9], translation_vector:v, scale:f, flag:d, perspective_vector:v` |

#### NURBS, Trimmed & Surface-Parameter Geometry

| Type ID | Name | `SCH_13006` Exact Field Order |
|---:|---|---|
| `45` | `BSPLINE_VERTICES` | `vertices:f[VAR]` (flat control point coords; dim = `vertex_dim`, `3` non-rational or `4` rational `[wx, wy, wz, w]`) |
| `124` | `B_SURFACE` | `_common + [nurbs:p, data:p]` (`nurbs` → `126`, `data` → `125`) |
| `125` | `SURFACE_DATA` | `original_uint:i, original_vint:i, extended_uint:i, extended_vint:i, self_int:u, original_u_start:c, original_u_end:c, original_v_start:c, original_v_end:c, extended_u_start:c, extended_u_end:c, extended_v_start:c, extended_v_end:c, analytic_form_type:c, swept_form_type:c, spun_form_type:c, blend_form_type:c, analytic_form:p, swept_form:p, spun_form:p, blend_form:p` |
| `126` | `NURBS_SURF` | `u_periodic:l, v_periodic:l, u_degree:n, v_degree:n, n_u_vertices:d, n_v_vertices:d, u_knot_type:u, v_knot_type:u, n_u_knots:d, n_v_knots:d, rational:l, u_closed:l, v_closed:l, surface_form:u, vertex_dim:n, bspline_vertices:p, u_knot_mult:p, v_knot_mult:p, u_knots:p, v_knots:p` |
| `127` | `KNOT_MULT` | `mult:n[VAR]` |
| `128` | `KNOT_SET` | `knots:f[VAR]` |
| `133` | `TRIMMED_CURVE` | `_common + [basis_curve:p, point_1:v, point_2:v, parm_1:f, parm_2:f]` |
| `134` | `B_CURVE` | `_common + [nurbs:p, data:p]` (`nurbs` → `136`, `data` → `135`) |
| `135` | `CURVE_DATA` | `self_int:u, analytic_form:p` |
| `136` | `NURBS_CURVE` | `degree:n, n_vertices:d, vertex_dim:n, n_knots:d, knot_type:u, periodic:l, closed:l, rational:l, curve_form:u, bspline_vertices:p, knot_mult:p, knots:p` |
| `137` | `SP_CURVE` | `_common + [surface:p, b_curve:p, original:p, tolerance_to_original:f]` (`b_curve` is 2D UV curve on `surface`) |
| `141` | `GEOMETRIC_OWNER` | `owner:p, next:p, previous:p, shared_geometry:p` |

#### Procedural / Approximate Entities (Flag & Approximate Cleanly)

| Type ID | Name | `SCH_13006` Exact Field Order & Handling |
|---:|---|---|
| `38` | `INTERSECTION` | `_common + [surface:p[2], chart:p, start:p, end:p]`. Incorporate `LIMIT` (`41`) endpoints (reading only `hvec[0]`, because `type == 'T'` tangency limits store a duplicate of the adjacent `CHART` endpoint in `hvec[1]`), trim per edge to `[start_vertex, end_vertex]` honoring `sense` (and closed/looping charts), refine onto `BLEND_BOUND` contact surfaces or `surface[0] ∩ surface[1]` via damped Newton projection + adaptive subdivision, emit chord-length-parameterized `B_SPLINE_CURVE` + `Warning`. |
| `40` | `CHART` | `base_parameter:f, base_scale:f, chart_count:d, chordal_error:f, angular_error:f, parameter_error:f[2], hvec:h[VAR]` |
| `41` | `LIMIT` | `type:c, hvec:h[VAR]` (`type == 'T'` tangency terminators hold `[tip_pt, adjacent_chart_pt]`; read `hvec[0]` only) |
| `56` | `BLENDED_EDGE` | `_common + [blend_type:c, surface:p[2], spine:p, range:f[2], thumb_weight:f[2], boundary:p[2], start:p, end:p]`. Constant-radius `'R'` rolling-ball and `'E'` cliff-edge blends (`\|range[0]\| == \|range[1]\| > 0`, `thumb_weight == [1, 1]`) are fitted to exact rational `(u_deg<=3, v_deg=2)` `B_SPLINE_SURFACE`s via canal-surface projection (including recursive `BLENDED_EDGE`, zero-radius `R == 0` cliff helpers, and `OFFSET_SURF` supports) with radially outward natural normal `+(Q - C)/R` so `Face.same_sense = (face.sense == blend.sense)`. Unsupported variants (variable-radius `'V'`, unequal ranges, non-unit `thumb_weight`, or degenerate blends) map to `ProceduralApprox` (`fallback: .None`) so STEP export stops with an error. |
| `59` | `BLEND_BOUND` | `_common + [boundary:n, blend:p]`. Tangency contact boundary of a `BLENDED_EDGE` (`boundary == 0` lies on `blend.surface[1]`; `boundary == 1` lies on `blend.surface[0]`). Refine contact `INTERSECTION` curves via `project_onto_spine -> project_surface(contact_surf, C*)` to avoid grazing-angle Newton singularity. |
| `60` | `OFFSET_SURF` | `_common + [check:c, true_offset:l, surface:p, offset:f, scale:f]`. Maps to STEP `OFFSET_SURFACE` (negate `offset` if basis surface has `sense == '-'`!). Zero offsets simplify directly to their basis surface; inherits its basis surface `(u, v)` parameterization for `SP_CURVE` evaluation (`P_offset(u, v) = P_basis(u, v) + signed_offset * N_basis(u, v)`). |
| `67` | `SWEPT_SURF` | `_common + [section:p, sweep:v, scale:f]`. Maps to STEP `SURFACE_OF_LINEAR_EXTRUSION`. |
| `68` | `SPUN_SURF` | `_common + [profile:p, base:v, axis:v, start:v, end:v, start_param:f, end_param:f, x_axis:v, scale:f]`. Maps to STEP `SURFACE_OF_REVOLUTION`, or to `SPHERICAL_SURFACE` when the profile is a `CIRCLE` centered on the axis. |
| `120` / `130` | `PE_SURF` / `PE_CURVE` | `_common + [type:c, data:p, tf:p, internal_geom:p[VAR]]` (`121 INT_PE_DATA`, `122 EXT_PE_DATA`). Flag as `ProceduralApprox` + emit `Warning`. |

#### Supporting Lists, Attributes & Schema Nodes (Required to Skip/Walk Cleanly)

- **`70 LIST` (EXACT 9-field `SCH_13006` layout — verified against real SW 2024 `SCH_3501256_35102_13006` edit script `CIICCCDCCDIICZ`)**:
  `node_id:d, owner:p, next:p, previous:p, list_type:u, block_length:d, size_of_entry:d, finger:p, list_block:p`
  *(Note: do NOT include `list_length` or `finger_index` in the `SCH_13006` base; post-V13 files insert/reorder them via embedded edit scripts!)*
- Other supporting nodes: `74 POINTER_LIS_BLOCK` (`n_entries:d, next_block:p, entries:p[VAR]`), `79 ATT_DEF_ID` (`string:c[VAR]`), `80 ATTRIB_DEF`, `81 ATTRIBUTE`, `82 INT_VALUES` (`d[VAR]`), `83 REAL_VALUES` (`f[VAR]`), `84 CHAR_VALUES` (`c[VAR]`), `85..87, 89` (`v[VAR]`), `88 TAG_VALUES` (`t[VAR]`), `90 FEATURE`, `91 MEMBER_OF_FEATURE`, `98 UNICODE_VALUES` (`w[VAR]`), `99 FIELD_NAMES` (`p[VAR]`), `102 KEY` (`c[VAR]`), `163 HELIX_SU_FORM` (`axis_pt:v, axis_dir:v, hand:c, turns:i, pitch:f, gap:f, tol:f`), `184 HELIX_CU_FORM`.
*(Post-V13 node types like `176 PART_XMT_BLOCK`, `189..229` mesh/lattice/schema nodes arrive with full embedded definitions and are automatically decoded by the §5.3 engine!)*

#### Links Out of a Part Transmit

`LocalBodies` holds single bodies written out of a larger modelling session. `BODY.next`, `BODY.previous` and `ATTRIB_DEF.next` can then name neighbours that were not written. Treat those as null. Any other pointer to a missing node means a damaged stream.

### 5.5 Topology Orientation, Tolerant Edges & Coordinate Rules

- **Units**: All Parasolid XT coordinates, radii, offsets, and tolerances are in **meters**.
- **Vertex-only loops**: an edge-free, single-fin loop can identify a pole of a spindle torus. Require its vertex to match exactly one of the two axial poles within the declared local tolerance. Reject missing, repeated or ambiguous markers instead of continuing through an unresolved pole. Bound the outer meridian by both poles using rational circular arcs. Without a vertex-loop marker retain the analytic surface; do not infer a missing pole. Include the maximum vertex-only loop tolerance in the selected model's source check, without inserting unused vertices or changing STEP uncertainty.
- **Marked periodic rolling-ball contacts**: project a tangency limit center to the spine and verify both contacts coincide with the existing Newton precision. Match the contact to a unique bounding vertex using that vertex's local tolerance; the projection of that vertex may move farther along an outside fillet's spine. If a verified trim instead ends short of the marker, restrict padding to half the remaining gap. Do not extend the surface through a confirmed collapse or use a broad model tolerance to declare the contacts coincident. An unmarked trim does not establish a tangency limit.
- **Sheets vs wires**: Classify a type-3 `BODY` with a direct shell, only `V` regions and a decoded face-bearing shell as a sheet, not a wire. Do not infer a closed solid from a void region, or discard a wire simply because it has no usable surface. The type-2 sheet path is also supported. The default STEP writer retains both solid and sheet representations. With `--prefer-solids`, filter only sheet **bodies** of a part with at least one closed solid; never filter individual shells (a solid can contain voids). Sheet-only parts remain in the assembly.
- **Revolved conics**: When a near-axis circle or ellipse has a verified pole-to-pole interval, use the bounded meridian's sense for projection, sampling and offset normals. For an exact two-span rational quadratic use the stored end angle, not a forced half turn, and a middle weight of `cos((hi - lo) / 4)` for each span.
- **Sense / Orientation Rules**:
  - `Face.same_sense = (face.sense == surface.sense)` (outward face normal aligns with natural surface normal iff both `'+'` or both `'-'`).
  - `Edge` canonical direction aligns with `edge.curve` iff `curve.sense == '+'`.
  - `CoEdge.forward = (fin.sense == '+')`.
  - `Halfedge (Fin)` points to its **end (head)** vertex in `fin.vertex`; its **start (tail)** vertex is `fin.backward.vertex` (preferred over `fin.other.vertex` because it also works on open laminar sheet edges where `fin.other == 0`!).
  - For an `Edge`, if `f = edge.halfedge`: when `f.sense == '+'`, `(start, end) = (f.backward.vertex, f.vertex)`; when `f.sense == '-'`, `(start, end) = (f.vertex, f.backward.vertex)`.
- **Planar Face Outer-Loop Detection (CRITICAL!)**:
  - Parasolid's `FACE.loop` linked list is **NOT guaranteed** to put the outer boundary loop first — real SW 2024 parts routinely list circular hole loops *before* the outer rectangular/polygonal loop!
  - Project each loop into the plane's local `(u, v)` frame, unwrapping `Curve3D.ProceduralApprox` fallbacks. Mark the loop with the **largest 2D AABB area** as `FACE_OUTER_BOUND` and the others as `FACE_BOUND`. Include vertices and extrema along both plane axes. For conics, use only extrema on the directed arc (`edge.same_sense`); a single seam vertex denotes a full turn.
  - For positive-weight splines of degree below 16 with at most 4,096 poles, project both trim endpoints onto the curve and verify them against the edge tolerance. Isolate the directed interval (two intervals across a closed seam). Subdivide clamped control hulls that still extend the box beyond their endpoints. Keep conservative hulls at the refinement limit or when a trim cannot be verified. This ranking does not edit the underlying curve or prove loop containment.
  - On an open shell, check planar two-edge loops for a crossing of decoded nonrational cubic trims. Require clamped continuous curves with the same endpoints within tolerance and strictly monotone control polygons along the chord. Compare lateral positions at common interior chord stations by bounded bisection, not at equal spline parameters. Opposite separations beyond the numerical margin trigger a warning. This is not an exhaustive intersection test and never changes the curves.
- **Tolerant Edges**:
  - For an edge-owned trim of a clamped, open, non-rational cubic, a gap beyond 0.005 mm cannot be covered by the STEP uncertainty cap. If both endpoints are within their own vertex and edge tolerances, isolate the parameter interval by knot insertion. Coalesce a microscopic end span only when close in parameter and space. Move only the local end poles, without reversing end tangents or editing the shared basis. Retain the original curve when the checks fail.
  - For a planar `BLEND_BOUND` with a nearly straight full chart, pinning tolerant vertices while refining the interior can introduce sharp artificial end segments. Only ease those offsets if the original limits, vertex tolerances, interior direction and fitted control polygon agree. Keep the ordinary corner and overshoot checks. At a clamped spline boundary, a projected contact may continue onto the tangent plane when normal and actual distances tightly bracket the radius. Retain the larger distance error for acceptance.
  - Parasolid allows `edge.curve == 0` while each `fin` carries a `fin.curve` (typically `137 SP_CURVE`).
  - The fin curve is usually a `133 TRIMMED_CURVE` over the `SP_CURVE`, with the used range in `parm_1..parm_2` (which already encodes `SP_CURVE.sense == '-'` as `parm_2 < parm_1`; reverse additionally only when `TRIMMED_CURVE.sense == '-'`; for untrimmed bare `SP_CURVE`, honor combined `SP_CURVE.sense` and `B_CURVE.sense`).
  - The fin curve runs in the direction of its fin, so it runs along the edge iff `fin.sense == '+'`.
  - A single straight UV segment can map to a multi-turn helix. On analytic and spline hosts, retain unwrapped UV samples: the midpoint chord check alone can miss entire turns. Require each half-step along a periodic host axis to cover at most a quarter-period as well as meeting the 0.0005 mm midpoint target. Reject an unresolved interval at the subdivision limit.
  - A curve that closes in 3D can run past the end of its knots (e.g. `0.75..1.25` of `0..1`). Split at knot spans and period boundaries. Evaluate the upper endpoint on its own span before starting the next turn; do not replace a short open edge's last point with its first.
  - A closed edge can have no vertices (`fin.vertex == 0`). Take its seam point from the evaluated curve.
  - On a `CONE`, `v` is the distance along the axis: `r(v) = radius + v * tan(half_angle)`. On a `SWEPT_SURF`, `P(u, v) = C(u) + v * sweep` (`SWEPT_SURF.scale` is an internal parametric speed hint, not a multiplier on `v`), and `B_CURVE` sections extend G1 linearly along endpoint tangent rays past `[t_0, t_1]` during closest-point projection.
  - Extract a 3D curve from the first fin whose curve can be evaluated, snap endpoints to `start_vertex`/`end_vertex` when consistent with edge/vertex tolerance (closing 2D UV gaps on sliver faces), emit a chord-length-parameterized `B_SPLINE_CURVE` (avoiding uniform-knot `POLYLINE` parameter drift), record edge tolerance (`max(edge.tolerance, vtx_tol)`), and propagate to STEP `UNCERTAINTY_MEASURE_WITH_UNIT`, capped at 0.005 mm (see pitfall 11 below).
- **Rational & Periodic NURBS Unpacking & Clamping**:
  - In Parasolid `45 BSPLINE_VERTICES`, when `rational == true` (`vertex_dim == 4`), control points are stored in **homogeneous form** `[x*w, y*w, z*w, w]`! Divide `(x*w, y*w, z*w)` by `w` when converting to STEP `CARTESIAN_POINT(x, y, z)` + separate `weights_data: w`!
  - Parasolid periodic/unclamped `NURBS_SURF` and `NURBS_CURVE` nodes can carry end knot multiplicities `< degree + 1` and `poles[0] != poles[-1]`. Clamp them to `[t_deg, t_n]` via exact homogeneous-4D Boehm knot insertion (wrapping periodic poles first if unwrapped) so end multiplicities equal `degree + 1` and periodic seams satisfy `poles[0] == poles[-1]` before STEP emission.
  - Normalize periodic records consistently for STEP, surface evaluation, profile projection and UV lifting. Validate the original degree and pole count **before** wrapping. For `n + 1` expanded knots, extend from the recorded period. For `n + degree + 1`, compare the evaluated ends across every control lane: a collapsed row or equal end poles alone cannot certify closure. Repeat the actual knot intervals, including zero spans. Compare UV seams in parameter units, not millimeters.
  - Expand `KNOT_MULT` (`127`) + `KNOT_SET` (`128`) carefully: STEP `B_SPLINE_*_WITH_KNOTS` takes **separate** `(knot_multiplicities, knots)` arrays directly matching Parasolid's storage!
  - The stored arrays can be longer than needed. Use only the first `n_knots` (`n_u_knots`, `n_v_knots`) entries.
- **Color & Translucency Attributes**:
  - Walk `FACE.attributes_features` / `BODY.attributes_features` → `81 ATTRIBUTE` → `80 ATTRIB_DEF` → `79 ATT_DEF_ID` matching **both** v1 and SW 2024 `_2` attribute names:
    - Color (`83 REAL_VALUES` `[r, g, b]` in `0.0..1.0`): `"SDL/TYSA_COLOUR"` and `"SDL/TYSA_COLOUR_2"`.
    - Translucency / transparency (`83 REAL_VALUES` scalar in `0.0..1.0`): `"SDL/TYSA_TRANSPARENCY"` and `"SDL/TYSA_TRANSLUCENCY_2"`.

---

## 6. Pure-Blood Exporter Specifications

### 6.1 ISO 10303-21 STEP (AP214 & AP242)

`check --json` reports `max_source_tolerance_mm` per source and overall, and `step_uncertainty_mm` on successful encoding. Source limits are applied to decoded vertex and edge tolerances before export scaling and sheet selection. A missing native tolerance may use the decoder's 0.001 mm default. The STEP context value is shared across the file and capped at 0.005 mm. Only topology reachable from retained bodies determines that value, including the narrow-lens check that can require the lower limit to avoid losing a face on import. Comparing the scaled peak with the actual context detects a discrepancy, not a measured surface error. `--max-source-tolerance MM` rejects rather than changing the input.

For `CONICAL_SURFACE`, emit an acute, positive semi-angle. A negative source slope means the radius decreases along the source Z axis. Reverse the placement axis and keep the origin, X direction and reference radius. Both parameter directions reverse together, so face sense is unchanged. A zero or nonacute semi-angle is not a valid STEP cone.

- **File Skeleton**:
  ```step
  ISO-10303-21;
  HEADER;
  FILE_DESCRIPTION(('TypeO Pure-Blood STEP Export'),'2;1');
  FILE_NAME('<name>.step','2026-01-01T00:00:00',('TypeO'),('TypeO'),'TypeO','TypeO','');
  FILE_SCHEMA(('AUTOMOTIVE_DESIGN { 1 0 10303 214 1 1 1 1 }'));
  ENDSEC;
  DATA;
  ...
  ENDSEC;
  END-ISO-10303-21;
  ```
  - For **AP242**, set `FILE_SCHEMA(('AP242_MANAGED_MODEL_BASED_3D_ENGINEERING_MIM_LF { 1 0 10303 442 1 1 4 }'));` and `APPLICATION_CONTEXT('managed model based 3d engineering')` / `APPLICATION_PROTOCOL_DEFINITION('international standard','ap242_managed_model_based_3d_engineering',2014,#ctx)`.
  - For **AP214**, use `APPLICATION_CONTEXT('automotive design')` / `APPLICATION_PROTOCOL_DEFINITION('international standard','automotive_design',2000,#ctx)`.
- **Formatting Rules**:
  - Every `REAL` MUST contain a decimal point (`0.`, `12.5`, `1.25E-4` — never `0`, `NaN`, or `Inf`). Use `std.text.push_f64_shortest` and append `.` if no `.` or `E` is present (insert `.` before `E` if integer mantissa).
  - Double apostrophes, escape reverse solidus and encode non-ASCII text with STEP Unicode escape sequences.
  - The decoded B-Rep is already in millimeters; scale the assembly placement translations from meters exactly once. Apply a user scale to both geometry and translations, not the orientation basis.
- **Required Context & Unit Graph (mm / radians / steradians)**:
  ```step
  #10=(LENGTH_UNIT()NAMED_UNIT(*)SI_UNIT(.MILLI.,.METRE.));
  #11=(NAMED_UNIT(*)PLANE_ANGLE_UNIT()SI_UNIT($,.RADIAN.));
  #12=(NAMED_UNIT(*)SI_UNIT($,.STERADIAN.)SOLID_ANGLE_UNIT());
  #13=UNCERTAINTY_MEASURE_WITH_UNIT(LENGTH_MEASURE(1.E-5),#10,'distance_accuracy_value','');
  #14=(GEOMETRIC_REPRESENTATION_CONTEXT(3)GLOBAL_UNCERTAINTY_ASSIGNED_CONTEXT((#13))
       GLOBAL_UNIT_ASSIGNED_CONTEXT((#10,#11,#12))REPRESENTATION_CONTEXT('','3D'));
  ```
  - Set `LENGTH_MEASURE` to `max(1e-5, worst_edge_tol_mm, worst_fit_err_mm)`.
- **B-Rep Entity Graph**:
  - `PRODUCT` → `PRODUCT_DEFINITION_FORMATION` → `PRODUCT_DEFINITION` → `PRODUCT_DEFINITION_SHAPE` → `SHAPE_DEFINITION_REPRESENTATION(#pds, #absr)`.
  - `ADVANCED_BREP_SHAPE_REPRESENTATION('<name>', (#body_1, ..., #axis_root), #14)`.
  - Solid body (single shell): `MANIFOLD_SOLID_BREP('<name>', #closed_shell)`.
  - Solid body with cavities: `BREP_WITH_VOIDS('<name>', #outer_closed_shell, (#inner_oriented_closed_shell_1, ...))` where each inner void uses `ORIENTED_CLOSED_SHELL('', *, #inner_shell, .F.)`.
  - Sheet body: `SHELL_BASED_SURFACE_MODEL('<name>', (#open_shell))`.
  - On a nonplanar sheet face with multiple loops, emit `FACE_BOUND` for each. The outer designation is optional, and neither rim circling a cylinder needs to be an enclosing loop (ISO 10303-42, [§§5.5.18–19](https://www.steptools.com/stds/smrl/data/resource_docs/geometric_and_topological_representation/sys/5_schema.htm)). Do not change the edge order or orientation.
  - An unshared cylindrical sheet face with two oppositely winding rims can split in a reader when the angular origin is nearest an axial step on a folded rim. For bounded, unparameterized trims only, check angular spans of oriented conics, axial lines and spline control hulls. A replacement generator must pass through a vertex joining two forward-continuing conics, intersect exactly one conic on the opposite rim and miss every other span. Choose the largest angular clearance. Change only the cylinder's reference direction; retain the source datum if the test is inconclusive.
  - `CLOSED_SHELL('', (#face_1, ...))` → `ADVANCED_FACE('F<id>', (#outer_bound, #inner_bound...), #surf, .T.|.F.)`.
  - `FACE_OUTER_BOUND('', #edge_loop, .T.)` / `FACE_BOUND('', #edge_loop, .T.)` → `EDGE_LOOP('', (#oe_1, ...))` → `ORIENTED_EDGE('', *, *, #edge_curve, .T.|.F.)` → `EDGE_CURVE('', #v_start, #v_end, #curve_3d, .T.)` → `VERTEX_POINT('', #cartesian_point)`.
- **Exact Surfaces & Curves**:
  - `AXIS2_PLACEMENT_3D('', #origin, #z_dir, #x_dir)`: always Gram-Schmidt orthogonalize `x_dir` against unit `z_dir` (`x = unit(x - z * dot(x, z))`; pick fallback perpendicular if `< 1e-12`).
  - `PLANE('', #ax)`, `CYLINDRICAL_SURFACE('', #ax, R_mm)`, `CONICAL_SURFACE('', #ax, R_mm, half_angle_rad)` (note: `half_angle = atan2(sin_half_angle, cos_half_angle)`!), `SPHERICAL_SURFACE('', #ax, R_mm)`, `TOROIDAL_SURFACE('', #ax, R_major_mm, R_minor_mm)`.
  - Non-rational B-spline surface: `B_SPLINE_SURFACE_WITH_KNOTS('', u_deg, v_deg, ((#cp00,...),...), .UNSPECIFIED., .F., .F., .F., (u_mults), (v_mults), (u_knots), (v_knots), .UNSPECIFIED.)`.
  - Rational NURBS surface (complex entity — **alphabetical order required by Part 21!**):
    ```step
    #N=(BOUNDED_SURFACE() B_SPLINE_SURFACE(u_deg,v_deg,((...)),.UNSPECIFIED.,.F.,.F.,.F.)
        B_SPLINE_SURFACE_WITH_KNOTS((u_mults),(v_mults),(u_knots),(v_knots),.UNSPECIFIED.)
        GEOMETRIC_REPRESENTATION_ITEM() RATIONAL_B_SPLINE_SURFACE(((w00,...),...))
        REPRESENTATION_ITEM('') SURFACE());
    ```
  - `OFFSET_SURFACE('', #basis, dist_mm, .F.)` (negate `dist_mm` when XT basis has `sense == '-'`).
  - `SURFACE_OF_LINEAR_EXTRUSION('', #section_curve, #vector)` / `SURFACE_OF_REVOLUTION('', #profile_curve, #axis1_placement)`.
  - `LINE('', #pt, #vec)` (`VECTOR('', #dir, 1000.)`), `CIRCLE('', #ax, R_mm)`, `ELLIPSE('', #ax, R_maj_mm, R_min_mm)`, `B_SPLINE_CURVE_WITH_KNOTS` / complex rational `B_SPLINE_CURVE`.
- **Assembly Structure (`.SLDASM`)**:
  - Use a product definition per saved model/configuration and changed occurrence variant. Keep nested products and shared references; never bake the same placement into both a body and its occurrence. A mixed solid/sheet product links its two representation types. A reader may expose those as two additional children below the correctly placed leaf.
  - Each occurrence:
    ```step
    #nauo = NEXT_ASSEMBLY_USAGE_OCCURRENCE('<id>','<inst_name>','',#parent_pd,#child_pd,$);
    #idt  = ITEM_DEFINED_TRANSFORMATION('','',#origin_ax2,#placed_ax2);
    #rr   = (REPRESENTATION_RELATIONSHIP('','',#child_sr,#parent_sr)
             REPRESENTATION_RELATIONSHIP_WITH_TRANSFORMATION(#idt)
             SHAPE_REPRESENTATION_RELATIONSHIP());
    #cdsr = CONTEXT_DEPENDENT_SHAPE_REPRESENTATION(#rr,#pds_of_nauo);
    ```
- **Colors / Appearance**:
  - `COLOUR_RGB('', r, g, b)` → `FILL_AREA_STYLE_COLOUR('', #rgb)` → `FILL_AREA_STYLE('', (#fasc))` → `SURFACE_STYLE_FILL_AREA(#fas)` → `SURFACE_SIDE_STYLE('', (#ssfa))` → `SURFACE_STYLE_USAGE(.BOTH., #sss)` → `PRESENTATION_STYLE_ASSIGNMENT((#ssu))` → `STYLED_ITEM('', (#psa), #face_or_body)` collected into `MECHANICAL_DESIGN_GEOMETRIC_PRESENTATION_REPRESENTATION('', (#styled_items...), #14)`.

### 6.2 glTF 2.0 / Binary GLB (`.glb`)

All integers and floats in GLB are **little-endian**.

- **12-Byte GLB File Header**:
  - `+0x00` (`u32 LE`): `magic = 0x46546C67` (`"glTF"`)
  - `+0x04` (`u32 LE`): `version = 2`
  - `+0x08` (`u32 LE`): `length` (exact total file size in bytes, multiple of 4)
- **Chunk 0 — JSON (`0x4E4F534A`)**:
  - `chunkLength: u32 LE` (padded to 4-byte multiple), `chunkType = 0x4E4F534A` (`"JSON"`), UTF-8 JSON bytes padded with ASCII spaces **`0x20`**.
- **Chunk 1 — BIN (`0x004E4942`)**:
  - `chunkLength: u32 LE` (padded to 4-byte multiple), `chunkType = 0x004E4942` (`"BIN\0"`), raw little-endian geometry buffers padded with zero bytes **`0x00`**.
- **Buffer / Accessor Alignment & Required Fields**:
  - Every `bufferView.byteOffset` and `accessor.byteOffset` MUST be a multiple of the component size (`4` for `FLOAT=5126` and `UNSIGNED_INT=5125`; `2` for `UNSIGNED_SHORT=5123`).
  - `POSITION` accessor (`type: "VEC3"`, `componentType: 5126`) **MUST** include exact `min: [x,y,z]` and `max: [x,y,z]` arrays!
  - `NORMAL` accessor (`type: "VEC3"`, `componentType: 5126`): normalized unit vectors.
  - `indices` accessor (`type: "SCALAR"`, `componentType: 5125` `u32` or `5123` `u16` when vertex count `< 65535`).
- **Coordinate System & Matrix Convention**:
  - Units: **meters** (matches SOLIDWORKS natively — scale `1.0`).
  - Both glTF 2.0 and SOLIDWORKS default Front-plane view are right-handed **Y-up**; provide an optional `--z-up-to-y-up` flag applying `R_x(-90°)` (`(x, y, z) -> (x, z, -y)`) for Z-up models.
  - **CRITICAL**: glTF `node.matrix` is a **column-major** 16-element float array! Because `typeo_core.Mat4` is **row-major**, **transpose** `Mat4` when serializing `node.matrix`!
- **Materials & Assembly Instancing**:
  - Materials use `pbrMetallicRoughness: { baseColorFactor: [r,g,b,a], metallicFactor, roughnessFactor }`, `alphaMode: "BLEND"` if `a < 1.0`, `doubleSided: true` for open sheet meshes.
  - Preserve explicitly shared mesh handles across occurrences. Meshes exclusive to a node can be coalesced by material; do not merge by label alone. Apply handedness consistently when flattening transforms.

### 6.3 Binary STL (`.stl`)

- **80-Byte Header**: ASCII description (e.g., `"TypeO Pure-Blood Binary STL Export (units: mm)"`), zero-padded to 80 bytes. **CRITICAL**: Must NOT begin with `"solid "` (prevents viewers from misdetecting it as ASCII STL!).
- **Triangle Count**: `u32 LE` (`N`).
- **Per Triangle (50 Bytes × `N`)**:
  - `normal: [f32 LE; 3]` (unit facet normal `normalize(cross(v1 - v0, v2 - v0))`)
  - `v0: [f32 LE; 3]`, `v1: [f32 LE; 3]`, `v2: [f32 LE; 3]` (default **mm**: `meters * 1000.0`)
  - `attribute_byte_count: u16 LE` (`0`)
- Total file size invariant: `84 + 50 * N` bytes.

### 6.4 Wavefront OBJ + MTL (`.obj` + `.mtl`)

- Emit `.obj` header with `mtllib <stem>.mtl` (units: mm by default).
- For each scene node/mesh: `o <node_name>`, `g <mesh_name>`, `usemtl <mat_name>`, `v x y z`, `vn nx ny nz`, `f v1//vn1 v2//vn2 v3//vn3`.
- **Critical**: OBJ vertex/normal indices are **1-based and globally cumulative** across all `o`/`g` blocks in the file! Track `vertex_offset` and `normal_offset`.
- Emit companion `.mtl` with `newmtl <mat_name>`, `Kd r g b`, `Ks 0.2 0.2 0.2`, `Ns 32.0`, `d alpha`.

### 6.5 Regenerated solid meshes

Sample each shared B-Rep edge once. Use chord-limited arcs and bounded rational spline subdivision. Triangulate simple planar contours and holes, cylindrical developments, supported conical, spherical and toroidal regions, preserving shared rims. Reject a folded chart, ambiguous seam or invalid pole rather than drawing an arbitrary fan.

For a single simple sampled loop on an open clamped degree 1–3 spline surface, require positive bounded weights and continuous first partials. Enclose derivatives from homogeneous control differences and the rational quotient rule. Verify the projected Jacobian over the parameter domain by bounded subdivision before inverting the shared samples. Bound the interpolation error of an element by `(Muu·du² + 2 Muv·|du dv| + Mvv·dv²)/8` plus sample residual, using a finer verification lattice where necessary. Split paired interior edges only. This tests the sampled trim approximation **before** storage rounding, not the unknown exact design intent.

The entire body must pass finite-coordinate, orientation, incidence and positive-volume checks. Requested deflection is in millimeters. Limits on samples, triangles, curve/patch work and polygon size are hard failure conditions.

### 6.6 3MF Core packages

Use an OPC ZIP with `[Content_Types].xml`, `_rels/.rels` and `3D/3dmodel.model`. Emit millimeter units, object resources before their use, transforms in 3MF order, component instances and a build item. Weld exact local positions per surface, not across instances. Reject a degenerate triangle at input, scaled or reader precision.

- `3mf`: `type="surface"` resources from the selected scene. This is reference geometry, not a physical union.
- `3mf-model`: `type="model"` resources only from regenerated part solids. Require exactly two oppositely directed users per edge, one connected fan per vertex, one connected skin per body, no new position collisions after float32 conversion and positive oriented volume. Reject disconnected cavity skins. This is not a global triangle self-intersection test.

See the [3MF Core specification](https://github.com/3MFConsortium/spec_core/blob/1.4.0/3MF%20Core%20Specification.md) and [validation protocol](VALIDATION.md).

---

## 7. Permissive Real-World Sample Corpus & Validation

TypeO's unit tests should synthesize minimal MS-CFB, Modern SW, `uoTempFaceTessData_c`, and Parasolid XT fixtures in pure Blood so `blood test` runs completely offline with zero binary blobs in git. For integration and regression testing against real SOLIDWORKS files, use **only** explicitly permissive / public-domain corpora (fetch-only, never vendoring third-party proprietary models):

| Source | URL | License | SW Version & Contents | Validation Value |
|---|---|---|---|---|
| **NIST MBE PMI Validation Models** | [Source packages and terms](VALIDATION.md#external-corpus-and-attribution) | NIST data terms | Native test parts, an assembly and reference STEP editions | Compare solid geometry, not PMI graphics or raw face counts |
| **Cryostat Sample Stage** (`paulggin`) | `https://github.com/paulggin/solidworks-cryostat-sample-stage` | **MIT** | SOLIDWORKS 2024 `.SLDPRT` / `.SLDASM` + matching **STEP** exports | Modern SW 2024 container + `FaceTessellations` + assembly transforms + STEP parity |
| **Panthera-HT Robot Model** | `https://github.com/HighTorque-Robotics/Panthera-HT_Model` | **MIT** | SOLIDWORKS 2024 (`1_sw2024`) `.SLDPRT` / `.SLDASM` | Multi-part modern SW 2024 assemblies & BOM trees |
| **ARIG Robotique CAD Projects** | `https://github.com/ARIG-Robotique/cad-projects` | **MIT** | Mixed SOLIDWORKS `.SLDPRT` / `.SLDASM` | Mechanical assemblies, configurations, path resolution |
| **File Format Signatures** (`mmalecot/file-format`) | `https://github.com/mmalecot/file-format` | **MIT / Apache-2.0** | Tiny container signature fixtures | Container auto-detection edge cases |

---

## 8. High-Risk Edge Cases & Defensive Parsing Checklist

1. **Dual-Endian Trap**: MS-CFB, `[MS-OLEPS]`, Modern SW chunk headers, GUID blobs, `FaceTessellations`, GLB, and Binary STL are **little-endian**; Parasolid Neutral Binary (`PS\0\0`) is **BIG-ENDIAN**!
2. **Compression Framing Trap**: Modern SW 2015+ container chunks use **raw DEFLATE** (`inflate_raw`, RFC 1951), whereas GUID-wrapped Parasolid blobs and `DisplayLists__ZLB` use **zlib** (`inflate_zlib`, RFC 1950 starting with `0x78`)!
3. **Imported Parts (`LocalBodies`)**: Never assume `Config-0-Partition` is non-empty; always check `Config-N-FeatureBodies/LocalBodies` and `Config-N` for GUID-wrapped `Part` transmits when `Partition` is empty.
4. **Duplicate & Multi-Chunk Blobs**: Modern SW containers can contain duplicate stream names, and large Parasolid blobs span multiple consecutive `(u32 dsz, u32 csz, zlib)` continuation chunks — handle both cleanly.
5. **Untrusted Input DoS Guards**: Enforce cycle detection on all FAT/MiniFAT/DIFAT/directory chains and XT pointer chains (`chain` visited set), cap decompressed sizes (`max_out` on `std.compress.deflate`), and use `std.SecureMap` for untrusted stream/property keys.
6. **v3 32-Bit Size Masking**: MS-CFB v3 files often store uninitialized garbage in the upper 32 bits of `StreamSize`; always mask `& 0xFFFF_FFFF` when `MajorVersion == 3`.
7. **PreviewPNG Leading Wrapper Bytes**: Scan for `89 50 4E 47 0D 0A 1A 0A` inside `PreviewPNG` rather than slicing from offset 0.
8. **Abbreviated Suppressed Components & Matrix Layout**: Missing `swSuppressed` in `COMPINSTANCETREE` means *suppressed*; read the `swTransform` translation from indices `12..15` and transpose row-major `Mat4` to column-major for glTF 2.0!
9. **Parasolid Schema Drift, Loop Order & Rational NURBS**: Keep `SCH_13006` base layouts exact (notably 9-field `NT_LIST = 70`), implement full `C`/`D`/`I`/`A`/`Z` edit scripts + unknown-type full definitions, select planar `FACE_OUTER_BOUND` by max 2D projected AABB area (never assume loop 0 is outer!), accept both v1 and `_2` `SDL/TYSA_COLOUR`/`TRANSLUCENCY` attributes, divide homogeneous NURBS control points `(xw, yw, zw, w)` by `w` before STEP emission, and negate `OFFSET_SURFACE` distance when basis `sense == '-'`.
10. **SW 2024 XML & Headerless Tessellations**: Skip empty-`name` system PIDs (`pid="1"`, `pid="22"`) in `docProps/*Properties.xml`, and scan headerless `FaceTessellations/*` streams (excluding `Directory`) directly for the 6-descriptor signature without requiring `"uoTempFaceTessData_c"`.
11. **STEP Topology Pitfalls**: Split periodic closed faces (`CYLINDER`/`CONE`/`SPHERE` at `u=0,π`, `TORUS` at `u,v=0,π`) when needed by STEP consumers, enforce `X ⟂ Z` on `AXIS2_PLACEMENT_3D`, ensure every Part 21 real has a `.`, and cover tolerant-edge gaps in `UNCERTAINTY_MEASURE_WITH_UNIT` up to 0.005 mm. The value applies to the whole file: with a 0.07 mm value from one loose edge, Open CASCADE replaces accurate curves on other faces with coarse ones and can drop narrow faces.
