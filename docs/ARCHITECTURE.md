# TypeO Architecture

How TypeO is put together: a pure-Blood pipeline of sealed library packages behind a thin CLI. For day-to-day use, start with the [README](../README.md).

---

## Design Principles

- **100% Pure Blood, Zero FFI**: Every binary container reader, RFC 1950/1951 deflate/zlib decompressor (`std.compress.deflate`), XML scanner, Parasolid XT schema engine, and STEP/glTF/STL/OBJ writer compiles natively with `blood` — no OpenCASCADE, no SOLIDWORKS installation, no third-party DLLs.
- **Capability-Sealed Architecture**: All five core library packages (`pkg/*`) declare `caps: []` — enforced by the Blood compiler to perform **zero** filesystem, environment, network, or FFI operations. Only the thin `app` CLI binary declares `caps: [.Fs, .Env, .Stdio]`.
- **Dual-Era Container Support**: Automatically detects and parses classic MS-CFB v3/v4 (`[MS-CFB]` + `[MS-OLEPS]`), hybrid OLE2-wrapped modern streams, ZIP/OPC containers, and Modern SOLIDWORKS (2015–2026+) flat chunk containers (per-file ROL stream-name decoding, raw DEFLATE, and IEEE CRC-32 verification).
- **Honest Diagnostics**: Untrusted-input guards (cycle detection on FAT/MiniFAT/DIFAT/RB-tree/XT pointer chains, `SipHash`-backed `std.SecureMap`, strict decompression caps) plus structured `DiagnosticLog` warnings whenever a file uses procedural geometry, uncached configurations, or heuristic fallbacks.

---

## Pipeline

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
