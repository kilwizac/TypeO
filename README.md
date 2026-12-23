<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/typeo-banner-dark.svg">
    <img alt="TypeO, the universal donor for CAD" src="docs/brand/typeo-banner-light.svg" width="100%">
  </picture>
</h1>

**A 100% pure-Blood, clean-room CAD inspection and exchange toolkit for native SOLIDWORKS® files (`.SLDPRT`, `.SLDASM`, `.SLDDRW`).**

TypeO reads classic MS-CFB v3/v4 (SOLIDWORKS 2000–2014) and modern chunk-compressed (SOLIDWORKS 2015–2026+) native files with **zero C/C++ runtime dependencies**, **zero COM / Windows lock-in**, and **capability-sealed (`caps: []`) pure parser libraries**. It extracts metadata, properties, preview thumbnails, Bills of Materials, cached display meshes, and embedded Parasolid B-Rep geometry directly to open CAD/3D standards: **ISO 10303-21 STEP (AP214 & AP242)**, **glTF 2.0 / GLB**, **Binary STL**, **Wavefront OBJ + MTL**, raw **Parasolid `.x_b`**, and **BOM JSON/CSV**.

---

## Highlights

- **100% Pure Blood, Zero FFI**: Every binary container reader, RFC 1950/1951 deflate/zlib decompressor (`std.compress.deflate`), XML scanner, Parasolid XT schema engine, and STEP/glTF/STL/OBJ writer compiles natively with `blood` — no OpenCASCADE, no SOLIDWORKS installation, no third-party DLLs.
- **Capability-Sealed Architecture**: All five core library packages (`pkg/*`) declare `caps: []` — enforced by the Blood compiler to perform **zero** filesystem, environment, network, or FFI operations. Only the thin `app` CLI binary declares `caps: [.Fs, .Env, .Stdio]`.
- **Dual-Era Container Support**: Automatically detects and parses classic MS-CFB v3/v4 (`[MS-CFB]` + `[MS-OLEPS]`), hybrid OLE2-wrapped modern streams, ZIP/OPC containers, and Modern SOLIDWORKS (2015–2026+) flat chunk containers (per-file ROL stream-name decoding, raw DEFLATE, and IEEE CRC-32 verification).
- **Honest Diagnostics**: Untrusted-input guards (cycle detection on FAT/MiniFAT/DIFAT/RB-tree/XT pointer chains, `SipHash`-backed `std.SecureMap`, strict decompression caps) plus structured `DiagnosticLog` warnings whenever a file uses procedural geometry, uncached configurations, or heuristic fallbacks.

---

## Architecture

```text
  .SLDPRT / .SLDASM / .SLDDRW
               │
               ▼
  ┌─────────────────────────┐
  │   pkg/typeo_container   │  MS-CFB v3/v4, [MS-OLEPS], Hybrid OLE2,
  │       (caps: [])        │  Modern SW 2015+ (ROL + DEFLATE + CRC-32), ZIP/OPC
  └────────────┬────────────┘
               │  typeo_core.ContainerArchive + [PropertySet]
               ▼
  ┌─────────────────────────┐
  │      pkg/typeo_sw       │  Dual-era metadata/XML, PreviewPNG, MATERIALTREE,
  │       (caps: [])        │  COMPINSTANCETREE/BOM, FaceTessellations/DisplayLists,
  └──────┬───────────┬──────┘  GUID Parasolid blob extraction (Partition + LocalBodies)
         │           │
         │ SceneIR   │ Raw Parasolid XT (PS\0\0)
         │ / Bom     ▼
         │  ┌─────────────────────────┐
         │  │   pkg/typeo_parasolid   │  BIG-ENDIAN Neutral Binary XT header & decoder,
         │  │       (caps: [])        │  SCH_13006 + delta edit scripts (C/D/I/A/Z)
         │  └────────────┬────────────┘  -> millimeter-scale typeo_core.BRepModel
         │               │
         ▼               ▼
  ┌─────────────────────────┐
  │    pkg/typeo_export     │  STEP AP214/AP242 (ISO 10303-21), glTF 2.0 / GLB,
  │       (caps: [])        │  Binary STL, Wavefront OBJ + MTL, BOM JSON / CSV
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │     app (`typeo` CLI)   │  caps: [.Fs, .Env, .Stdio] — std/cli subcommands
  └─────────────────────────┘
```

All packages share decoupled IR types (`ContainerArchive`, `DocumentMeta`, `SceneIR`, `BomReport`, `BRepModel`, `DiagnosticLog`, `f64` CAD math) defined in **`pkg/typeo_core`** (`caps: []`).

---

## Workspace Packages

