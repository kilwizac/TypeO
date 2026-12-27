# TypeO Architecture

How TypeO is put together: a pure-Blood pipeline of sealed library packages behind a thin CLI. For day-to-day use, start with the [README](../README.md).

---

## Design Principles

- **100% Pure Blood, Zero FFI**: Each container reader, RFC 1950/1951 decompressor, XML scanner, XT decoder, tessellator and exporter compiles natively with `blood`. External validators are not runtime dependencies.
- **Capability-Sealed Architecture**: All five core library packages (`pkg/*`) declare `caps: []` — enforced by the Blood compiler to perform **zero** filesystem, environment, network, or FFI operations. Only the thin `app` CLI binary declares `caps: [.Fs, .Env, .Stdio]`.
- **Container detection**: Classic MS-CFB v3/v4 (`[MS-CFB]` + `[MS-OLEPS]`, including `__ZLB`), hybrid OLE2-wrapped modern streams, ZIP/OPC and modern flat chunks (per-file ROL stream-name decoding, raw DEFLATE and CRC-32 verification).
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
  │       (caps: [])        │  STL, OBJ + MTL, 3MF, regenerated meshes, BOM / table CSV
  └────────────┬────────────┘
               │
               ▼
  ┌─────────────────────────┐
  │     app (`typeo` CLI)   │  caps: [.Fs, .Env, .Stdio] — std/cli subcommands
  └─────────────────────────┘
```

All packages share decoupled IR types (`ContainerArchive`, `DocumentMeta`, `SceneIR`, `BomReport`, `BRepModel`, `DiagnosticLog`, `f64` CAD math) defined in **`pkg/typeo_core`** (`caps: []`).

## Selection and exchange

1. **Read only what the command needs.** `app/pipeline.blood` maps the input, chooses a stream filter, then hands bytes to `typeo_container`. `typeo_sw` interprets saved slots, properties, XML, display records, previews and full XT transmits. Configuration declaration, model ID and physical slot are separate identifiers. Drawings and authored tables do not run the geometry decoder.
2. **Plan the assembly before emitting geometry.** `app/step.blood` walks the selected occurrence tree, separates suppressed from hidden, validates local placements and groups reusable definitions. `app/references.blood` owns filesystem lookup. Embedded, imported and nested virtual parts retain their source and owner. A saved child path is never a host instruction to follow the original drive. See [security boundaries](../SECURITY.md).
3. **Keep instance-specific edits local.** `pkg/typeo_sw/assembly_edits.blood` and `body_attachments.blood` bind saved targets to streams. `app/assembly_bodies.blood` cross-checks geometry and display evidence. A verified replacement specializes just the affected component and ancestor definitions. Ambiguous or stale bindings block export.
4. **One STEP pipeline, two endpoints.** `check` and `convert` share selection, budget accounting, decode, revision checks, source tolerance gates, optional sheet selection and the real STEP writer. The former discards the encoded text and reports its length and context uncertainty separately from source tolerances. The latter stages a regular file only after success. `BRepModel` is in millimeters. The STEP assembly graph stores parent-relative placements; it does not flatten or multiply coordinates by instance count.
5. **Separate display and solid pipelines.** `SceneIR` holds local coordinates in meters, shared mesh handles and scene nodes. Directory/inline bindings associate caches with occurrences. GLB preserves instancing; OBJ/STL flatten visible paths. `app/mesh_references.blood` supports opt-in assembly gap filling and verifies the part configuration and stamp for a mismatched standalone preview. Without a part cache, when replacing a mismatched preview, or on request, `typeo_export` can sample common B-Rep edges once and triangulate supported surfaces using a shared budget. The reference 3MF path accepts placed surfaces; the model path starts from saved solids and additionally checks welded, connected topology. Neither rebuilds CAD features.
6. **Keep representations distinct.** `bom` groups component references; `bom --format tree` emits saved paths and placements including suppressed rows. `table` reads a saved authoring grid, not the computed BOM. Names, labels, previews and mass records describe a saved snapshot, not a live SOLIDWORKS session.

---

## Workspace Packages

| Package | Path | Capabilities | Responsibility |
|---|---|---|---|
| `typeo_core` | `pkg/typeo_core` | `caps: []` | Endian binary helpers, CRC-32, ROL/ROR, `f64` CAD math (`Vec2`/`Vec3`/`Mat4`/`Aabb3`), `DiagnosticLog`, `ContainerArchive`, `DocumentMeta`, `SceneIR`, `BomReport`, index-arena `BRepModel` |
| `typeo_container` | `pkg/typeo_container` | `caps: []` | MS-CFB v3/v4, `[MS-OLEPS]` property sets, Modern SW 2015+ chunk container, Hybrid OLE2 promotion, ZIP/OPC |
| `typeo_sw` | `pkg/typeo_sw` | `caps: []` | Saved configurations and metadata, drawings, images, tables, materials, component tree, BOM, attachments, XT extraction and display bindings |
| `typeo_parasolid` | `pkg/typeo_parasolid` | `caps: []` | Parasolid Neutral Binary (`PS\0\0`, big-endian) reader, clean-room `SCH_13006` + embedded delta edit-script engine, `BRepModel` conversion |
| `typeo_export` | `pkg/typeo_export` | `caps: []` | STEP (AP214 & AP242), GLB, binary STL, OBJ + MTL, 3MF, tessellation, BOM and table serialization |
| `typeo` | `app` | `[.Fs, .Env, .Stdio]` | CLI, preflight, resolution, cross-file evidence and output publication |
