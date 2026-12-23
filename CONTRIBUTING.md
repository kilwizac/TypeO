# Contributing to TypeO

Thank you for helping build **TypeO**! Because TypeO parses proprietary CAD file formats in the open, **strict clean-room engineering** and **Blood language discipline** are foundational requirements for every pull request.

---

## 1. Clean-Room & Intellectual Property Policy (Mandatory)

All contributions MUST adhere strictly to these rules:

1. **100% Original Clean-Room Code & Docs**:
   - Write all Blood code and documentation from scratch against open specifications (`[MS-CFB]`, `[MS-OLEPS]`, ISO 10303-21, Khronos glTF 2.0, public Parasolid XT format documentation) and our own [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md).
   - **NEVER** copy, port verbatim, or derive code from GPL, LGPL, AGPL, PolyForm-Noncommercial, CC-BY-NC/SA, or commercial/proprietary repositories.
2. **No Proprietary Assets or Vendor SDKs**:
   - **NEVER** commit Siemens Parasolid `.sch` schema files, SOLIDWORKS Document Manager / API headers or DLLs, ODA SDK headers, or disassembly dumps.
   - **NEVER** commit copyrighted third-party `.SLDPRT`, `.SLDASM`, or `.SLDDRW` files into the repository.
3. **Permissive or Synthetic Test Fixtures Only**:
   - Unit and integration tests MUST synthesize fixtures programmatically in pure Blood whenever possible so `blood test` runs fast and offline with zero binary bloat.
   - Any external CAD files used for local validation MUST remain outside git (e.g., fetched locally from Public Domain / MIT / Apache-2.0 / BSD / CC0 sources listed in [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md) §7) with explicit license attribution.
4. **No Machine-Specific Paths**:
   - Never hardcode machine-specific or home-directory absolute filesystem paths in source code, manifests, docs, or tests.

---

## 2. Architecture & Capability Boundaries

TypeO splits packages along strict Blood capability ceilings:

- **`pkg/typeo_core`, `pkg/typeo_container`, `pkg/typeo_sw`, `pkg/typeo_parasolid`, `pkg/typeo_export`** MUST keep **`caps: []`** and **zero FFI**.
  - `pkg/typeo_container`, `pkg/typeo_sw`, `pkg/typeo_parasolid`, and `pkg/typeo_export` depend **only** on `typeo_core` (never directly on each other) so every stage remains cleanly testable in isolation.
- **`app`** (`typeo` CLI) owns host I/O (`caps: [.Fs, .Env, .Stdio]`) and wires the pipeline together.
- Never silently swallow format anomalies: attach structured entries to `typeo_core.DiagnosticLog` with stable dot-separated codes (e.g., `parasolid.procedural_entity`, `sw.missing_tessellation`).

---

## 3. Blood Coding Conventions

Before opening a PR, verify every rule below:

- **Verification Gate**: Run all three commands cleanly with zero errors and zero lint warnings:
  ```bash
  BLOOD_NO_VERDICT_CACHE=1 blood test
  blood check
  blood lint
  ```
- **Explicit Visibility**: Always mark declarations `pub` or `priv` (never rely on bare `fn` defaulting to public). Place tests in sibling `*_tests.blood` files.
- **No `Clone` Derives & Zero-Clone Discipline**:
  - Never write `@derive(Clone)` or `impl Clone` (cloning in Blood is structural).
  - Prefer borrowed views (`view_of()`, `get_view()`, `let slice: view str = s[a..b]`) over indexing/slicing operations that silently allocate copies.
  - Never call `str.clear()` in pure library code; reuse `std.bytes.Bytes.clear()` or allocate a fresh `""`.
- **Typed Numeric Literals & Overflow Safety**:
  - Suffix numeric literals when no type is inferred from context (e.g., `0u64`, `1.0f64`, `0xFFu8`).
  - Integer arithmetic (`+`, `-`, `*`) traps on overflow even in release builds — use `@overflow(wrap)` or `wrapping_*`/`checked_*` explicitly for checksums, bit rotations, hashes, and untrusted file offset calculations.
  - Clamp signed integers (`i32` / `i16`) before converting to unsigned sizes/counts (`non_neg_u32` / `non_neg_u64`), and clamp UTF-8 string slices on binary-derived lossy strings with `floor_char_boundary`.
- **Untrusted-Input Security**:
  - Use `std.SecureMap` (SipHash-1-3) for maps keyed by untrusted file stream names, property keys, or entity IDs.
  - Enforce visited-set cycle detection and bounded depth on all sector chains, directory trees, XML trees, assembly graphs, and Parasolid pointer chains.
  - Always pass explicit `max_out` caps to `std.compress.deflate` inflation calls.

---

## 4. Adding Format & Schema Coverage

### Extending Parasolid Entity / Schema Coverage (`pkg/typeo_parasolid`)
1. Document the clean-room wire layout and orientation semantics in [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md) §5 first.
2. Add or update the `SCH_13006` base layout in `pkg/typeo_parasolid/schema.blood` **only** for types belonging to the V13 baseline; post-V13 node types and added fields are decoded automatically via embedded `C`/`D`/`I`/`A`/`Z` edit scripts and full inline definitions.
3. Map the decoded entity into `typeo_core.BRepModel` in `pkg/typeo_parasolid/to_brep.blood` (converting meters → millimeters and honoring `sense` flags) and update `pkg/typeo_export/step.blood` if a new `Surface`/`Curve3D` variant is introduced.
4. Add unit tests synthesizing a BIG-ENDIAN `PS\0\0` payload in `pkg/typeo_parasolid/*_tests.blood` asserting `BRepModel.validate()` returns zero errors and that `export_step` emits valid ISO 10303-21 syntax.

### Adding Synthetic Test Fixtures
- Keep synthetic container builders modular (MS-CFB v3/v4 builders in `typeo_container/cfb_tests.blood`, Modern SW chunk builders with ROL + raw DEFLATE + CRC-32 in `typeo_container/modern_tests.blood`, full pipeline builders in `app/e2e_tests.blood`).
- Always add regression tests alongside bug fixes covering malformed inputs (truncation, cycle loops, `i16.MIN` compact indices, odd-offset UTF-16LE XML prefixes, invalid UTF-8 boundaries, duplicate streams, and zip-bomb length caps).

---

## 5. Pull Request Checklist

- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes 100%.
- [ ] `blood check && blood lint` report zero errors and zero lint findings.
- [ ] `blood build typeo.main` builds cleanly.
- [ ] All `pkg/*` manifests retain `caps: []` and zero FFI.
- [ ] [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md) and [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md) updated if format support changed.
- [ ] Zero third-party proprietary models, vendor SDKs, copyleft code, or machine-specific paths included.