| Package | Path | Capabilities | Responsibility |
|---|---|---|---|
| `typeo_core` | `pkg/typeo_core` | `caps: []` | Endian binary helpers, CRC-32, ROL/ROR, `f64` CAD math (`Vec2`/`Vec3`/`Mat4`/`Aabb3`), `DiagnosticLog`, `ContainerArchive`, `DocumentMeta`, `SceneIR`, `BomReport`, index-arena `BRepModel` |
| `typeo_container` | `pkg/typeo_container` | `caps: []` | MS-CFB v3/v4, `[MS-OLEPS]` property sets, Modern SW 2015+ chunk container, Hybrid OLE2 promotion, ZIP/OPC |
| `typeo_sw` | `pkg/typeo_sw` | `caps: []` | SW version/kind detection, dual-era XML/OLE metadata, `PreviewPNG`/`Preview`, `MATERIALTREE`, `COMPINSTANCETREE`, Windows→POSIX ref resolution, BOM rollup, Parasolid blob extractor, `FaceTessellations`/`DisplayLists` decoder |
| `typeo_parasolid` | `pkg/typeo_parasolid` | `caps: []` | Parasolid Neutral Binary (`PS\0\0`, big-endian) reader, clean-room `SCH_13006` + embedded delta edit-script engine, `BRepModel` conversion |
| `typeo_export` | `pkg/typeo_export` | `caps: []` | ISO 10303-21 STEP (AP214 & AP242), glTF 2.0 Binary (GLB), Binary STL, Wavefront OBJ + MTL, BOM JSON & RFC 4180 CSV |
| `typeo` | `app` | `[.Fs, .Env, .Stdio]` | Command-line interface wiring the full pure-Blood pipeline |

---

## Building & Testing

Requires the [Blood](https://blood-lang.org/) toolchain (`blood v0.0.19+`, Clang 16+).

```bash
# Run the full unit and end-to-end test suite across all workspace members
blood test

# Type-check and run lints across the workspace
blood check && blood lint

# Build an optimized native `typeo` executable
blood build typeo.main
```

---

## CLI Quickstart

```bash
# Inspect document metadata, version, configurations, custom properties, materials, and diagnostics
typeo inspect part.SLDPRT
typeo inspect assembly.SLDASM --json

# List internal container streams (and optionally dump decoded streams safely to a directory)
typeo streams part.SLDPRT
typeo streams part.SLDPRT --json --dump ./dumped_streams

# Extract embedded PreviewPNG (or legacy Preview) thumbnail
typeo thumb part.SLDPRT -o preview.png

# Export Bill of Materials from an assembly (JSON or RFC 4180 CSV)
typeo bom assembly.SLDASM --format csv -o bom.csv
typeo bom assembly.SLDASM --format json

# Extract raw embedded Parasolid XT transmit blob(s) (.x_b)
typeo extract-xt part.SLDPRT -o part.x_b
typeo extract-xt part.SLDPRT --all-dir ./xt_blobs

# Convert native SOLIDWORKS geometry to standard CAD / 3D exchange formats
typeo convert part.SLDPRT --to ap242 -o part.step --product-name "Bracket"
typeo convert part.SLDPRT --to ap214 -o part_ap214.step
typeo convert part.SLDPRT --to glb -o part.glb
typeo convert part.SLDPRT --to stl -o part.stl --scale 1000.0
typeo convert part.SLDPRT --to obj -o part.obj   # automatically writes sibling part.mtl
typeo convert part.SLDPRT --to x_b -o part.x_b
typeo convert part.SLDPRT --to json -o part_meta.json
```

Useful `convert` options:
- `--to <step|ap214|ap242|glb|stl|obj|x_b|json>` (`step` defaults to STEP AP242)
- `-o <path>` output file path
- `--no-yup` disable Z-up → Y-up axis conversion when exporting GLB
- `--scale <f64>` override linear unit scale for mesh exports (e.g., `1000.0` for mm, `1.0` for meters)
- `--product-name <str>` set the STEP `PRODUCT` identifier

---

## Documentation

- [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md) — Clean-room byte-level specification for MS-CFB v3/v4, `[MS-OLEPS]`, Modern SW 2015+ containers, SOLIDWORKS streams, `FaceTessellations`/`DisplayLists`, Parasolid XT Neutral Binary (`PS\0\0`), and STEP/GLB/STL/OBJ outputs.
- [`docs/COMPATIBILITY.md`](docs/COMPATIBILITY.md) — Honest support matrix by SOLIDWORKS version era, document type, B-Rep entity coverage, and exchange target.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — Clean-room policy, Blood coding conventions, and how to extend schema/entity support or add synthetic test fixtures.
- [`SECURITY.md`](SECURITY.md) — Responsible vulnerability disclosure policy for untrusted binary CAD input parsing.

---

## Clean-Room & Trademark Notice

TypeO is an independent, clean-room open-source implementation derived exclusively from open specifications (`[MS-CFB]`, `[MS-OLEPS]`, ISO 10303-21, Khronos glTF 2.0, public Parasolid XT documentation) and permissively licensed research. TypeO does not include any vendor SDKs, proprietary schema files, or third-party CAD binaries.

*SOLIDWORKS® is a registered trademark of Dassault Systèmes SolidWorks Corporation. Parasolid® is a registered trademark of Siemens Industry Software Inc. TypeO is not affiliated with, endorsed by, or sponsored by Dassault Systèmes or Siemens.*

---

## License

TypeO is dual-licensed under either of:

- **Apache License, Version 2.0** ([`LICENSE-APACHE`](LICENSE-APACHE))
- **MIT License** ([`LICENSE-MIT`](LICENSE-MIT))

at your option.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in TypeO by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for clean-room and third-party contribution rules.
